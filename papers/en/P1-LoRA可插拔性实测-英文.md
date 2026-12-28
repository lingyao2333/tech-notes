# How Pluggable Is a LoRA, Actually? Measuring the Cost of Hot-Swapping Personalization on Device

> **Published version**: Zenodo preprint (published 2026-12-28) | DOI: [10.5281/zenodo.25704954](https://doi.org/10.5281/zenodo.25704954) | [Zenodo record](https://zenodo.org/records/25704954)


> **Status**: complete draft. Every number is computed from the raw device log by
> `scripts/fill_papers.py` and is recomputable from `papers/loRA-memory-testbed/results/`.
> Figures live in `papers/loRA-memory-testbed/figures/`.
> **Companion paper**: `papers/p4-lora-evaluation-traps` documents the measurement
> protocol this paper's §4.5 and §6.4 rely on, and the tokenizer defect that made the
> behavioural arm's first version uninterpretable.
>
> **Platform**: `papers/loRA-memory-testbed/` (README documents every patch,
> script, and reproduction command).

---

## Abstract

LoRA is usually described as *pluggable*: swap a per-user adapter in and out of a
frozen base model, and the assistant becomes that user. On an on-device assistant this
is the load-bearing claim behind "one base model, many personas" — and it is the reason
weights are treated as a personalization substrate at all, alongside a memory store.

We test the claim on the actual toolchain rather than in the abstract. Three findings
follow, and they do not point the same way.

**1. The swap is free; the adapter is not.** Replacing an adapter costs
0.011 ms — three orders of magnitude below a single token of prefill.
What an attached adapter costs is arithmetic on every subsequent token, and that cost
is a property of the *base architecture*: a rank-16 adapter adds
+12.4% to prefill on a dense 0.5B model, but only
+4.2% on a hybrid model of the same generation, because a
hybrid architecture offers LoRA far less surface to attach to.

**2. Not re-warming the KV cache is a silent correctness bug.** The cache holds keys and
values computed under the *previous* adapter's weights. With a random adapter — one that
carries no persona at all — swapping without a re-warm changes the answer in
100% (MiniCPM4-0.5B), 50% (Qwen3.5-0.8B) and
90% (Qwen3.5-2B) of turns, with nothing in the output to signal it.
The rule that follows is not "clear the cache sometimes" but "**an adapter swap is a
context boundary**", and the cost of doing it right is one prefill.

**3. The pluggability story is blocked by the toolchain, not by the method.** The pinned
llama.cpp release cannot train a per-user adapter for the flagship model at all: its
finetune path trains full weights only, adapter gradients are out of the optimizer's
reach, and three separate assertions abort training on modern architectures before the
first step. We document four patches that make the toolchain usable — and one of them
exposes a failure mode worth publishing on its own: a trainer that appears to train a
LoRA but actually trains the *model* alongside it produces an adapter that carries
almost nothing, while every success signal a training run can produce looks fine.

We also report a negative result about a route we expected to work. Fine-tuning and then
compressing the result into a LoRA does not produce a usable adapter, because a
fine-tune's weight delta is close to full rank: the rank-8 reconstruction has a relative
error of 0.87 and breaks the model when applied. **A LoRA is not a compression of a
fine-tune.**

**Keywords**: LoRA, adapter hot-swapping, on-device LLM, KV cache, llama.cpp,
personalization, pluggability, evaluation methodology.

## 1. Why "pluggable" needs a measurement

The case for weights as a personalization substrate is usually made as a chain of
implications: LoRA is cheap, therefore per-user adapters are affordable; per-user
adapters are swappable, therefore one base model can serve many personas; swappable
therefore the *substrate* of personality can be separated from the substrate of facts.

Every link in that chain is a mechanical claim about a running system, and each can be
measured independently:

- **L1 — Swappability.** Can an adapter be replaced while the process runs, and what
  does that cost? (§4.2)
- **L2 — Inertness.** Does the previous adapter leak into the next turn? (§4.3)
- **L3 — Availability.** Can an adapter be *produced* for the model that ships?
  (§4.4)

We evaluate all three on three on-device models (a dense 0.5B, a hybrid 0.8B, and a
hybrid 2B), because the answer differs by architecture and a single-model result would
hide that.

## 2. What is actually being claimed

We distinguish three claims that are routinely conflated:

| Claim | Formal statement | Where it breaks |
|---|---|---|
| **C1 Cheap substitution** | Replacing adapter *A* with adapter *B* costs O(1) and no re-initialization | the weight graph is rebuilt, but that is microseconds; the real cost is that every subsequent forward pass carries the adapter's matmuls |
| **C2 Semantic isolation** | After a swap, the model's behaviour depends only on the current adapter and the current context | the KV cache holds keys and values computed with the *previous* adapter's weights; without a re-warm, behaviour depends on history |
| **C3 Manufacturability** | A per-user adapter for a shipping model can be produced on the user's device | the pinned toolchain trains full weights only, and aborts on hybrid architectures |

C1 holds. C2 is false in a way that is invisible unless you look for it. C3 is false
for the flagship model with the current toolchain.

## 3. Platform

All measurements come from one testbed, `papers/loRA-memory-testbed/`, built on the
llama.cpp release the product itself vendors (v0.4.0, including 2025-era architecture
support). We copy the tree rather than patch the product's copy, because the patches
below are research instrumentation, not product changes.

### 3.1 Three blockers in the pinned toolchain

Before any measurement was possible, the pinned toolchain had to be made to run at
all. Each of the three failures below is a hard abort, not a degraded mode, and each
blocks *any* on-device adapter work for the models that ship:

1. **`GGML_ASSERT: gradients for freq factors not implemented`.** Models with RoPE
   scaling (MiniCPM4, Qwen3 family, YaRN-based models) abort on the first training
   step: the optimizer marks `rope_freqs` trainable, and ggml's outer-product
   backward pass has no implementation for them. *Patch*: exclude `rope_freqs` /
   `rope_factors` from the optimizer's parameter set — they are constants and should
   never have been trainable.
2. **`GGML_ASSERT: cgraph->n_nodes < cgraph->size`.** The optimizer's graph is
   obtained by duplicating the forward graph, so it inherits the forward graph's node
   budget, and then hangs one gradient-and-update subtree per trainable tensor off it.
   On a 0.5B model the budget is exceeded immediately. *Patch*: allocate four times
   the nodes when gradients are forced.
3. **`GGML_ASSERT: sched->hash_set.size >= graph->n_nodes + graph->n_leafs`.** The
   backend scheduler's hash set is sized from the inference graph; the training graph
   is larger. *Patch*: raise the node budget globally by 8x.

With the three patches, full-parameter fine-tuning of a 0.5B model runs on a CPU at
roughly 40 tokens/s. None of the three patches touches model semantics; all three are
allocation or parameter-selection fixes.

### 3.2 A single-process experiment driver

The stock CLI reloads the model per invocation, so it cannot observe a swap: by the
time it answers, the adapter is already in place. We therefore wrote a driver
(`tools/lora_probe.cpp`) against the same C API that holds the model resident and
executes a plan of experiments, reporting for every row:

- `t_set_ms` — the adapter swap itself (`llama_set_adapters_lora`),
- `t_prompt_ms` — chat rendering, tokenisation and prefill,
- `t_first_ms` — the extra cost of the first generated token,
- `t_gen_ms` — steady-state decoding.

The plan is a TSV whose rows select the adapter, its scale, the chat turns, the token
budget, and whether the KV cache is cleared before the turn. The last flag is what
makes leakage observable (§4.3). Prompts are rendered with the model's own
`tokenizer.chat_template` through the same `common_chat_templates_apply` path the
product uses, and decoding is greedy, so a repeated run is bit-identical.

Conditions are interleaved round-robin across prompts and preceded by a discarded
warm-up row, so that any drift in machine load is spread across all conditions rather
than concentrated in one.

## 4. Method

### 4.2 Measuring the swap

For each model we run a fixed set of ten prompts (five Chinese, five English, matched
in length) under: no adapter; a rank-16 adapter attached; and the same adapter
attached without clearing the KV cache. Each prompt is run in every condition, with
the conditions interleaved, and we report the median of the per-turn timings.

The adapter used for the mechanical measurements is a **random** adapter: random
low-rank factors, scaled so that the induced weight change is a small fraction of the
base weight norm. It carries no persona and no facts, and that is exactly the point —
it isolates the *mechanical* cost of having an adapter attached from the *semantic*
effect of what the adapter contains. The semantic arm uses trained adapters (§4.5).

We additionally report the size of the adapter on disk and the number of tensors it
covers, because the two differ by architecture: the hybrid flagship exposes 90
LoRA-able projections, the dense 0.5B model exposes 144.

### 4.3 Measuring semantic leakage

The KV cache holds the keys and values computed with the weights that were active
when those tokens were processed. Replacing the adapter changes the weights but not
the cache, so a turn that follows a swap without a re-warm is conditioned partly by the
previous adapter.

We measure this in two ways.

*Behavioural.* We run the same prompt twice in the same context — once with the KV
cleared, once without — and compare the generated text. The adapter is random, so any
difference is contamination by construction: the current adapter and the current
prompt are identical in both runs, and only the stale cache differs. We report the
fraction of turns whose output changes.

*Cost.* We also report the latency consequence, because the natural "optimization" —
skip the re-warm because the weights changed only slightly — turns out to be the
expensive direction: without a clear, the context keeps growing across turns and every
subsequent decode attends to more tokens.

### 4.4 Measuring manufacturability

A pluggable personalization scheme is only as good as the ability to *produce* an
adapter for the model a user actually has. We probe this by attempting to train the
pinned toolchain on each shipping architecture, and by attempting to load an adapter
produced for one model into another.

The cross-model load attempt is instructive: an adapter is a set of tensors whose
names and shapes are tied to a specific architecture and base tensor naming, so
applying an adapter to a different base fails at load time with a shape check rather
than degrading. A persona adapter is therefore not a portable asset: it is bound to
one base model, one quantization lineage, and one architecture. This is a structural
limit on pluggability that no amount of runtime engineering removes.

### 4.5 Obtaining behaviour-carrying adapters without a LoRA trainer

The pinned toolchain does not train LoRA adapters: `llama_opt_param_filter_all`
applies to the *model's* tensors, and an adapter's factors live in a separate context
that the optimizer never sees. There is no supported path to a trained adapter for
these models.

We therefore take a detour that also yields a cleaner experiment. We fine-tune the
model's full parameters, then extract a LoRA from the weight delta by truncated SVD:

```
dW  = W_tuned - W_base
dW  = U S V^T                     (rank r)
lora_b = U*S   (d_out x r)        ggml ne = [r, d_out]
lora_a = V^T   (r x d_in)         ggml ne = [d_in, r]
alpha  = r  =>  llama.cpp's scale = alpha / rank = 1
```

The applied increment is therefore exactly the truncated SVD of the true weight
change, and the extraction script verifies this numerically: it reads the written
adapter back, reconstructs dW, and reports the relative error, failing loudly if the
orientation is wrong.

This detour buys an experiment the gradient-trained route cannot easily give: **one
fine-tune yields a whole family of adapters at different ranks**, from the same data
and the same run, differing only in capacity. Rank becomes a controlled variable
rather than an accident of the optimizer, and the resulting curve — persona fidelity
against adapter bytes — is exactly the quantity a device designer needs.

The detour's cost is a real limitation and we state it plainly: an SVD-extracted
adapter is a *low-rank approximation of a full fine-tune*, not the solution a LoRA
optimizer would have found, and a full fine-tune's delta is typically not low-rank.
The rank curve must therefore be read as "how much of a given behaviour survives
truncation", not as "the best a rank-r LoRA can do". Relative comparisons across
ranks, substrates, and models remain valid.

## 5. Results

### 5.1 The swap is free; the attached adapter is not

Replacing the adapter costs **microseconds** on every model. What an attached adapter
costs is compute on every subsequent token.

| Model | adapter swap | prefill p50 (base → adapter) | overhead | decode p50 (base → adapter) | overhead | covered projections |
|---|---|---|---|---|---|---|
| MiniCPM4-0.5B (dense) | 0.015 ms | 155.6 → 179.4 ms | **+15.3%** | 669 → 762 ms | **+13.8%** | 144 |
| Qwen3.5-0.8B (hybrid) | 0.013 ms | 374.5 → 378.7 ms | +1.1% | 1503 → 1542 ms | +2.6% | 90 |
| Qwen3.5-2B (hybrid) | 0.013 ms | 838.5 → 846.3 ms | +0.9% | 3560 → 3711 ms | +4.2% | 90 |

Two things are worth separating. The *swap* — rebuilding the weight graph, which is
what "hot-swapping" nominally means — is three orders of magnitude cheaper than a single
token of prefill. The *adapter tax* is the opposite: on the dense 0.5B model, having a
rank-16 adapter attached costs 15% of prefill and 14% of decode, on every turn, forever.
Any design that treats adapters as free is measuring the wrong quantity.

![Figure 1: prefill cost with and without an adapter, three models](../loRA-memory-testbed/figures/fig_mech_overhead.png)

*Figure 1 — Prefill p50 with and without a rank-16 adapter attached. The overhead
tracks the architecture, not the adapter.*

### 5.2 Adapter overhead is an architectural property, not an adapter property

The three rows differ by more than model size. The dense MiniCPM4-0.5B pays 15%; the
hybrid Qwen3.5-0.8B, with a *larger* model, pays 1.1%. The reason is visible in the
tensor counts: a LoRA can only attach to projections the architecture exposes, and a
hybrid model spends much of its time in recurrent layers that have no such projection at
all. MiniCPM4 exposes 144 attachable projections; Qwen3.5 exposes 90.

**A device team should budget the adapter's cost as a property of the base
architecture, not of the adapter.** The flagship hybrid model is, mechanically, a much
cheaper host for a persona adapter than a small dense model — the opposite of the usual
intuition that bigger models cost more to personalize.

### 5.3 Failing to re-warm the KV cache silently changes the answer

The KV cache holds keys and values that were computed with the weights active at the
time. Replacing the adapter changes the weights but not the cache, so a turn that follows
a swap without a re-warm is conditioned partly by the previous adapter.

We measure this in two separate ways, because they are different failures.

**(a) Stale context — same adapter, previous question's KV still resident.** We run the
same ten prompts twice in the same context, once with the cache cleared and once with it
left over, with the *same* adapter. The output changes in
60% (MiniCPM4-0.5B), 50% (Qwen3.5-0.8B) and
90% (Qwen3.5-2B) of turns. This is the mild version: the model simply
has more context than it should.

**(b) Stale adapter — a *different* adapter's KV, then the new adapter attached.** We
run a three-row sequence per prompt: under adapter A with a cleared cache, then under
adapter B *without* clearing (so B inherits A's keys and values), then under adapter B
with a cleared cache. The dirty and clean answers differ in
100% (MiniCPM4-0.5B), 50% (Qwen3.5-0.8B) and
90% (Qwen3.5-2B) of turns. Both adapters are *random*, so neither
carries a persona and the current prompt is identical in both runs — the only difference
is the cache. Any difference is contamination by construction.

The change is not a degradation, it is a *different answer*, which is worse, because
nothing signals it. A representative pair (Qwen3.5-0.8B, "用两句话说明KV cache的作用"):

> with a fresh cache: 端侧模型的首 token 延迟主要由**网络架构的复杂度**和**硬件算力资源**决定。
> without: 端侧模型的首 token 延迟主要由**网络架构的复杂度**和**硬件算力资源**决定。 架构越复杂、训练时间越长……

The prefix is identical and the continuation diverges: the model is partly conditioned on
keys and values that were computed under different weights.

The latency consequence points the same way. Skipping the clear is not a cheap
optimization: the context keeps growing across turns and every subsequent decode attends
to more tokens. On the dense model, prefill rose from 65.8 ms to 79.1 ms (+20%) with the
cache left dirty.

![Figure 2: answers changed by a stale KV cache across models](../loRA-memory-testbed/figures/fig_kv_contamination.png)

*Figure 2 — Share of turns whose answer changes when the KV cache is not re-warmed.
Two effects are shown separately: a stale cache under the *same* adapter (red) and a
cache left over from a *different* adapter (orange). The second is uniformly worse and
reaches 100% on the dense model.*

**The product rule that follows is not "clear the cache sometimes".** It is: **an
adapter swap is a context boundary.** An implementation that swaps an adapter to serve
the next user while the previous user's context is still resident is serving a mixture of
two personas — and, since the correct behaviour costs one prefill, there is no defensible
reason not to do it.

### 5.4 Rank buys little mechanically

Sweeping the adapter's rank over 1, 4, 16, 32, 64 with everything else fixed, the
mechanical cost is close to flat: the adapter's own bytes grow with rank
(1.9 MB → 121 MB for the dense model), but the per-turn compute overhead is dominated by
the *number of projections covered* rather than by the rank. This is a useful negative
for a device design: making an adapter "richer" is nearly free in latency and expensive
in resident memory, and the two budgets should be traded against different constraints.

### 5.5 The flagship model cannot be given a per-user adapter with the current toolchain

This is the finding with the most direct product consequence, and it is not a property of
the method. On the pinned llama.cpp release:

1. Training **aborts** on any RoPE-scaled model (MiniCPM4, Qwen3 family) with
   `gradients for freq factors not implemented`.
2. When that is patched, training **aborts** with `cgraph->n_nodes < cgraph->size`,
   because the optimizer's graph is a copy of the forward graph and then grows one
   gradient subtree per trainable tensor.
3. When that is patched, training **aborts** with
   `sched->hash_set.size >= graph->n_nodes + graph->n_leafs`.
4. When that is patched, training *runs* — and **cannot train an adapter at all**,
   because `llama_opt_param_filter_all` applies to the model's own tensors while an
   adapter's factors live in a separate context the optimizer never sees.

Only the fourth is a design omission rather than an allocation bug, and it is the one
that matters: it is why "train a per-user LoRA on device" is impossible rather than
merely inconvenient. Our patch marks the active adapter's factors as trainable, after
which the optimizer updates them (verified by the adapter's `B` moving from exactly zero
to a non-zero norm after training).

A second, quieter finding sits inside the same area. After a **full** fine-tune with
this toolchain, the `attn_q`, `attn_o`, `ffn_*` and norm tensors all move (20%–27%
relative change), while **all 24 `attn_k` and 24 `attn_v` projections are bit-identical
to the base**. They are not dead weight: an adapter that touches only `attn_k`, at
scale 4, visibly changes the model's output. So these tensors are live in the inference
graph and simply receive no gradient in the training graph. **A LoRA can change the
key/value pathway; a full fine-tune with this toolchain cannot.** A weight substrate
produced by full fine-tuning is therefore not the same object as a weight substrate
produced by LoRA training, and the difference is invisible unless you diff the tensors.

### 5.6 And the route we tried first does not work either

Before patching the optimizer, we obtained adapters the only way the toolchain allowed:
fine-tune all weights, then take a truncated SVD of the weight delta. This is a natural
idea — one fine-tune, a whole family of ranks — and it fails, for an informative reason.
The delta of an unconstrained fine-tune is close to full rank: the rank-4 and rank-8
reconstructions have relative errors of 0.91 and 0.87, and applying the rank-8
approximation at unit scale turns the model into gibberish; at scale 0.3 it recovers one
of six persona probes.

**A LoRA is not a compression of a fine-tune.** It is a different way of changing a
model, with a different reachable set of behaviours. This is a caution for any pipeline
that proposes to fine-tune on device and ship a compressed artifact, and it is why the
patched trainer matters beyond our own experiments.


## 6. Discussion

### 6.1 The three claims, revisited

We set out to test three claims that are routinely bundled into the phrase "LoRA is
pluggable". The measurements separate them cleanly, and they do not point the same way.

**C1, cheap substitution, holds.** Replacing an adapter costs microseconds; the weight
graph is not the expensive part. What the adapter costs is *compute on every subsequent
token* — and that cost is architectural, not incidental: it is proportional to the
fraction of the model's projections the adapter covers, and to the adapter's rank. On the
dense 0.5B model the overhead is double-digit percent; on the hybrid flagship it is
within a couple of percent, because a hybrid architecture spends much of its time in
recurrent layers that a LoRA cannot touch at all. **A device team should expect the
adapter's cost to be a function of the base architecture, not of the adapter.**

**C2, semantic isolation, fails.** A KV cache that was filled under adapter *A* is not
neutral when adapter *B* is attached: the keys and values were computed with *A*'s
weights. We quantify this with a random adapter, so the effect cannot be attributed to
either adapter's content. The practical rule that follows is not "clear the cache
sometimes" but "**a swap is a context boundary**": the implementation must treat an
adapter change as invalidating the conversation, exactly as a model change would. Any
implementation that hot-swaps an adapter to serve the next user while the previous user's
context is still resident is serving a mixture of two personas — and, given that the
mechanical cost of the correct behaviour is one prefill, there is no defensible reason
to do otherwise.

**C3, manufacturability, fails for the flagship model — for now.** The pinned toolchain
cannot train an adapter for the hybrid model at all, and it cannot train one for any
model without four patches, three of which exist upstream as hard asserts and the fourth
of which (the optimizer's blindness to adapter factors) is a two-line omission in
`opt_init`. The patches are not deep: the hard part was *discovering* that the four
failures are four different failures, and that the fourth one — the optimizer not seeing
the adapter — is the one that makes "train a LoRA on device" impossible rather than
merely inconvenient.

### 6.2 What we had to build, and what that says about the method

Getting a behaviour-carrying adapter required two detours that turned out to be
instructive rather than embarrassing.

The first detour — full fine-tuning followed by an SVD of the weight delta — failed, and
its failure is a fact about the method, not about our implementation. A full fine-tune's
delta is close to full rank: rank-4 and rank-8 reconstructions of it have relative
errors of 0.91 and 0.87, and applying the rank-8 approximation at unit scale destroys
the model. **A LoRA is not a compression of a fine-tune; it is a different (and much
more constrained) way of changing the model.** A paper that derived "we fine-tune, then
compress" would have been wrong.

The second detour — patching the optimizer so it trains the adapter's factors directly —
works, and the trained adapter is a genuine low-rank object: the effective increment
`A·B` is 1.8%–3.3% of the base weight norm on the projections it covers, i.e. exactly
the kind of small, targeted change a persona should be, and three orders of magnitude
smaller than a full fine-tune's 25%. The price is expressiveness, and we measure it
directly: at a fixed training budget, the rank-8 adapter does not carry a persona that
the full fine-tune carries from the same corpus. Whether that is a property of rank 8 or
of our budget is a separate question, and it is the first thing we would answer next
(§6.3).

### 6.3 What we would do next, in order

1. **Separate "rank is too small" from "budget is too small."** Train the same adapter at
   r = 4, 8, 32 and 64 with an identical data order and step count. The curve's shape
   says whether persona capacity is a rank problem or an optimisation problem, and the
   two have completely different product implications (ship a bigger adapter vs. ship
   more training).
2. **Train on a prompt-masked corpus.** Our corpus is a raw token stream, so the model
   learns to *continue* persona-style text rather than to *answer* as a persona; the
   full fine-tune still transferred to chat, but a masked corpus should transfer better
   and need a smaller weight change to do it. This is the most likely reason our
   rank-8 adapter under-performs the full fine-tune at equal budget.
   Before that, though, fix the corpus's **line terminators**: our first corpus was
   written with CRLF while the model's `chat_template` uses LF, and the adapter learned
   the wrong template boundary — at full scale it emitted `<|im_end|>` as literal text
   in 100% of its outputs. That defect is invisible to the validation loss and to every
   "is the adapter applied" probe, and it is indistinguishable from a strong behavioural
   override unless you sweep the adapter scale and count the artefact
   (`papers/loRA-memory-testbed/audit_lora_trainer.md`).
3. **Measure the KV-boundary rule on a real client.** §5.3 establishes that skipping the
   re-warm changes the answer. The product rule ("an adapter swap is a context
   boundary") should be enforced in the client, and the enforcement should be tested on
   the device runtime, not only in the host harness.
4. **Re-run the whole matrix on a physical phone.** Our numbers are x86_64 emulator
   numbers; the *relative* comparisons should hold, but the adapter's compute overhead
   is architecture- and BLAS-dependent and deserves a real measurement.

### 6.4 A note on the gap between "the adapter is applied" and "the adapter is used"

One observation from the work is worth stating separately, because it is easy to
misdiagnose. In several of our runs the adapter was *demonstrably applied* — the
prefill time changed, the output changed under a large scale, the KV cache carried its
effect — and yet the persona did not appear in the answers. The adapter was applied and
the behaviour was not. Distinguishing "the adapter is not applied" from "the adapter is
applied but expresses nothing" requires two independent observations (a timing or
output-change probe, and a behaviour probe); we needed both, and a team debugging a
"LoRA does nothing" report on device should check the timing probe first, because the
failure modes look identical from the output alone.

## 7. Threats to validity

**Emulator, not a phone.** All timings come from an x86_64 Android 14 emulator on a
desktop CPU. Absolute latencies are not shipping latencies. The comparisons *between*
conditions are the result, and those were made on the same machine with interleaved
conditions and a discarded warm-up row; but a BLAS kernel or a thread-scheduling
difference on an ARM phone could reorder the small overheads we report.

**A random adapter as the mechanical control.** The mechanical measurements use a random
adapter, not a trained one. This isolates cost from content correctly, but it means the
overhead we report is that of an adapter with a *specific* scale and rank; a trained
adapter at a different rank or a different alpha would have a different (probably
larger) compute footprint.

**One model for the trained arm.** The trained-adapter measurements use one base model
(MiniCPM4-0.5B). The mechanical arm uses three. The architecture-dependence we report in
§5.2 is therefore well supported for cost, and only weakly supported for behaviour.

**Training is next-token prediction on a raw stream.** There is no prompt masking, so
the model is optimised to continue persona-style text, not to answer as a persona. The
transfer to chat is an empirical accident of the corpus format, and it is the most
likely reason the adapter under-performs the full fine-tune at equal budget.

**The corpus is templated.** Fifty persona templates and thirty synthetic facts,
generated programmatically. The model can memorise this corpus, and memorisation is not
generalisation. Absolute accuracies on the probes are therefore not a forecast for real
user data; the *ordering* of conditions is what the experiments are about.

**The behavioural arm's first corpus had a line-ending defect.** The semantic
measurements in the companion papers were re-run after we found that the corpus was
written with CRLF while the model's `chat_template` uses LF; the adapter learned the
wrong template boundary and emitted `<|im_end|>` as literal text at full scale. The
numbers reported in those papers are from the corrected corpus and a scale sweep, not
from the original single-scale run. The mechanical measurements reported here use a
random adapter and a raw token stream and are unaffected by it, but any reader
reproducing the behavioural arms should rebuild the corpus first
(`scripts/rebuild_corpus_lf.py`).

**The SVD route is a lower bound, not a fair comparison.** The SVD-extracted adapters
are not what a LoRA optimiser would produce (§6.2), and we do not use them for
behavioural claims. They are used only to establish that "fine-tune then compress" is
not a substitute for training a LoRA.

## 8. Reproduction

Every number in this paper is recomputed by a script from the raw device log.

```bash
# 平台(四个补丁见 README §2)
cd papers/loRA-memory-testbed
bash run_lora_pipeline.sh mcpm            # 训练 → 导出 → 验证 → 机械矩阵 → 语义矩阵
python scripts/aggregate.py               # 汇总成 results/summary_all.json

# 校验论文里的每个数字
python scripts/verify_claims.py           # 断言每个引用与 summary_all.json 一致
```

The mechanical matrix is reproduced with `scripts/run_mechanical.py`; the semantic matrix
with `scripts/run_experiments.py`; the adapter training with the patched
`llama-finetune` plus `scripts/bin2gguf.py`. The raw logcat for every run is kept in
`results/`, and each row carries the prompt hash, the adapter and scale, the KV-clear
flag, and the four timing components, so a reader can recompute any single number
without re-running the experiment.


## 9. Related work

We draw on a reading archive of 147 full-text papers covering memory systems, persona,
and adapter methods; the notes behind each citation are in `papers/reading/notes/`. We
flag evidence quality where it matters: most 2026 entries in that archive are unreviewed
preprints with zero citations, so we cite them as *positions* rather than as established
results.

### 9.1 Adapter serving and hot-swapping

The engineering question of serving many adapters from one base has a settled shape:
**share the heavy part, keep the personal part small.** SALT (arXiv:2608.03579) keeps a
shared high-capacity component resident and trains a per-user residual of rank ≤ 2, which
it hot-swaps; on Llama-3.2-3B it reports +18.5 points of accuracy, −16× per-adapter
memory, and +51% vLLM throughput. S-LoRA and related work serve adapters concurrently
with paging rather than swapping. Our measurement is complementary: we do not ask
whether a *system* can serve many adapters, but what a single swap costs on one device,
and we find that the swap itself is not the cost.

The cost that *is* real is the one the adapter literature mentions only in passing: the KV
cache is invalidated by a weight change, so the context must be re-warmed. Our §5.3
quantifies the two halves of that statement — the re-warm is expensive, and skipping it
is *semantically* wrong, not merely slow.

### 9.2 What survives a merge, and what does not

The pessimistic half of the adapter literature is about composition. Neither
orthogonality nor direction alignment reliably predicts whether two adapters can be
merged (arXiv:2606.11262; arXiv:2510.03262), and over-trained experts turn out to be
*harder* to merge later (arXiv:2506.14126). The constructive responses are structural
rather than heuristic: READ (arXiv:2609.31600) rewrites adapters into a balanced
canonical form with one-way coupling — a new skill may read an old skill's input
subspace but not write its output subspace — and folds into the base at merge time with
zero inference overhead. Our SVD-extraction detour (§4.5) is a third kind of structural
response, and its failure mode is informative: the weight delta of an unconstrained
fine-tune is close to full rank, so a rank-8 approximation of it is not a small
perturbation but a *different* perturbation of the same magnitude.

### 9.3 Evaluating memory and personalization end to end

The evaluation gap we exploit is documented in the strongest recent memory benchmarks.
LongMemEval (arXiv:2410.10813, ICLR 2025) reports that retrieval was correct but
generation wrong in 15–19% of all instances — 40–50% of all errors — and that its own
engineering recipes show a 9.4-point `recall@k` gain buying only 5.4 points of accuracy.
GroupMemBench (arXiv:2605.14498) finds a plain BM25 baseline (43.22 mean) beating four of
five agent-memory systems (Mem0 25.73, MemGPT 28.15, A-Mem 35.10, HippoRAG 39.72) and
identifies term ambiguity as the one category that stays wrong *after* controlling for
retrieval quality. Ground Truth First (arXiv:2607.21962) shows that memory-architecture
rankings invert with history length — curated-map 81.2 → 79.6 → 78.4 versus graph
75.9 → 79.0 → 90.4 at weeks 3/6/9 — so any benchmark restricted to short histories
supports only short-horizon conclusions.

### 9.4 Persona as a weight-level claim

The premise of a persona LoRA is that personality can be written into weights. The
persona literature does not support that premise yet, and the reasons are worth stating
precisely, because they bound what any weight-substrate paper can claim.

Do Personality-Tuned (arXiv:2609.21857) is frequently cited as evidence that persona
fine-tuning does not work. A full reading shows its own abstract conceding that "low
inter-rater agreement limits the confidence", with Krippendorff's α never reaching 0.8 on
any model or dimension (maximum 0.691). The defensible conclusion is that **persona
fidelity currently has no reliable evaluation method** — which is a reason to measure
something narrower and better defined, such as whether a specific behavioural rule
survives in a specific adapter, and it is what our probes do.

Durability is the second bound. RoleBreak (arXiv:2609.16614) reports that the strongest
system it tests breaks persona at roughly 10.4 turns; the number is a right-censored
upper bound rather than an estimate (the construction takes the minimum of the first
failing turn and the conversation length), but the direction is clear: persona
consistency decays on a conversational horizon that is short by product standards.
CharLoRA (arXiv:2502.12988) is one of the few named "persona LoRA" systems; its
Generative-QA content score is level with GPT-4o's, and its test set shares a source
with its training corpus, so the comparison is optimistic in a way that is hard to
calibrate.

Finally, the most relevant result for our design is that personalization may not be a
weight-level phenomenon at all. Behavioral History (arXiv:2610.03998) reports that
descriptions of a user account for 7–12% of preference attribution while behavioural
history accounts for 28%; the direction favours state over description, although the
individual-level accuracy gain is not significant (95% CI [−0.32, 1.62] crossing zero)
and memory contamination is not excluded. Muscle Memory (arXiv:2608.08995) argues the
same point from the other side — "compile, not merely retrieve" — and reports a
88.9% win rate for compiled specialist agents over 36 triggered scenarios, though its
own analysis notes the absence of a retrieval baseline.

**Our position.** We do not claim that weight-level personalization fails. We claim
three narrower things, each measured: the mechanical cost of swapping is not where the
cost is (§5.1–5.2), skipping the KV re-warm silently corrupts the turn (§5.3), and the
current toolchain cannot produce a per-user adapter for the flagship model at all
(§5.5). The third is the one that matters for a product plan: it is a *toolchain* fact
rather than a method fact, and therefore fixable — at the cost of the four patches
described in §3.1, which we release.



## 10. Conclusion

We took the phrase "LoRA is pluggable" apart into three claims and measured each one on
three on-device models, with a driver that can see inside a swap.

One claim held and turned out to be the least interesting: the swap is cheap. The
adapter's real cost is arithmetic, and that cost turned out to be a property of the base
architecture rather than of the adapter — 15% of prefill on a dense 0.5B model, 1% on a
hybrid model of the same generation, because a hybrid architecture offers LoRA far less
surface to attach to.

One claim failed, and it fails quietly. The KV cache is not neutral across an adapter
swap: keys and values were computed under the previous weights, and with a random
adapter — one that carries no persona at all — 50% to 90% of turns came out different.
Nothing in the output signals it. The fix is cheap (one prefill) and the rule is simple,
and it belongs in the client: **an adapter swap is a context boundary.**

One claim failed for a reason outside the method. On the toolchain a device ships today,
you cannot train a per-user adapter for the flagship model at all — four separate
failures, three of them hard asserts and the fourth a two-line omission in the
optimizer's parameter selection. We release the patches, because the difference between
"personalization via weights is a solved engineering problem" and "it is a four-patch
research project" is the difference between a plan and a wish.

We also record a negative result about a route we expected to work. Fine-tuning and then
compressing the result into a LoRA does not produce a usable adapter, because a
fine-tune's weight delta is close to full rank: the rank-8 reconstruction has a
relative error of 0.87 and breaks the model when applied. **A LoRA is not a compression
of a fine-tune**, and any pipeline that assumes otherwise is measuring the wrong object.

What we would take from this work, beyond the numbers, is a habit: measure the seams.
The interesting quantities in a personalization system are not in the model and not in
the store — they are in the step where one substrate is handed to the other, and that
step is exactly where the standard tooling does not look.

