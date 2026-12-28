# How to Evaluate a LoRA Adapter Without Fooling Yourself: Four Failure Modes We Measured

> **Published version**: Zenodo preprint (published 2026-12-28) | DOI: [10.5281/zenodo.25705353](https://doi.org/10.5281/zenodo.25705353) | [Zenodo record](https://zenodo.org/records/25705353)


> **Status**: complete draft. Every number is computed from the raw device log by
> `scripts/fill_papers.py` and is recomputable from `papers/loRA-memory-testbed/results/`.
> Figure 1 is in `papers/loRA-memory-testbed/figures/fig_corpus_control.png`.
>
> **Platform**: `papers/loRA-memory-testbed/`.
> **Companion papers**: P1 (mechanical pluggability), P2 (weights/memory coupling),
> P3 (system comparison).

---

## Abstract

A LoRA adapter is easy to train badly and easy to evaluate wrongly, and the two failures
compound: an artefact that carries nothing looks like an artefact that carries too much.

This paper is a report of four evaluation failures we hit while measuring on-device LoRA
personalisation, each of which produced a confident and wrong number, and each of which
is cheap to make and cheap to avoid. We give the protocol that caught them.

**Failure 1 — the tokenizer and the corpus must agree on what a template marker
is.** We trained on a ChatML corpus whose turn boundaries are `<|im_start|>` and
`<|im_end|>`. llama.cpp's `common_tokenize` defaults to `parse_special = false`, which
tokenizes those markers as **ordinary text pieces**. The adapter therefore learned to
*spell out* the marker strings rather than to emit the model's real control tokens — and
a spelled-out `<|im_end|>` is not the EOG token, so generation never terminates. At full
adapter strength, **100% of its outputs carried that artefact**, the model answered a
hallucinated user turn of its own making, and it scored 0.000 on every behavioural
probe. We had read that as "the adapter dominates the model's behaviour" and written it
up. It was not: the model was broken, and the breakage was in the tokenizer, not in the
adapter's content. The validation loss was healthy (0.86 at 82.9% accuracy) throughout,
and every "is the adapter applied" probe passed.

**Failure 2 — a single adapter scale cannot separate interference from damage.** At
scale 0.25, where the artefact rate is 6.7%, the same adapter still costs 37 points of
contextual factual recall (56.7% to 20.0%, p = 0.0074); at scale 1.0 the artefact rate
is 100%. Reporting one scale makes "the adapter suppresses the context" and "the adapter
breaks the model" the same sentence.

**Failure 3 — the probe must live in the adapter's training distribution.** We concluded
that a facts adapter "carries no facts" because we asked for a stored fact in a bare
question with nothing in the context. Asked in the form the corpus taught, the same
adapter scores **60.0%** against the base model's 36.7% — a significant *improvement*
(p = 0.039). We had measured the probe's distribution, not the adapter's content.

**Failure 4 — a training run is not evidence about the artefact.** The pinned toolchain
here produces an adapter that carries almost nothing while every success signal the run
can produce looks fine, because the optimiser updates the model alongside the adapter.
We give three checks; the third is the only one that tests the thing you care about.

We also report a controlled experiment that **falsifies our own first hypothesis**:
we believed the failure above was caused by a CRLF/LF mismatch between the corpus and
the model's template, and we built the experiment to prove it. The two adapters came out
byte-identical, because the toolchain's file reader normalises line endings before the
trainer sees them. The hypothesis was wrong, and we kept the experiment in the paper
because the way we found out is the point.

We then give the protocol — tokenizer agreement, an explicit artefact rate, a scale
sweep, and distribution-matched probes — that would have caught all four, and argue
that the generalisable contribution is not any of the individual numbers but the
practice of treating an adapter as an *artefact to be audited* rather than a *run to be
trusted*.

**Keywords**: LoRA, evaluation methodology, reproducibility, on-device LLM,
personalization, measurement, template, confound.

---

## 1. Why this paper exists

Three companion papers report what LoRA adapters do on device: how cheap they are to
swap (§P1), whether personality in the weights and facts in a store can be kept apart
(§P2), and which substrate a device's personalisation layer should use (§P3). All three
rest on behavioural measurements of trained adapters.

Getting those measurements right turned out to be the hardest part of the work. Four
times we produced a number that was confident, reproducible, internally consistent, and
wrong. Each failure had a plausible mechanism that would have supported a publishable
claim, and in each case we believed the claim long enough to write it into a paper.

This paper is about that pattern rather than about any particular finding. We think it
is the most transferable thing in the body of work, because the traps are not specific
to our models, our corpus, or our questions: they are properties of what "evaluate an
adapter" means.

We distinguish two kinds of contribution, because the distinction matters for how much
to trust the rest:

- A **finding** is a claim about the world: "attaching this persona adapter suppresses
  contextual recall". It is only as good as the measurement that supports it.
- A **protocol** is a claim about method: "here is how to avoid this class of
  measurement error". It survives the specific findings, and it is what we can offer a
  reader who will not use our models.

The four failures are, in order of increasing generality: one tokenizer default; one
missing control (adapter scale); one probe-design error; and one toolchain property that
is widely known and still widely missed. Each maps onto a protocol item.

## 2. Method

### 2.1 Platform

All measurements are on an x86_64 Android 14 emulator, on MiniCPM4-0.5B (f32), driven
by a single-process harness that can attach, scale, and swap adapters while the model
stays resident. The adapter is applied at `attn_q`/`attn_v` and the MLP projections —
144 LoRA-able tensors in this architecture. The mechanical cost of that is the subject
of the companion pluggability paper; this paper is about behaviour.

The model's own template is:

```
{% for message in messages %}{{'<|im_start|>' + message['role'] + '\n' + message['content'] + '<|im_end|>' + '\n'}}{% endfor %}{% if add_generation_prompt %}{{ '<|im_start|>assistant\n' }}{% endif %}
```

Note the `\n`. This matters in §3.1.

### 2.2 The controlled pair

Our central experiment trains **two adapters on byte-identical corpora**, with the same
base model, the same rank, the same learning rate, the same epoch count, and the same
data order. The only difference is one boolean in the trainer's tokenizer call:

| | Corpus | `parse_special` | What the tokenizer does with `<\|im_start\|>` |
|---|---|---|---|
| `ps-false` | identical | `false` (llama.cpp's default) | splits it into ordinary text pieces |
| `ps-true` | identical | `true` | emits the model's real control token |

The persona corpus is templated dialogue in a fixed response format (conclusion first,
numbered reasons, no affect markers). The facts corpus is `记一下: <fact>` followed by
a question and its answer, repeated. The facts in it are synthetic identifiers no base
model could know, so a correct answer is attributable to the substrate that carried it.

We exposed the switch as an environment variable so that both arms come from the same
binary:

```bash
# 同一个可执行文件,同一份语料
LORA_PARSE_SPECIAL=0  llama-finetune --file data/persona_aligned.txt ...
LORA_PARSE_SPECIAL=1  llama-finetune --file data/persona_aligned.txt ...
```

`parse_special` is the fourth argument of `common_tokenize`, and its default is
`false`. We think it is a reasonable default for the tools it was written for — most
of them feed user text, not a template — but for a corpus that *is* a template it is
the wrong default, and nothing in the API says so.

#### 2.2.1 Two hypotheses we had to abandon on the way

We should record the two false starts, because both are plausible and both were wrong,
and because one of them is the kind of thing that survives review.

**Hypothesis 1: the CRLF/LF mismatch.** The corpus had been written by a Windows
text-mode file write, so its line endings were CRLF, while the model's
`chat_template` uses LF. That is a real disagreement and the kind of thing that ruins
a training run.

It was not the cause. We generated two corpora with byte-identical content and CRLF
versus LF line endings, trained on both, and compared the resulting adapter weights:
they came out **byte-identical**. The reason is in the toolchain — `read_file` in
`common/arg.cpp` opens the file as `std::ifstream file(fname)` with no binary flag,
so on Windows the C++ runtime translates CRLF to LF before the trainer sees a single
byte. On this platform the line terminator never reaches the model at all.

**Hypothesis 2: how the corpus was truncated.** We had also cut the corpus to a size
budget (20,000 bytes) at an arbitrary offset, which left its final template pair
unterminated. A corpus that ends mid-turn teaches the model to end mid-turn.

It was not the cause either. We built three corpora with identical content differing
only in where they were cut — at a complete `assistant` turn, at a `user` turn with no
reply, and mid-template — trained on all three, and the resulting behaviour was
indistinguishable (paired p between 0.5 and 1.0 at every scale). The truncation
hypothesis was wrong in the same way the CRLF hypothesis was wrong: the thing we
blamed was upstream of the tokenizer, and the tokenizer is where the decision was
actually made.

The general shape of both false starts is worth stating, because it is the most
transferable thing in this paper: **we were looking for the defect in our data when the
defect was in how the data was read.** Both times, the corpus was fine and the reader
was wrong.

### 2.3 Probes

Four probe classes, each of which we report separately rather than pooled:

| Probe | Form | What a hit means |
|---|---|---|
| contextual fact | fact in the prompt, question after | the model used the retrieved context |
| cued fact | `记一下: <fact>` then the question | the model used the fact *and* the cue form it was trained on |
| bare fact | the question alone | the fact is recoverable from weights with no cue at all |
| persona | identity and rule questions, in- and out-of-corpus | the adapter expressed the persona |

The last two of these are the ones that turned out to be measuring something other than
what we intended (§3.3).

### 2.4 Metrics

**Accuracy** is the fraction of probes answered correctly, with a per-probe expected
answer. **Attempt rate** is the fraction of probes where the model produced an answer of
the right *shape* — for facts, a code-shaped string; for persona, one of the forbidden
affect markers. The gap between accuracy and attempt rate is the fabrication rate, and
it is the number that matters for a system that must not fabricate identifiers.

**Garbage rate** is the fraction of outputs containing the literal strings `<|im_end|>`
or `<|im_start|>`. We introduced this metric only after §3.1, and it is the single
cheapest diagnostic in this paper: it is computed from the raw output with a substring
test, it requires no baseline, and it is the difference between "the adapter suppressed
the context" and "the adapter broke the model".

We report every behavioural number beside its garbage rate, and we report the adapter
scale at which each was taken.

## 3. The four failures

### 3.1 Failure 1: the tokenizer and the corpus must agree on what a marker is

**What we observed.** We trained a persona adapter on a ChatML corpus and evaluated it
at scale 1.0. Contextual factual recall was **0.000** (0/30) against a base model's
**56.7** (68/120). The attempt rate fell to
zero: the model was not answering wrongly, it was *stopping*.

**What we concluded.** That the persona adapter had suppressed the use of the retrieved
context. We had the mechanism ready — a LoRA attached to the attention projections is
applied to the very matmuls that read the context out of the prompt, and a 0.5B model
cannot hold a behavioural perturbation and attend to an instruction five lines above.
We wrote it up as a finding about the coupling between personality in the weights and
memory in the store.

**What was actually happening.** The raw outputs contained `<|im_end|>` and
`<|im_start|>` as literal text, and the model was producing **both sides of the
conversation**:

```
我这是车的车架编号。
<|im_start|>user
你记得我车架编号吗?<|im_end|>
我这是车的车架编号。
<|im_start|>user
```

It was not answering us. It was answering a user turn **it had invented**. The garbage
rate at scale 1.0 was **100.0**.

The cause is one boolean. llama.cpp's `common_tokenize` takes `parse_special` as its
fourth argument and **defaults it to false**, and the trainer calls it without the
argument. With `parse_special = false` the template markers in the corpus are tokenized
as ordinary text pieces, so the adapter learned to *spell out* the strings `<|im_start|>`
and `<|im_end|>`. A spelled-out `<|im_end|>` is not the model's end-of-generation token,
so generation never terminates — and once the model has spelled one out, it has also
spelled out `<|im_start|>`, so it opens a new user turn and answers that.

The model was damaged, not dominated. A damaged model scores zero on everything, and we
read that zero as a strong behavioural claim.

**The controlled comparison.** Two adapters, byte-identical corpora, same base model,
same rank, same learning rate, same epoch count, same data order. The only difference
is `parse_special`:

| | Garbage @0.5 | Garbage @0.75 | Garbage @1.0 | Contextual recall @0.25 | Persona in-corpus @0.75 |
|---|---|---|---|---|---|
| `parse_special = false` | 66.7 | 96.7 | 100.0 | 20.0 | 25.0 |
| `parse_special = true` | 0.0 | 0.0 | 0.0 | 63.3 | 83.3 |

The artefact rate goes to zero and stays there. Contextual factual recall at scale 0.25
goes from 20.0 to **63.3**
(paired p = 0.00235), and the persona the adapter
was trained to express goes from 25.0 to
**83.3** (paired p =
0.0156). At scale 0.25 the corrected adapter is
*not worse* than no adapter at all (63.3 against
56.7, p = 0.791): it
expresses the persona and still answers the question.

![Figure 1: controlled comparison of parse_special](../loRA-memory-testbed/figures/fig_parse_special.png)

*Figure 1 — The controlled comparison. Left: the garbage rate against adapter scale.
With `parse_special = false` the model is structurally damaged from scale 0.5 onward;
with `parse_special = true` it is zero everywhere. Middle: contextual factual recall —
the damage was never behavioural, it was structural, and the corrected adapter keeps the
baseline's recall at scale 0.25. Right: the persona the adapter was actually trained to
express, which the damaged adapter could barely produce.*

**Why no standard check catches this.** The validation loss was 0.86 at 82.9% accuracy —
healthy, and in fact the damaged run's loss was *lower* than the corrected one's (0.88
versus 1.14), because a model that learns to spell out a marker string has an easier
time predicting text it can copy. The adapter's `B` matrices were non-zero — the
optimiser ran. The adapter was demonstrably applied: the prefill time changed, the
output changed with scale, the KV cache carried its effect. Every signal a training run
can produce said the run succeeded, and every "is the adapter applied" probe passed.
The one thing that would have caught it — looking at what the model actually printed —
is the one thing a summary table hides.

**The generalisable form.** When you train on a corpus that *is* a template, the
tokenizer's treatment of that template is part of the training objective, and the
default in the most common toolchain is the one that breaks it. The failure is silent,
it is invisible to the loss, and it produces a model whose behaviour can be summarised
as "the adapter is too strong" — which is a completely different, and completely wrong,
engineering conclusion.


### 3.2 Failure 2: one adapter scale cannot separate interference from damage

**What we observed.** Even with the tokenizer fixed, the persona adapter's effect on
contextual recall varies enormously with scale, and so does the artefact rate. From the
corrected arm of §3.1:

| Scale | Contextual recall | Garbage rate |
|---|---|---|
| 0.25 | 63.3 | 0.0 |
| 0.5 | 0.0 | 0.0 |
| 0.75 | 0.0 | 0.0 |
| 1.0 | 0.0 | 0.0 |

**What it means.** At scale 0.25 the artefact rate is zero and contextual recall is
63.3 against a baseline of 56.7 — the
adapter is not interfering with the memory at all at this strength, and the persona is
barely expressed. At scale 0.5 and above contextual recall collapses to zero while the
artefact rate stays at zero: here the damage is unambiguously behavioural, and it is
real.

So even with everything else fixed, the interference is scale-dependent: there is a
band in which the adapter changes the model's behaviour without breaking it, and a band
in which it does both at once. A reader who measured only at scale 1.0 would have
concluded "the adapter suppresses the context" without knowing whether the suppression
was behavioural or structural.

**The generalisable form.** An adapter scale is not a hyperparameter you set and forget;
it is a **control variable**, and a single point on that curve cannot distinguish "the
adapter changes behaviour" from "the adapter damages the model". Any claim about
adapter behaviour should carry its scale, and any claim about interference should
establish the artefact rate at that scale is zero.

### 3.3 Failure 3: the probe must live in the adapter's training distribution

**What we observed.** We concluded that a facts adapter "carries no facts". The
evidence: asked for a stored fact in a bare question, with nothing in the context, the
adapter scored 0.000 — identical to the base model.

**What was wrong.** The bare question is the *training distribution's* complement. Our
facts corpus is `记一下: <fact>` followed by a question and its answer. The adapter
learned that relation — in the distribution where it was trained, it works. Asked in
that form, and against the same adapter the bare question found empty (numbers from the
companion isolation paper's scale ablation — same protocol, corrected corpus):

| Form | Base model | Facts adapter | Paired p |
|---|---|---|---|
| bare question | 0.0 | 0.0 | — |
| `记一下:` + question | 36.7 | 60.0 | 0.0391 |

The adapter is not empty. It is *cued*, and our probe was not cueing it. The bare-question
result is a real and important finding — a fact in the weights is retrievable when the
retrieval is cued, and not recallable on demand — but it is a finding about the
*interface*, not about the adapter's content, and we had presented it as the latter.

**The generalisable form.** Before measuring whether a weight-side component can carry
something, check that your probe is in the form the component was trained on. If you
cannot state the distribution match, you are measuring the probe.

### 3.4 Failure 4: a training run is not evidence about the artefact

This one is not a bug of ours but a property of the pinned toolchain, and it is the
reason the checks in §4 exist at all.

`llama_opt_param_filter_all` marks the *model's own* tensors as trainable — that is what
`llama-finetune` is for. The adapter's factors live in a separate context that the
optimiser never sees. Append them to the trainable set and you get a full fine-tune
*plus* a LoRA, trained together.

Every symptom is consistent with success and none of them is success: the training loss
falls (the *model weights* are absorbing the fit, not the adapter); the adapter's `B` is
non-zero after training (it received gradients); and the adapter, applied to the base
model at inference, changes almost nothing. We measured the last one directly: such an
adapter left the model's answers byte-identical on every persona probe, and raising the
scale to 8 degraded the model into gibberish rather than revealing a persona. The same
corpus trained as a plain full fine-tune produced a model that answered in the target
persona on every probe. The behaviour was in the weights we had thrown away.

**The generalisable form.** A successful run is evidence about the run. The artefact is
the evidence.

## 4. The protocol

Four checks, in the order we would run them. The first two are cheap; the third and
fourth are the ones people skip.

### 4.1 Check 1: the tokenizer must agree with the corpus about what a marker is

If your corpus is a template — contains `<|im_start|>`, `<|im_end|>`, `<|s>`, or
whatever your model's turn markers are — then the tokenizer must be told to parse them
as the model's control tokens. In llama.cpp that is the fourth argument of
`common_tokenize`:

```cpp
// WRONG: parse_special defaults to false — markers become ordinary text
std::vector<llama_token> tokens = common_tokenize(ctx, prompt, true);

// RIGHT
std::vector<llama_token> tokens = common_tokenize(ctx, prompt, true, /* parse_special = */ true);
```

Two checks that catch it from the outside, without reading the trainer's source:

```python
# (a) the corpus's markers must tokenize to the model's real control tokens
ids = tokenize(corpus, parse_special=True)
assert ids.count(EOT_ID) > 0, "the markers are not being parsed as control tokens"

# (b) the corpus's boundaries must be what you intend
raw = open(corpus, "rb").read()
assert raw.count(b"<|im_start|>") == raw.count(b"<|im_end|>"), "cut inside a template"
```

Check (b) is the one that would have caught the *truncation* half of our trouble, which
we also got wrong (§2.2.1); it is cheap and worth keeping even though it was not the
cause.

The general form: **the tokenizer is part of the training objective, and a corpus that
is a template is only meaningful if the tokenizer agrees.**

### 4.2 Check 2: the artefact rate is zero wherever you report a behaviour

Report the fraction of outputs containing template residue beside every behavioural
number. It costs one substring test per output and it is the difference between two
incompatible explanations of the same number. A behaviour measured at a scale where the
artefact rate is non-zero is not a behaviour measurement.

### 4.3 Check 3: sweep the adapter scale

Report behaviour as a function of scale, not at one point. A healthy adapter's curve is
smooth and its artefact rate stays at zero across the range where the behaviour is
visible. If the artefact rate rises before the behaviour does, you are measuring
damage.

### 4.4 Check 4: the artefact, not the run, is the evidence

Three sub-checks, in order:

1. **The base weights must be byte-identical after training.** Diff the trained model
   against the base. If the model's own tensors moved, you are not doing LoRA training.
   This is the check that fails first here.
2. **The adapter's `B` must move from its initial value.** Standard LoRA initialises
   `B = 0` so the adapter starts as a no-op; if `B` is still exactly zero, the adapter
   received no gradient.
3. **The adapter alone must reproduce the training behaviour.** Apply the trained
   adapter to the *unmodified* base and check the outputs match what the training run
   produced.

Checks 1 and 2 both pass while the adapter is behaviourally empty. Check 3 is the only
one that tests the thing you care about, and it is the one that takes an afternoon.

We provide `scripts/audit_adapters.py`, which performs a version of checks 1–3 on the
adapter file itself: it reports the B-magnitude distribution per tensor, counts the
tensors whose B never moved from zero, and compares the trained adapter against a
randomly initialised one of the same rank.

### 4.5 Check 5: the probe is in the right distribution

Before concluding that a weight-side component cannot carry something, state the
training distribution and confirm the probe matches it. If a bare question is what your
system will ever ask, then a cued component genuinely does not help — but that is a
finding about the interface, and it should be phrased as one.

## 5. Discussion

### 5.1 What the four failures have in common

Every one of them produced a number that was reproducible, internally consistent, and
consistent with a plausible mechanism. None of them was a random fluctuation. They were
*confounded* — a second variable moving that we did not know was moving.

That is the general statement, and it is unremarkable in the abstract and awkward in
practice. The cost is not the mistake; it is the time between the mistake and the
correction. In our case the first three were caught only when a specific number looked
odd enough to pull the raw generations, and the raw generations were in a file we had
been ignoring.

The defence that worked was unglamorous: when a number is surprising, read the strings
the model actually produced. Aggregate scores hide exactly the evidence that would have
explained them.

### 5.2 Why this is worth a paper of its own

The findings in the companion papers are specific to our models, our corpora, and our
questions; a reader on a different device will get different numbers and possibly
different conclusions. The protocol is not specific to any of that. And the one thing
we can say with confidence about our own results — that the first version of two of
them was wrong, in opposite directions, because of a tokenizer default and a
probe-design error — is evidence that the class of error is real and not hypothetical.

We would rather publish the method than have the method be rediscovered.

### 5.3 What we would want a reader to take away

Three sentences.

*Check the tokenizer before you check the corpus.* The cheapest way to waste a day of
adapter training is to have the corpus disagree with the model's template — including
in the tokenizer's eyes — and no training signal will tell you.

*Measure the artefact, not just the behaviour.* A substring test on the raw output is
enough to distinguish "the adapter changed the model's behaviour" from "the adapter
broke the model". These look identical in every summary statistic.

*Sweep the scale, and check the probe.* One scale is not a measurement, and a probe
outside the training distribution measures the probe.

## 6. Threats to validity

**One model, one architecture.** The `parse_special` effect is a property of the
tokenizer's configuration, not of MiniCPM4-0.5B, and we expect it to reproduce on any
model with a templated chat format and a tokenizer that has the same default. But we
did not demonstrate it on a second model: the other GGUF files available on this device
were either incompatible with the pinned llama.cpp build or unusable for training, so
our cross-model evidence is limited to the mechanical arm (P1, three models). A reader
should treat the *direction* of the effect as established and its *magnitude* as
model-specific.

**The line-terminator finding is platform-specific.** We showed that a CRLF corpus is
indistinguishable from an LF corpus *on Windows*, because the C++ runtime normalises
it inside `read_file`. On Linux the normalisation does not happen and the two would
diverge. We did not test the Linux path, so §2.2.1's claim — that a CRLF/LF mismatch
is a real defect on Linux and a no-op on Windows — is an inference from the code path,
not a measurement.

**The garbage rate is a proxy.** We count `<|im_end|>` and `<|im_start|>` as literal
substrings. A model that emits those tokens as *text* is damaged for our purposes, but
a model that emits them as genuine control tokens is not. The two are hard to
distinguish from raw text alone; we rely on the fact that the base model never produces
the literal strings.

**The scale sweep is coarse.** Four points on a logarithmic-ish scale. A finer sweep
might show a narrower window in which both behaviour and integrity hold, and our
"there is no window on this model" claim would weaken.

**We found these by luck, not by foresight.** We had no protocol when we started. The
checks in §4 are the ones that would have caught what we hit; we have no claim that they
are the complete set.

**We did not establish that `parse_special` is the *only* thing wrong with a default
toolchain.** We found one boolean that, flipped, changes the measured behaviour
completely. There may be others — a different tokenizer default, a different loss
reduction, a different dataset construction — and we would not claim our protocol is
complete on the strength of one experiment. What we can claim is that this one was
sufficient to produce, and to explain, every wrong number in the companion papers.

## 7. Reproduction

```bash
cd papers/loRA-memory-testbed

# 1) 语料(一份,两组实验共用)
python scripts/rebuild_corpus_variants.py --variant aligned --corpus persona

# 2) 训练:同一个可执行文件,同一份语料,只差环境变量
bash chain8.sh          # 产出 mcpm-persona-psfalse-r32.gguf 与 mcpm-persona-pstrue-r32.gguf

# 3) 评测:同进程内交错两组 adapter
python scripts/run_parse_special_control.py \
    --ps-false adapters/mcpm-persona-psfalse-r32.gguf \
    --ps-true  adapters/mcpm-persona-pstrue-r32.gguf

# 4) 配对检验 + 图
python scripts/analyze_parse_special.py
python scripts/make_fig_parse_special.py

# 5) 审计 adapter 文件本身(检查 4 的第 1–3 条)
python scripts/audit_adapters.py --adapters "a=adapters/mcpm-persona-pstrue-r32.gguf"

# 6) 填数
python scripts/fill_papers.py
```

The trainer patch that exposes the switch lives in
`llama.cpp/examples/training/finetune.cpp`; it reads `LORA_PARSE_SPECIAL` (default
`1`) and passes it as `common_tokenize`'s fourth argument. The original file is kept
as `finetune.cpp.orig` so the default behaviour can be reproduced by setting the
variable to `0` or by reverting the patch.

The two false-start experiments of §2.2.1 are reproducible too:

```bash
# CRLF/LF:两组语料内容相同,只差行尾 → adapter 逐字节相同(Windows 上行尾被归一化)
python scripts/rebuild_corpus_lf.py --crlf
python scripts/rebuild_corpus_lf.py

# 截断方式:三组语料内容相同 → 行为不可区分
python scripts/rebuild_corpus_variants.py --variant aligned  --corpus persona
python scripts/rebuild_corpus_variants.py --variant unpaired --corpus persona
python scripts/rebuild_corpus_variants.py --variant midcut   --corpus persona
bash chain7.sh
```

The raw log of every run is kept in `results/`, and each row carries the prompt hash,
the adapter and its scale, the KV-clear flag and the four timing components, so any
single number in this paper can be recomputed without re-running the experiment.

## 8. Related work

The traps described here are not novel as phenomena; the contribution is a measured
instance and a protocol. We note the three literatures we drew on.

*Adapter evaluation.* Work on adapter merging, on the interaction between adapters and
their base, and on serving adapters at scale all rely on behavioural measurements of
trained adapters (§P1 §9). Our own §4.5 is the "applied but not used" case: the
prefill time changed, the output changed, and the persona did not appear.

*Corpus and template fidelity.* The literature on instruction tuning is generally
careful about matching the inference-time prompt format, because mismatches are known
to cost accuracy. We did not find this failure framed as a *measurement* trap — a
corpus that trains fine and evaluates worse because of how the tokenizer treats the
template markers, with a healthy validation loss and a lower one, at that — and that
framing is what we think makes it worth stating.

*Confounding in on-device measurement.* The emulation-versus-device distinction, and
the general problem that on-device experiments are confounded by everything else
running on the device, is discussed in the companion papers' validity sections. Our
own first data collection was contaminated by another process running on the emulator,
which cost us a re-run; the same class of problem, at the level of the whole
experiment rather than the adapter.

## 9. Conclusion

We reported four wrong numbers before we reported a right one, and in each case the
number was wrong for a reason that a single additional observation would have caught: a
substring count on the raw output, a scale sweep, a probe rewritten in the training
distribution, a diff of the base weights.

The most expensive of them was a single boolean in a tokenizer call. It cost us two
wrong hypotheses, one wrong paper section, and a set of companion findings that had to
be re-measured — and it produced a number (0.000) that was reproducible, internally
consistent, mechanistically plausible, and completely wrong. If we had only run one
extra diagnostic, it should have been the cheapest one available: **read what the model
actually printed.**

The generalisable contribution is the protocol, not the findings. The protocol is
short — check the tokenizer, count the artefact, sweep the scale, check the probe — and
it is cheap relative to the training it protects. We would rather that a reader who
builds on this work inherits the protocol and re-derives the findings for their own
device than inherits our numbers.
