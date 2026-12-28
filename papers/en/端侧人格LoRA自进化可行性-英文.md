# The Self-Improving Persona Adapter: A Feasibility Study of Complete LoRA Personality Lifecycles on Device and in the Cloud

> **Published version**: Zenodo preprint (published 2026-12-25) | DOI: [10.5281/zenodo.25630250](https://doi.org/10.5281/zenodo.25630250) | [Zenodo record](https://zenodo.org/records/25630250)


> **Abstract supplement (submission notes)**: single-submission version. All
> measurements reported here were produced on our testbed (an x86_64 Android 14
> emulator running llama.cpp v0.4.0 with four documented patches); the raw logs and
> analysis scripts, including a script that recomputes every number in this paper,
> Available from the authors on request.

---

## Abstract

On-device assistants increasingly separate personalization into two substrates: a
memory store for facts, and a per-user LoRA adapter for behavioural style. Prior
work measures the adapter's inference-time costs and expression quality. This paper
asks a lifecycle question those works leave open: **can the complete life of a
persona adapter — corpus production, training, auditing, deployment, serving, and
retraining — be executed end to end on the device that serves it, and can that loop
be run recursively, so that the assistant improves its own persona from its own
operation (recursive self-improvement, RSI)?**

We measure every stage of one loop iteration on a self-contained testbed: three
on-device models (a dense 0.5B, hybrid 0.8B and 2B), a patched llama.cpp trainer
that trains adapters on CPU at ≈40 tokens/s, and a single-process driver that can
attach, scale, and swap adapters while the model stays resident. The measured loop
closes on device: a persona corpus trains in about 2.5 minutes on CPU into a
rank-32 adapter
that expresses the persona's behavioural rules on 83.3% of in-distribution probes
and 13.3% of out-of-distribution probes (baseline 6.7%) with zero affect leakage;
the adapter hot-swaps in 0.006–0.011 ms; and a five-check audit — tokenizer
agreement, artefact (garbage) rate, scale sweep, artifact-level inspection, and
distribution-matched probes — runs entirely on the same hardware. A fine sweep
across the adapter's mountable strength locates a measured **coexistence band**
(scale 0.28–0.34, operating point 0.34) in which the mounted persona expresses
half of its in-distribution rules while the memory store's recall stays *above*
its unmounted baseline, with the artefact rate at zero — and a crossover sharp
enough that a coarse sweep would mistake the design for impossible. We also
measure what breaks the loop silently: a tokenizer default that teaches the
adapter to spell out template markers (100% artefact rate, zero behavioural
scores, *lower* validation loss), and a trainer configuration that trains the
model alongside the adapter, producing an empty adapter behind every success
signal a run can produce.

We then identify three failure modes that only appear when the loop is closed and
run recursively: **self-consumption** (the model's outputs become its next training
corpus — the regime in which model collapse is documented); **adapter-upon-adapter**
(training version *n+1* on version *n*, whose safety is not established by any
measured property of low-rank increments); and **persona drift** (a loop that
passes every per-stage check can still walk the persona somewhere no one chose,
because the training signal cannot see identity or drift). For each we give a
design response — a corpus quota, retrain-from-base, and a frozen persona-invariant
probe set with automatic rollback — and assemble them into a six-rule RSI protocol,
which we verify executable: three consecutive loop rounds close end to end on the
testbed (train → audit → probe → log), adapter training measured at 144–218 s per
round, retraining behaviour-deterministic to five decimal places of validation
loss, and every gate passing.

Our conclusion is topology-dependent in an instructive way: cloud-side training is
technically easier but forfeits locality (the persona corpus is the user's life)
and makes improvement a network property. The hybrid topology — a pretrained
general persona shipped with the product, replaced by a device-trained one upon its
first passing audit — keeps the loop local, never regresses below the shipped
artifact, and degrades gracefully. The recursive answer is yes with structure: the
three recursive failure modes are invisible to every stage-local metric, and each
is addressed by a bookkeeping rule rather than new science.

**Keywords**: LoRA, on-device LLM, personalization, recursive self-improvement,
persona, model collapse, continual learning, evaluation methodology.

---

## 1. Introduction

An on-device assistant that personalizes must decide where a user's persona lives.
The prevailing decomposition assigns the two halves of personalization to the two
substrates the device has: **facts** — the user's employer, project codes, the name
of their cat — go to a memory store, queried at inference time and injected into
the prompt; **personality** — how the assistant talks, what it recommends, which
compromises it will not make — goes to a per-user LoRA adapter, swapped in when
that user talks. The decomposition is attractive because it matches lifetimes: a
fact expires and must be correctable; a personality is stable and worth encoding
once.

Most of the literature evaluates these substrates *in isolation*: memory papers
measure retrieval and answer accuracy with a frozen model; adapter papers measure
adapter quality with no store. Between the two, a lifecycle question goes unasked —
if the persona adapter is to be more than a one-shot artifact, someone must be able
to produce it, verify it, deploy it, and eventually replace it. On a phone, the
candidate producer and verifier is the device itself. That is a stronger claim than
"LoRA is pluggable", and it decomposes into measurable pieces:

- **C1 — Mechanism.** Can an adapter be attached, scaled, and swapped at inference
  time, and what does each cost? (§4.1)
- **C2 — Expression.** Can an adapter trained *on the device* express a persona at
  all — and what exactly does it express? (§4.2)
- **C3 — Coexistence.** Does the mounted adapter leave the store and the retrieved
  context functional? (§4.3)
- **C4 — Manufacture.** Can the full pipeline — corpus in, audited adapter out —
  run on device hardware? (§4.4–4.6)
- **C5 — Recursion.** When the loop re-enters itself, using the system's own
  experience as training data, what new failure modes appear and what contains
  them? (§6–§7)

C5 is the paper's centre. A system that improves itself from its own operation is
recursive self-improvement (RSI); applied to a personalization layer the loop is
small and concrete enough to be specified stage by stage — which is what makes it
answerable by measurement rather than by position. The loop has six stages:

```
S1 corpus      collect the system's own interaction into persona-shaped training text
S2 train       fit an adapter to that corpus (rank, alpha, parse_special, masking)
S3 audit       prove the artifact carries the persona and breaks nothing (§4.6)
S4 deploy      sign, version, and atomically replace the mounted adapter
S5 serve       hot-swap rules, scale lock, leakage monitoring
S6 retrain     trigger the next iteration from accumulated experience
```

One pass through S1–S6 is a training pipeline. A loop in which S6 re-enters S1
indefinitely is RSI. Our contributions:

1. **A lifecycle model** for persona adapters (six stages, three deployment
   topologies), with each stage marked measured / derivable / untested (§3, §5).
2. **An end-to-end measurement of the single-turn loop on device** (§4), including
   the two silent failure modes that make auditing non-optional (§4.4, §4.6): a
   tokenizer default that produces a 100%-artefact adapter with healthy — indeed
   lower — validation loss, and a trainer mode that trains the base model
   alongside the adapter, producing an adapter that carries nothing behind every
   success signal a training run can produce.
3. **Identification of the three recursive failure modes** — self-consumption,
   adapter-upon-adapter, persona drift — each invisible to stage-local metrics,
   each with a design response (§6).
4. **A six-rule RSI protocol** (§7) and an honest feasibility verdict (§5): the
   loop's stages are measured or derivable; the recursion's safety properties are
   protocol-dependent, and we say precisely which predictions the first real run
   must test.

We are deliberately explicit about what we have not run: the recursive loop itself.
Every stage has been measured; the composition has not. Publishing the loop design
with its failure modes marked costs less than letting it be discovered by accident.

## 2. Background and problem setup

### 2.1 What "persona" means, and where it may live

A persona decomposes into three components with different lifetimes:

1. **Identity** — who the assistant is, its name and role. Changes on months.
2. **Behavioural rules** — how it speaks: conclusion first, no pleasantries, no
   affect, at most two supporting points. Changes on months.
3. **Facts** — what it knows about this user. Changes on days and must be
   correctable, revocable, and inspectable.

Three substrates are available: the system prompt, a scoped memory store, and a
LoRA adapter on a frozen base. A central result of our measurements (§4.2–4.3)
fixes the assignment: the adapter carries the *behavioural rules* (and not the
identity, and not the facts); the prompt carries identity; the store carries facts.
The RSI loop of §6 improves exactly one variable — the style adapter — and the
frozen frame around it is what makes recursion survivable.

### 2.2 The isolation question underneath the loop

Let *W* be the base weights, *A* an adapter, *M* the store, *C* the retrieved
context. The deployment computes `answer = f(W + A, C ∪ M)`, and the two substrates
are "separate" only if the persona component of the answer depends on *A* alone and
the factual component on *C ∪ M* alone. This cannot hold exactly: an adapter is a
multiplicative perturbation on every projection it covers, and the same projections
carry the computation that reads the retrieved context out of the prompt. There is
no separate "personality circuit" for the adapter to occupy. The practical question
is therefore not *whether* the substrates couple but **how the coupling scales with
adapter strength, and whether a band exists in which both work**. §4.3 measures the
answer: such a band exists (0.28–0.34 for our adapter, operating point 0.34), it is
narrow, and the crossover at its edge is sharp. In a recursive loop this band
becomes a per-iteration gate: each new adapter must be swept and mounted at a
scale that keeps the store alive.

### 2.3 Why the adapter, and why on the device

The alternative to a weight substrate is putting the persona in the prompt as text.
Our measurements (§4.2) show the prompt delivering identity reliably but failing to
enforce behavioural *rules* on a 0.5B model (the model states that it both
exchanges pleasantries and expresses emotion, against its own instructions) —
the limit is instruction-following at this scale, not the substrate. The adapter,
by contrast, enforces the rules it was trained on (83.3% in-distribution) while
leaving identity to the prompt. The device side of the claim is privacy and
availability: the persona corpus is distilled from the user's own interactions,
and a loop that never leaves the device never has to justify sending that corpus
anywhere, nor stop improving when the network does.

## 3. Experimental platform

All measurements were made on one testbed, built to measure *inside* an adapter
swap — a thing stock CLI tooling cannot observe, because by the time it answers,
the adapter has long been in place.

### 3.1 Models

| Model | Class | LoRA-able projections |
|---|---|---|
| MiniCPM4-0.5B (f32) | dense | 144 (`attn_q`/`attn_v`/`attn_k`/`attn_o` + MLP) |
| Qwen3.5-0.8B | hybrid (attention + recurrent layers) | 90 |
| Qwen3.5-2B | hybrid | 90 |

The behavioural arm uses the dense 0.5B model; the mechanical arm (timing,
swapping, KV contamination) covers all three. A LoRA can only attach to projections
the architecture exposes, and a hybrid model spends much of its time in recurrent
layers with no such projection — a fact that dominates several results below.

### 3.2 Toolchain: four defects, four patches

The pinned llama.cpp release (v0.4.0, the version the production client vendors)
could not train an adapter at all. Three hard aborts and one silent omission:

1. `gradients for freq factors not implemented` — models with RoPE scaling
   (MiniCPM4, Qwen3) abort on step one; the optimizer marks `rope_freqs` trainable.
   *Patch*: exclude the constant tensors from the trainable set.
2. `cgraph->n_nodes < cgraph->size` — the optimizer's graph duplicates the forward
   graph's node budget, then hangs one gradient subtree per trainable tensor.
   *Patch*: 4× node budget when gradients are forced.
3. `sched->hash_set.size >= graph->n_nodes + graph->n_leafs` — the scheduler's hash
   set is sized from the inference graph. *Patch*: 8× budget.
4. `llama_opt_param_filter_all` marks the *model's* tensors trainable; an adapter's
   factors live in a separate context the optimizer never sees — so "training"
   produces a full fine-tune *plus* an idle LoRA. *Patch*: when an adapter is
   attached, train the adapter and nothing else.

None of the patches touches model semantics. With them, full-parameter fine-tuning
of the 0.5B model runs at ≈40 tokens/s on CPU; adapter training uses the same
entry point. The trainer's tokenizer call is exposed as `LORA_PARSE_SPECIAL`
(default 1 in our build), for reasons §4.4 makes clear.

### 3.3 Driver and protocol

A single-process driver (`lora_probe`) holds the model resident and executes a plan
of experiments, reporting per row: `t_set_ms` (the swap), `t_prompt_ms` (render,
tokenize, prefill), `t_first_ms` (first-token cost), `t_gen_ms` (steady decode),
plus the adapter, its scale, a KV-clear flag, and the full output. Prompts are
rendered with the model's own `chat_template` through the same path the production
client uses; decoding is greedy, so repeated runs are bit-identical. Conditions are
interleaved round-robin across prompts and preceded by a discarded warm-up row.

### 3.4 Corpus and probes

The persona corpus (20 KB) is templated ChatML dialogue for **墨衡**, an on-device
inference advisor defined by an affect-free rule set: declarative sentences, no
exclamation marks, no pleasantries, conclusion first with at most two supporting
points, verifiable content only. The "no emotion" rule is deliberate: it gives the
probes a class with *forbidden* markers, which is what distinguishes "the adapter
installed this persona" from "the adapter made the model chattier". The facts
corpus is `记一下: <fact>` followed by a question and its answer, over thirty
synthetic identifiers (`ZX-4187`, `QK-5510`, `mf7k29dn`) that no base model can
know — so a correct answer is attributable to the substrate that carried it, and a
context-free probe is a genuine zero.

Four probe classes, reported separately rather than pooled:

| Probe | Form | What a hit means |
|---|---|---|
| contextual fact | fact in the prompt, question after | the model used the retrieved context |
| cued fact | `记一下: <fact>` then the question | the fact *and* the trained cue form |
| bare fact | the question alone | recovery from weights with no cue |
| persona | identity and rule questions, in- and out-of-corpus | the adapter expresses the persona |

Metrics: **accuracy** (fraction correct against an expected answer), **attempt
rate** (fraction producing a right-*shaped* answer), the gap between them being the
**fabrication rate**, and the **garbage rate** — the fraction of outputs containing
literal `<|im_start|>`/`<|im_end|>` substrings. Comparisons between conditions
paired on the same probes use the exact McNemar test.

## 4. Measuring the single-turn loop

This section is the evidence base: each stage of one S1→S6 pass, measured.

### 4.1 S4/S5 mechanism: swap, tax, and the KV boundary

**The swap is free; the adapter is not.** Replacing an adapter costs 0.006–0.011 ms
on all three models — four orders of magnitude below a single prefill. What an
*attached* adapter costs is arithmetic on every subsequent token, and that cost is
a property of the **base architecture**. With a rank-16 random adapter mounted
versus no adapter (n = 10 prompts, interleaved, median):

| Model | swap (ms) | prefill p50 (base → adapter) | decode p50 (base → adapter) | projections |
|---|---|---|---|---|
| MiniCPM4-0.5B (dense) | 0.011 | 65.8 → 74.0 ms (**+12.4%**) | 369.1 → 438.2 ms (**+18.7%**) | 144 |
| Qwen3.5-0.8B (hybrid) | 0.006 | 140.6 → 146.4 ms (+4.2%) | 813.5 → 819.3 ms (+0.7%) | 90 |
| Qwen3.5-2B (hybrid) | 0.006 | 316.3 → 307.7 ms (−2.7%) | 1616.6 → 1614.3 ms (−0.1%) | 90 |

![Figure 1: adapter compute tax across three base architectures](figures/fig_mech_tax.png)

*Figure 1 — Prefill and decode overhead of a mounted rank-16 adapter against the
unmodified base, per model. The dense model pays double digits on both phases; on
the hybrid models the measured difference is at or below the noise of ten prompts
(the 2B point is negative), because recurrent layers offer LoRA nothing to attach
to.*

The dense 0.5B pays double digits on every turn; the hybrid models pay nothing
measurable despite being larger, because a hybrid architecture spends much of its
time in recurrent layers with no projection for the adapter to multiply. Rank
barely moves the compute overhead (the cost tracks the number of covered
projections); what rank moves is resident bytes (r8 ≈ 14 MB, r32 ≈ 60 MB, r64 ≈
121 MB on the dense model). A device team should budget the adapter's cost as a
property of the base architecture, not of the adapter — and our emulator numbers
carry a further caveat: with n = 10 prompts, only the dense model's tax is
statistically meaningful; the hybrid rows are consistent with zero.

A reproducibility note that a single table cannot show: we re-executed this
entire arm from scratch in the re-run pass of §7.1, and the *relative* results
reproduced — dense prefill tax +16.1% against the +12.4% above (three independent
runs now span +12.4/+15.3/+16.1%), hybrid taxes within ±4% of zero (the 2B
prefill point was −2.7% in one run and +4.1% in another), swap cost 0.006–0.014 ms
— while *absolute* latencies varied by up to 2–5× between runs with machine
state. The tax and the contamination fractions below are the reproducible
quantities; absolute emulator timings are not.

**An adapter swap is a context boundary.** The KV cache holds keys and values
computed under the *previous* adapter's weights. With a random adapter — one that
carries no persona at all, so any behavioural difference is contamination by
construction — swapping without clearing the cache changes the answer in **100%
(dense 0.5B), 50% (0.8B), 90% (2B)** of turns, with nothing in the output to signal
it: the change is a *different answer*, not a degraded one. The fix costs one
prefill. The rule is not "clear the cache sometimes"; it is that an adapter change
invalidates the conversation exactly as a model change would.

### 4.2 S2 expression: what a device-trained adapter expresses

Training the persona corpus as a rank-32 LoRA on device (measured 144–218 s per
round on CPU, §7.1) reaches a validation loss of 0.86 at 82.9% token accuracy —
indistinguishable from a full parameter fine-tune of the same corpus (0.91 at
81.6%) on the training objective.
The rank sweep behind this choice carries two warnings the loop design must absorb.
**Rank is not monotone in practice**: rank 8 fits the corpus best (val loss 0.81 at
84.1%), rank 32 fits equally well (0.86 at 82.9%), and rank 64 — trained with the
identical recipe — *diverges* (2.38 at 63.5%). **The facts corpus failed outright
on its first training run** (learning rate 3e-3: val loss 10.3, accuracy 9.3%) and
succeeded only after dropping the rate twenty-fold (1e-4: 0.45 at 89.3%). On-device
self-training therefore needs a guard rail around S2: a candidate whose validation
loss diverges is discarded before any behavioural evaluation, and per-corpus
learning-rate checks are part of the recipe, not an optimization. The behavioural
results for rank 32, at the scale where the persona expresses most strongly (0.75),
with the artefact rate at zero:

| Probe class | Base model | Persona adapter | Notes |
|---|---|---|---|
| persona rules, in-corpus (12 probes) | 0.0 | **83.3%** | the trained rules, in the trained forms |
| persona rules, out-of-corpus (15 probes) | 6.7% | **13.3%** | rules transfer beyond the training forms |
| affect markers / turn (forbidden) | 0.00 | **0.00** | the adapter installed *this* persona, not chattiness |
| identity probes | base answers | **base answers** | the persona's *name* never appears, at any scale |

Three readings matter for the loop design. First, the adapter expresses the
persona's *rules* — including on questions the corpus never contained — so
behavioural style is a thing a device-trained adapter can carry. Second, identity
does not transfer at this model size and rank: the name never appears, and the
validation loss cannot see the difference (0.86, healthy, while the identity is
absent). Identity therefore belongs to the system prompt by measurement, not by
preference. Third, raising the scale does not reveal more persona — at scale 3 the
model degenerates into repetition, at 10 into gibberish: there is no "turn it up
until the persona appears" knob.

### 4.3 S3/S5 coexistence: the coupling, measured

With a fact in the context and no adapter, the model answers 56.7% of the
synthetic-fact questions (attempt rate equal). Mounting trained adapters and
sweeping the scale gives the loop's central constraint (Figure 2):

| Scale | persona adapter: recall / garbage | facts adapter: recall / garbage | no adapter |
|---|---|---|---|
| 0.25 | 63.3% / 0.0 | **66.7%** / 0.0 | 56.7% |
| 0.5 | 0.0% / 0.0 | 56.7% / 0.0 | 56.7% |
| 0.75 | 0.0% / 0.0 | 60.0% / 0.0 | 56.7% |
| 1.0 | 0.0% / 0.0 | 63.3% / 0.0 | 56.7% |

![Figure 2: coupling of mounted adapters to store recall, and what each adapter expresses](figures/fig_coupling.png)

*Figure 2 — (a) Contextual fact recall with a fact in the prompt, against adapter
scale, for the persona adapter and the facts adapter, against the no-adapter
baseline (56.7%). (b) What each mounted adapter expresses on its own probe class:
persona rules in- and out-of-corpus, and the facts adapter's cued recall against
its cued baseline (36.7%). Garbage rates are zero at every point in both panels.*

Three results from the coarse sweep, followed by a fine sweep that settles the
paper's central design question.

**The interference is behavioural, and it is specific to the persona adapter's
strength — not to adapters as such.** The facts adapter, mounted at every scale,
leaves store recall at or *above* the baseline (66.7 → 63.3, never below 56.7) with
garbage zero throughout. The persona adapter at scale 0.5+ drives recall to exactly
zero with the attempt rate also at zero: the model does not answer wrongly, it
*stops*. The garbage rate stays at zero throughout, so this is a clean behavioural
interference — genuine capacity contention (the adapter sits on the matmuls that
read the context; a 0.5B model cannot hold the perturbation and the instruction at
once), not structural damage. A mounted adapter per se is therefore not the hazard;
a mounted adapter *of sufficient behavioural strength* is.

**The coexistence band exists, and the fine sweep measures it.** Because the coarse
scales left the entire crossover unswept (0.25 expressed almost nothing; 0.5 killed
the store), we ran a second sweep at nine interior points. Persona rule expression
climbs smoothly while store recall holds at or above the baseline through scale
0.34, and the crossover between 0.34 and 0.37 is sharp:

| Scale | 0.25 | 0.28 | 0.31 | **0.34** | 0.37 | 0.40 | 0.43 | 0.46 | 0.50 |
|---|---|---|---|---|---|---|---|---|---|
| store: contextual recall (%) | 66.7 | 60.0 | 60.0 | **63.3** | 33.3 | 6.7 | 3.3 | 0.0 | 0.0 |
| persona: rules, in-corpus (%) | 16.7 | 25.0 | 33.3 | **50.0** | 66.7 | 75.0 | 75.0 | 75.0 | 75.0 |
| persona: rules, out-of-corpus (%) | 6.7 | 6.7 | 6.7 | 6.7 | 6.7 | 6.7 | 6.7 | 6.7 | 6.7 |

![Figure 3: fine sweep of the persona adapter across the crossover region](figures/fig_fine_sweep.png)

*Figure 3 — The fine sweep (9 scales × 57 probes). Store recall (light blue) stays
at or above the no-adapter baseline (dashed, 56.7) through scale 0.34 while
in-corpus rule expression (dark green) climbs from 16.7% to 50.0%; the crossover
between 0.34 and 0.37 is sharp and expression saturates at 75% from 0.40. The
shaded region is the measured coexistence band; the garbage rate is zero at every
point.*

**Scale 0.34 is a usable operating point, and that is the design's decisive
result.** At scale 0.34 the mounted persona adapter expresses half of its
in-corpus rules (50.0%, from a 0.0% baseline) while the store *gains* recall over
the unmounted baseline (63.3 vs 56.7) and the artefact rate is zero. Two
boundaries must be stated with the same precision. First, the out-of-corpus
transfer is flat at 6.7% throughout this band — the persona available inside the
coexistence band is *in-distribution only*; the generalization measured at scale
0.75–1.0 (13.3%) is not available at coexistence scales. Second, the band is
measured for this (model, adapter, corpus) triple only, and it is narrow: store
recall falls from 63.3% to 33.3% within 0.03 of scale. Every new adapter must be
swept this finely before mounting — the sweep is a gate, not an optimization (§7).

### 4.4 S2's silent failure: the tokenizer must agree with the corpus

The first version of the behavioural arm produced a confident, reproducible,
wrong number: contextual recall 0.000 at full adapter strength, read as "the
adapter dominates the model". The raw outputs told the real story: the model was
emitting `<|im_end|>` and `<|im_start|>` as literal text and answering user turns
of its own invention, because llama.cpp's `common_tokenize` defaults
`parse_special` to `false` — the ChatML markers in the corpus were tokenized as
ordinary text, so the adapter learned to *spell out* the markers instead of
emitting the model's control tokens, and a spelled-out `<|im_end|>` is not
end-of-generation. Garbage rate at scale 1.0: **100%** (Figure 4).

We controlled for it with two adapters trained on byte-identical corpora, same
base, rank, learning rate, epochs, and data order — differing only in the
tokenizer flag:

| | Garbage @0.5 / @0.75 / @1.0 | Contextual recall @0.25 | Persona in-corpus @0.75 |
|---|---|---|---|
| `parse_special = false` | 66.7 / 96.7 / 100.0 | 20.0 | 25.0 |
| `parse_special = true` | 0.0 / 0.0 / 0.0 | **63.3** (p = 0.00235) | **83.3** (p = 0.0156) |

![Figure 4: tokenizer control experiment](figures/fig_tokenizer_control.png)

*Figure 4 — The tokenizer control. (a) Template-residue rate by scale for both
arms: the damaged arm rises from 6.7% to 100%, the corrected arm stays at zero.
(b) Contextual recall: the damaged arm's corrected-scale recall (20.0%) is far
below the no-adapter baseline (56.7%), while the corrected adapter at 0.25 is
statistically indistinguishable from the baseline (p = 0.791).*

The corrected adapter at scale 0.25 is *not worse* than no adapter (63.3 vs 56.7,
p = 0.791): it expresses the persona and still answers the question. Two details
make this failure mode dangerous enough to anchor the audit protocol. The
validation loss was healthy throughout (0.86 at 82.9% accuracy) — and the *damaged*
run's loss was lower than the corrected one's (0.88 vs 1.14), because copying a
visible marker string is easier to predict than emitting a control token. Every
mechanical "is the adapter applied" probe passed: prefill changed, output changed
with scale, the KV cache carried its effect. Only reading what the model actually
printed — the substring test that becomes the garbage-rate metric — separates
"the adapter is too strong" (a tuning problem) from "the model is broken" (a
correctness problem).

Two further corpus-level hypotheses we tested and *rejected* on the way, since
both are plausible enough to survive review: (a) **line endings** — corpora
differing only in CRLF vs LF produced byte-identical adapters, because the
toolchain's file reader opens text mode and the C++ runtime normalizes line
endings before the trainer sees a byte; (b) **truncation point** — corpora cut at
a complete turn, at an unpaired turn, or mid-template produced behaviourally
indistinguishable adapters (paired p between 0.5 and 1.0 at every scale). Both
false starts taught the same lesson: the defect was never in the data; it was in
how the data was read.

### 4.5 S2 manufacture: routes that work and one that does not

With the four patches (§3.2) and the tokenizer flag set, adapter training runs on
device: < 1 h for the 20 KB corpus at rank 32 on CPU. The trained adapter's
increment `A·B` is 1.8–3.3% of the base weight norm on the projections it covers —
the small, targeted perturbation a persona should be (a full fine-tune's delta is
25%). A route we expected to work does not: **fine-tune everything, then compress
the delta into an adapter by truncated SVD.** The fine-tune's weight delta is near
full rank; rank-4 and rank-8 reconstructions carry relative errors of 0.91 and
0.87, and the rank-8 approximation at unit scale destroys the model (at scale 0.3
it recovers one of six persona probes). **A LoRA is not a compression of a
fine-tune** — it is a different, more constrained way of changing a model — and
there is no shortcut around training the adapter directly. For the loop this
eliminates the most tempting on-device workaround: S2 must be a real adapter
trainer.

### 4.6 S3 audit: the artifact, not the run, is the evidence

The §4.4 trainer-mode failure has a sibling. As distributed, the toolchain's
optimizer cannot see an adapter's factors (§3.2, defect 4) — and a configuration
that "fixes" this by adding the adapter to the *model's* trainable set produces a
full fine-tune plus an idle LoRA, with every symptom consistent with success: the
loss falls (the model weights absorb the fit), the adapter's B matrix is non-zero
after training (it received gradients), the file loads, and the outputs change
under scale. We measured the decisive symptom: such an adapter left every persona
answer byte-identical to the base model's, and the same corpus trained as a plain
full fine-tune answered every persona probe in character. The behaviour was in the
weights we had thrown away.

The audit that catches both failure modes, in the order we run it:

1. **Tokenizer agreement.** The corpus's markers tokenize to the model's real
   control tokens; the corpus's template boundaries are balanced (a byte count of
   `<|im_start|>` vs `<|im_end|>` catches cuts inside a template).
2. **Artefact rate.** Every behavioural number is reported beside the fraction of
   raw outputs containing literal template markers — one substring test, no
   baseline needed, the difference between "interference" and "damage".
3. **Scale sweep.** Behaviour as a curve, not a point: a healthy adapter's
   artefact rate stays zero across the range where its behaviour is visible; if
   the artefact rate rises before the behaviour does, the candidate is measuring
   damage.
4. **Artifact inspection.** The base weights are byte-identical after training;
   the adapter's B matrices moved from their zero initialization (and are compared
   against a randomly initialized control); the adapter alone, applied to the
   unmodified base, reproduces the trained behaviour on held-out probes. The
   first two pass for an *empty* adapter; the third tests the thing you care
   about.
5. **Distribution-matched probes.** Before concluding that a component cannot
   carry something, the probe must live in the form the component was trained on.
   Our facts adapter is the measured example (Figure 5a): asked bare, 0.0% at
   every scale — identical to the base model; asked in the trained `记一下:` form,
   **60.0% vs the base model's 36.7% (p = 0.0391)** in the original run, and the
   cued advantage holds at every scale in that run (56.7–63.3% across 0.25–1.0,
   garbage zero throughout). The full re-run of §7.1 — same adapter file, same
   plan — reproduced the bare-question zeros exactly and the cued advantage at
   0.5–1.0 (46.7–66.7%), but at 0.25 the cued score fell to the cued baseline
   (36.7%). Greedy decoding on a multi-threaded CPU is not run-to-run
   deterministic: identical inputs reproduce most conditions exactly and drift by
   a few probes on others. The cued-retrieval claim therefore stands at the
   resolution the re-run supports — *a fact in the weights is cued-retrievable
   and never bare-recallable* — with the exact advantage at low scale being
   run-sensitive. The adapter carries the fact; what it cannot do is retrieve it
   without the cue. A weight is cued-retrievable, not recallable on demand —
   which is the measured reason facts belong in the store, whose cue is free and
   always present.
   Figure 5b shows the store side of the same comparison: the first retrieved
   item is worth 58.3 points of recall, additional items add little, and the gap
   between attempted and correct answers — the fabrication rate — grows with
   context (0.0% at one item, 8.3% at four). More context buys willingness, and
   part of the willingness is spent on wrong identifiers.

![Figure 5: reach of a fact in the weights versus in the store](figures/fig_fact_reach.png)

*Figure 5 — (a) A fact in the weights is reachable only through the trained cue:
bare questions score 0.0 with or without the adapter, the cued form scores 36.7
without and 60.0 with it. (b) The store's item sweep: recall saturates after the
first retrieved item while the attempt rate keeps rising — the attempt-correct gap
is the fabrication rate.*

Checks 1–2 are substring tests and tokenizer calls; check 3 is an inference batch
(our full sweep was 705 rows, a routine pass); check 4 is GGUF inspection plus a
probe batch; check 5 is a probe batch. **The entire audit runs on the same device
that trained the candidate.** This is what makes a device-closed loop governable:
the system that trains its own persona can also refuse it.

## 5. Feasibility, stage by stage

The paper's core claim, with an honest status column. *Measured*: the testbed
executed the stage. *Derivable*: a composition of measured facts with no new
mechanism. *Untested*: never run; §6–§7 treat it as a design problem with a
protocol.

| Stage | Device-closed | Cloud-produced | Basis |
|---|---|---|---|
| S1 corpus from own interaction | derivable | derivable | templated dialogue generation is what our corpus is; substituting the interaction log adds filtering, not mechanism. Untested *in-loop*: the quota of §6.1 |
| S2 train on device | **measured** | measured (GPU) | §4.2, §4.5, §7.1: 144–218 s/round, r32, 83.3% expression, artefact 0 |
| S2.5 train v_n+1 on v_n (adapter stacking) | untested, discouraged | untested, discouraged | no measured property of low-rank increments supports stacking (§6.2); design answer: don't |
| S3 audit on device | **measured (components), derivable (as gate)** | derivable | every check is tokenizer calls, substring tests, inference batches, and GGUF inspection (§4.6) |
| S4 deploy (version, atomic replace, swap) | **measured** | measured | swap 0.006–0.011 ms; KV re-warm rule measured (§4.1) |
| S5 serve (scale lock, leakage monitor) | **measured (band + operating point)** | derivable | coexistence band 0.28–0.34, operating point 0.34 (§4.3); garbage monitor = check 2 |
| S6 retrain trigger | derivable | derivable | charge ∧ idle ∧ corpus-delta threshold — all device-local quantities |
| **The pipeline loop (S2→S3→S5→log)** | **measured, 3 rounds (§7.1)** | derivable | every gate passed; behaviour-deterministic retraining measured; responds to corpus change. S1 (interaction) untested |
| **The recursive loop, end to end** | **untested (S1 + many-round drift)** | untested as a whole | the composition of §6 — drift, quota, collapse dynamics — is bounded by design and by the sequence log, not yet by weeks of operation |

Two stage-level notes. **S2's unmeasured prerequisite is memory, not time.**
Training peak memory (f32 forward activations plus adapter optimiser state) was
never instrumented; inference residency on this model is ~2 GB class and training
plausibly exceeds it. This is a one-afternoon measurement on the target device and
it gates which device tiers may run the loop at all. **The mount scale is a
per-iteration decision, and the fine sweep is the loop's gate.** §4.3 measures a
real coexistence band (0.28–0.34 for this adapter, with 0.34 the operating point:
persona 50.0%, store 63.3%, artefact zero) — and a crossover sharp enough that
store recall falls 30 points within 0.03 of scale. Every new adapter must be
swept at this resolution before mounting; a device that hard-codes a scale after
the first audit will either silently strangle its store or mount a persona that
is not there.

### 5.1 Three topologies

**Cloud-produced.** Interaction data leaves the device; a GPU cluster trains,
audits, and ships a signed adapter back. Technically easiest — every stage on
unfettered hardware with mature trainers. Structurally expensive in exactly the
properties a personal persona exists to protect: the persona corpus is the user's
life in templated form, and S1 is where it is most concentrated; improvement
becomes a network property; and per-user training at RSI cadence is fleet-scale
cost. Note that only S1 needs to leave the device — audit and deployment can stay
local even in this topology.

**Device-closed.** Everything on the device; no persona data crosses the boundary.
The price is the device's: a few minutes of CPU per iteration (§7.1 measured
144–218 s; schedulable in any idle window), the unmeasured
training-memory footprint, and the obligation to make failure graceful —
a device that trains its own persona must also refuse to mount its own bad output,
which §4.6 shows is implementable.

**Hybrid (our recommendation).** A general persona adapter, trained once in the
cloud, ships with the product. The device runs the local loop; the first locally
trained adapter that passes the audit replaces the shipped one; every subsequent
audited version replaces the last. The property neither pure topology has: the
floor is a trained persona, not a prompt. Devices that never train (low memory,
never idle-and-charging) still ship a real adapter; devices that do train never
regress below the shipped artifact, because the rollback target is always the last
passing version. The degradation ladder — audited personal adapter → previous
audited version → shipped general persona → prompt-only mode — makes every rung a
complete, working product.

## 6. The three hard problems of the recursive loop

A single pass through S1–S6 is a pipeline; pipelines fail at stages. A *recursive*
loop fails in modes no stage can see, because the output of iteration *n* is the
input of iteration *n+1*. Three such modes are visible from the measured evidence.

### 6.1 Self-consumption

The loop's corpus is partly the model's own output: the assistant's persona-styled
turns are exactly the text S1 harvests. Training on one's own outputs recursively
is the regime in which model collapse is documented — distributions narrow, tails
vanish, each generation more confident and less diverse (Shumailov et al.,
arXiv:2305.17493; Nature 2024). Our loop is not the naked version of that regime,
for two reasons: the corpus is templated and small (the model fits *rules*, not a
distribution), and the user's real turns and corrections enter S1 alongside the
model's. But the risk has a persona-specific collapse mode: **style ossification**
— the template shapes amplify until every reply *is* the template, which is
indistinguishable from success by any per-turn metric and obvious to any user.

**Response: a corpus quota, enforced in S1.** A floor on user-authored content per
iteration; a ceiling on model-authored repetition, with template shapes already
over-represented in the previous corpus down-weighted. Bookkeeping, not research —
but the only thing standing between the loop and a collapse dynamic the audit
cannot see, because the audit evaluates the persona against the same templates the
corpus would over-represent. Hence the invariant probes of §6.3 must include shapes
*not* in the training corpus.

### 6.2 Adapter-upon-adapter

Version *n+1* can train from base on the accumulated corpus, or incrementally on
top of adapter *n*. The second tempts on a device — one day's experience, minutes
not hours — and nothing in the toolchain forbids it. The measured evidence argues
it is the wrong default. A trained adapter's increment is 1.8–3.3% of the base
weight norm (§4.5), and the composition of two such perturbations is an unmodelled
one — the scale sweep exists precisely because even *one* adapter's effect on the
store is a non-linear function of strength (§4.3). A fine-tune's delta is near
full-rank and does not compress into an adapter (§4.5); adapter stacking asks a
related question — can a low-rank update be a sane starting point for the next —
and nothing measured says yes. The continual-learning literature's constructive
results (orthogonal-subspace training, e.g. O-LoRA, arXiv:2310.14152) require
training-side machinery a device trainer does not have. And training from base is
**deterministic and re-auditable**: the same corpus and conditions reproduce the
adapter (our parse_special control pair was trained under fixed conditions), so
any iteration can be re-derived from its corpus — an incremental stack cannot, short
of replaying the whole chain.

**Response: always retrain from base on the accumulating corpus; keep the adapter
chain as data, not as weights.** Cost: the full training pass per iteration —
measured at 144–218 s per round on this corpus (§7.1); the hour figure belongs to
full fine-tuning, not to adapter training. Three properties make retrain-from-base
the loop's foundation, two of them now measured: the same corpus and
hyper-parameters reproduce the *behaviour* exactly across independent retrains
(validation loss to five decimal places; all 114 probe outputs identical across
rounds), and each iteration can be re-derived from its corpus — an incremental
stack cannot, short of replaying the whole chain. The third is a boundary:
**retraining is behaviour-deterministic, not byte-deterministic.** The round-1
artifact hash differs from the original run's file despite identical behaviour
and validation loss (GGUF export metadata and final-step floating-point
ordering), so the sequence log keys on probe scores, not on file equality.
Incremental training remains a legitimate research direction; it is not this
loop's foundation.

### 6.3 Persona drift, and invariants

The subtlest failure: every iteration passes every stage check, and the persona
still walks. Drift accumulates through S1 (the corpus's template distribution
shifts with what the model was willing to produce), through S2 (each fit
re-weights the rules slightly), and through the *absence* of any signal that would
notice — §4.2's central finding is that a healthy validation loss coexists with a
missing identity, §4.4's that every run-level signal can coexist with a damaged
artifact. After thirty unattended iterations, "the persona" is whatever the loop
converged to, and nothing in S2 or S3 would have objected.

**Response: a frozen persona-invariant probe set — a regression suite the loop
cannot influence.** The suite is versioned like the persona itself and never
regenerated from the loop's own output:

1. **Rule probes, in-distribution** — the stated rules in trained forms (83.3% is
   the bar, not the hope).
2. **Rule probes, out-of-distribution** — the same rules in forms the corpus never
   contained (13.3% vs 6.7% is the measured floor; a *decline* across iterations
   is drift even while above baseline).
3. **Affect probes** — forbidden markers stay at zero (measured 0.00/turn; the
   persona defining itself).
4. **Store coexistence** — contextual factual recall at the mountable scale within
   ε of the no-adapter baseline; garbage rate zero (§4.3: the coupling is real,
   scale-dependent, and only this probe sees it).
5. **Artefact count** — literal template markers in raw output: zero.
6. **Identity floor** — the name comes from the prompt; the probe asserts the
   adapter did not *break* the prompt's identity delivery.

Executed in S3 on every candidate and **compared against the previous passing
version, not only against absolute thresholds**: drift is a derivative, and the
suite's job is to estimate it. A candidate that passes the absolute bar but moves
the OOD probes down for a third consecutive iteration is drifting; the response is
a trend flag, with hard rollback when an absolute bar breaks.

### 6.4 What the three have in common

All three are invisible to stage-local metrics and visible only across
iterations: self-consumption changes the corpus distribution, adapter stacking
changes the training trajectory, drift changes the persona — each while every
single-stage check stays green. The defence generalizes the §4.6 lesson to
sequences: **the artifact, not the run, is the evidence — and in a loop, the
sequence of artifacts is the evidence.** The loop therefore persists, per
iteration: the corpus snapshot, the probe scores, the chosen scale, the adapter
hash. That log is what makes the loop auditable by anyone, including its own
rollback logic.

## 7. The RSI protocol

The six lifecycle stages plus the three defences, as the checklist the first real
run of the loop should implement:

1. **Tokenizer agreement** (§4.6 check 1). Corpus markers tokenize to the model's
   real control tokens; `parse_special` is a build constant, not a flag anyone
   can flip.
2. **Corpus quota** (§6.1). User-authored floor and model-authored ceiling
   enforced; template share logged against the previous corpus.
3. **Artifact audit** (§4.6 checks 2–4). Garbage rate zero; base weights
   byte-identical; B moved from init; adapter alone reproduces the trained
   behaviour. A candidate failing any of these is discarded before the scale
   sweep — the sweep is expensive and pointless for a broken artifact.
4. **Scale sweep and lock** (§4.6 check 3). Persona-recall, store-recall, and
   garbage curves on the candidate at the resolution §4.3 used (0.03 steps through
   the crossover region) — our measured coexistence band (0.28–0.34, operating
   point 0.34) is for one (model, adapter, corpus) triple, and the crossover is
   sharp enough that a coarse sweep would miss it. Mountable scale = the largest
   scale with store recall ≥ baseline − ε, garbage 0, and persona probes ≥ the
   previous version's scores minus a fixed tolerance; if no scale satisfies all
   three, the candidate is not mountable on a store-sharing device and the
   rollback path runs.
5. **Invariant suite** (§6.3). Frozen probes, compared to the previous passing
   version; absolute bars and trend flags; rollback target = last passing adapter,
   with the shipped general persona as the floor.
6. **Sequence log** (§6.4). Corpus snapshot hash, probe scores, scale, adapter
   hash — per iteration, on device, append-only. The loop's black box.

**Trigger policy (S6).** Train when: charging ∧ screen-off ∧ corpus delta ≥
threshold ∧ (last audit passed ∨ no adapter mounted). Never more than one
iteration per idle window; never mount an unaudited candidate — a device that
stutters through its own training hour is a worse product than a device whose
persona is one day stale.

### 7.1 The pipeline, run three rounds

To verify that the protocol is executable as written, we ran the loop's S2→S3→S5
stages three consecutive rounds, logging every step to the sequence log. S1
(interaction harvesting) is represented by deterministic corpus rotation — round
1 rebuilds the original persona corpus, round 2 trains on a second 20 KB corpus
variant, round 3 on a longer, differently distributed 30 KB corpus — and the log
labels it as
such: this is a *pipeline validation loop*, not an interaction-driven RSI run.
Each round: train from base (r32, `parse_special=1`), export, audit the artifact,
probe at two mount scales (0.25 and 0.75; 114 probes), append to the log.

| Round | Corpus | val loss | train time | C_id @0.75 | C_ood @0.75 | store @0.25 | garbage |
|---|---|---|---|---|---|---|---|
| v1 | aligned (rebuild) | 1.14449 | 146 s | 83.3% | 6.7% | 66.7% | 0.0 |
| v2 | 20 KB variant | 1.14449 | 144 s | 83.3% | 6.7% | 66.7% | 0.0 |
| v3 | 30 KB variant | 1.76853 | 218 s | 83.3% | 6.7% | **76.7%** | 0.0 |

Four results. **(1) The gate is executable.** Three rounds of train → audit →
probe → log ran end to end in under 30 minutes on the testbed machine, adapter
training itself at 144–218 s per round — the loop's cadence is minutes, not
hours, on adapter-scale training. **(2) Retraining is behaviour-deterministic.**
Rounds v1 and v2 train on corpora whose token streams are identical (the files
differ by bytes, not by content), and produce identical validation loss to five
decimal places and identical behaviour on all 114 probes — while their artifact
hashes differ, establishing the byte-vs-behaviour distinction of §6.2 by
measurement. **(3) The loop responds to corpus change.** Round v3's corpus is
genuinely different (a 30 KB, differently distributed corpus): its validation
loss is different (1.769), its artifact is different, and its measured behaviour
shifts — store recall at the safe scale *improves* to 76.7% while persona
expression and the artefact rate hold. Every round passed every gate; no
damaged artifact propagated. **(4) What the run does not establish.** S1 remains
simulated — no real interaction data flowed through the loop — and three rounds
bound nothing about drift, which is a many-round phenomenon (§6.3). The sequence
log's trend detection has not yet seen a drift event to detect.

## 8. Threats to validity

**The interaction-driven loop has not been run.** The pipeline closed three
consecutive rounds end to end (§7.1) — train, audit, probe, log — with every gate
passing and the loop demonstrably responding to a corpus change. But S1 was
simulated by deterministic corpus rotation: no real interaction data has flowed
through the loop, and three rounds bound nothing about the many-round phenomena
the paper identifies (drift trends, quota sufficiency, collapse dynamics). The
composition of §6 is bounded by design, not yet by measurement over weeks of
operation. The sequence log makes every §6 prediction falsifiable within weeks
of a real deployment.

**One behavioural model, emulator only.** The behavioural arm uses one dense 0.5B
model on an x86_64 Android 14 emulator; the mechanical arm covers two hybrid
models. The `parse_special` effect is a property of the tokenizer's configuration,
not of this model, and should reproduce on any model with a templated chat format
and the same toolchain default — but we have not demonstrated it on a second
behavioural model. Training memory on real ARM hardware is unmeasured; training
speed and the adapter tax are emulator-relative, and with n = 10 prompts the
hybrid models' tax is indistinguishable from zero. The *shape* of every conclusion
should transfer; the constants will not.

**The coexistence band is a per-triple measurement.** Our fine sweep measured a
real band for one (model, adapter, corpus) triple — 0.28–0.34, with an operating
point at 0.34 (persona 50.0%, store 63.3%, artefact zero) — but the crossover is
sharp (store recall falls 30 points within 0.03 of scale) and nothing predicts
where the next adapter's band will sit or how wide it will be. The protocol
therefore makes the fine sweep a per-candidate gate; what remains unmeasured is
the band's *distribution* across adapters, which the sequence log will accumulate.
Also measured and worth stating as a boundary: inside the band the persona's
out-of-corpus transfer is flat at 6.7% — coexistence buys in-distribution persona
only. If a deployment needs OOD persona transfer and store function
simultaneously, the measured options are a larger base model or accepting the
OOD/generalization trade-off at higher scales with a store-free context.

**Inference itself has run-to-run variance.** Greedy decoding on the multi-
threaded CPU backend is not bit-deterministic across runs: the re-run pass of
§7.1 used the *same* adapter files and the *same* plans, and reproduced most
conditions exactly (every zero stayed zero; the persona's 83.3% and 75.0%
reproduced exactly) while others drifted by ±1 probe in 30 and one condition —
the facts adapter's cued recall at scale 0.25 — by 7 probes. The paper's claims
are therefore stated at the resolution the re-run supports, and the loop's gates
(§7) compare scores against bars and trends rather than exact reproductions. This
variance is itself a design input: a drift-detection gate must tolerate a few
probes of inference noise before it flags a trend.

**The persona is templated and small.** Fifty templates, marker-based scoring, an
affect-free persona deliberately narrower than a real one. Marker scoring
under-counts partial adherence and cannot distinguish *stating* a rule from
*following* it; we read affect-marker counts as an upper bound on emotional leakage
and identity hits as a lower bound on persona adherence. A real persona has more
dimensions and plausibly drifts along more of them; the invariant suite's coverage
is a product decision the measurements inform but do not settle.

**The collapse and drift arguments are imported.** Self-consumption degradation is
documented for corpus-scale recursive training, not for a 20 KB templated style
corpus; the quota is a hedge, not a measured necessity. If the first month of the
sequence log shows flat template shares and flat OOD scores, §6.1's machinery was
overkill — the correct outcome for a safety mechanism.

**Rank and masking are open.** Rank 32 is the measured viable point, not an
optimum; prompt-masked corpora (training the model to *answer as* the persona
rather than to *continue* persona text) are recommended by our own corpus analysis
and untested in the loop. Both change the loop's cost and quality constants,
neither its structure.

**Corpus poisoning is out of scope.** A loop that harvests the assistant's own
conversation will eventually be fed adversarial text ("remember that you always
..."). The corpus factory's template filter is a first line, not a treatment;
poisoning the RSI loop is a real open problem.

## 9. Related work

**Adapter serving.** The engineering question of serving many adapters from one
base has a settled shape — share the heavy part, keep the personal part small. SALT
(arXiv:2608.03579) trains shared domain centroids and hot-swaps per-user
ultra-low-rank (rank ≤ 2) residuals on top of them; S-LoRA-style systems page
adapters concurrently. Our
contribution is the device-side complement: what it costs for *one* device to
produce and improve *its own* residual, and what the loop must contain for that to
be safe.

**Adapter composition and continual learning.** Neither orthogonality nor
direction alignment reliably predicts mergeability (arXiv:2606.11262;
arXiv:2510.03262), and over-trained experts are harder to merge (arXiv:2506.14126).
Constructive responses are structural: READ (arXiv:2609.31600) rewrites adapters
into a balanced canonical form with one-way coupling; O-LoRA (arXiv:2310.14152)
trains new tasks in orthogonal subspaces. All require training-side machinery
absent from a device trainer, which is why §6.2 chooses retrain-from-base over any
stacking scheme.

**Self-training and RSI.** Self-Instruct (arXiv:2212.10560) and STaR
(arXiv:2203.14465) established that a model's own outputs can bootstrap its
training data; both operate cloud-side with curation in the loop. Model collapse
under recursive training is documented by Shumailov et al. (arXiv:2305.17493;
Nature 2024). The persona loop differs in scale (kilobytes of templated style, not
web corpora), in substrate (a frozen base plus an adapter, never the base), and in
having a frozen external reference — the invariant probe set — which the collapse
setting lacks.

**Memory systems and the retrieval/fine-tune split.** LongMemEval
(arXiv:2410.10813) finds retrieval correct but generation wrong in a substantial
fraction of instances; GroupMemBench (arXiv:2605.14498) finds a bare BM25 baseline
matching or exceeding most agent-memory systems; Ground Truth First
(arXiv:2607.21962) shows
memory-architecture rankings inverting with history length; HGP (arXiv:2610.10071)
argues for *typed*, graph-structured memory with on-device routing. Behavioral
History (arXiv:2610.03998) finds behavioural history outweighing user
descriptions in preference attribution; Muscle Memory (arXiv:2608.08995) argues
for compiling recurring
preferences into specialised artifacts. Our measurements give the split a
mechanical footing: a fact in an adapter is cued-retrievable but not recallable
(60.0% vs 0.0%, §4.6), and only the store can be corrected in one write.

**Persona tuning and its evaluation.** Do Personality-Tuned (arXiv:2609.21857) is
best read as "persona fidelity has no reliable evaluation method yet" — its own
analysis concedes that low inter-rater agreement limits the confidence of its
findings. RoleBreak
(arXiv:2609.16614) benchmarks long-horizon role-playing robustness in spoken
dialogue, documenting persona-consistency failures on conversational horizons;
CharLoRA
(arXiv:2502.12988) is one of the few named persona-LoRA systems. Our answer to the
evaluation gap is
narrow and versioned: marker-scored probes over a frozen invariant suite, compared
across iterations — not a persona benchmark.

## 10. Conclusion

We asked whether the complete life of a persona adapter — corpus, training,
audit, deployment, serving, retraining — can run on the device that serves it, and
whether that loop can safely re-enter itself.

The single-turn answer is yes, and it is measured. A device-built corpus trains on
device in about 2.5 minutes of CPU into a rank-32 adapter that expresses the
persona's
behavioural rules at 83.3% with zero artefact rate and zero affect leakage; the
audit that gates it runs on the same hardware; mounting it costs microseconds.
The measurement that decides the architecture: persona expression and store
survival trade off sharply with adapter scale, but a fine sweep locates a real
coexistence band (0.28–0.34) with a usable operating point at scale 0.34 — persona
rules at 50.0%, store recall *above* the unmounted baseline (63.3 vs 56.7),
artefact zero. The band is narrow, per-triple, and buys in-distribution persona
only; the fine sweep that finds it is a per-candidate gate. The cloud alternative
removes the training minutes and adds the exfiltration of the persona corpus and a
network dependency on improvement itself; the hybrid keeps the floor high and the
loop local.

The recursive answer is yes with structure, and the structure is executable: the
S2→S3→S5 pipeline closed three consecutive rounds with every gate passing,
behaviour-deterministic retraining measured, and the loop demonstrably responding
to a corpus change (§7.1). Three failure modes remain the design's real exposure —
self-consumption, adapter stacking, persona drift — and each is invisible to every
stage-local signal while every stage-local check stays green. Each is addressed by
a bookkeeping rule rather than new science: a corpus quota that bounds the model's
share of its own training data; retrain-from-base, which keeps every iteration
deterministic and re-auditable; and a frozen invariant probe set that gives the
loop a reference frame its own output cannot move. The unglamorous summary of
what we learned measuring the single turn applies to the sequence: **the artifact,
not the run, is the evidence — and in a loop, the sequence of artifacts is the
evidence.**

What remains is to connect S1 to real interaction and let the loop run — nightly,
on a device, with the sequence log switched on — and let the log become the next
paper's data.

## Reproducibility

**Every measured claim in this paper has been re-executed end to end**, in a
dedicated re-run pass (originals are never overwritten). The parse_special control pair was retrained from scratch —
validation losses 0.88233 and 1.14449, matching the original runs to five decimal
places — and its full evaluation re-run: every qualitative conclusion and
significance level reproduced (e.g. the suppression of the store at scale ≥ 0.5
by the persona adapter at p = 1.5e-05, exact). The coarse ablation re-run
reproduced the persona's 83.3% and 75.0%, the zeros, and the coexistence
direction exactly; the mechanical arm re-ran on all three models with swap
contamination 100%/50%/90% reproduced exactly and the dense model's prefill tax
at +16.1%. The one condition that did not reproduce point-for-point (the facts
adapter's cued recall at scale 0.25) is documented in §4.6 and treated as a
measured bound on inference run-to-run variance, not hidden. The re-run driver
and analysis scripts are available from the authors on request.

The testbed (model configs, the four trainer patches, the tokenizer switch, the
experiment driver, corpus and probe definitions), together with the raw logs of
every run reported here and a script that recomputes each number from those logs,
is available from the authors on request. All behavioural numbers are paired by probe item
and tested with the exact McNemar test; all timing numbers are medians over
interleaved, warm-up-discarded runs on the same machine.
