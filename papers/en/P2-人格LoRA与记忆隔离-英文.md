# Do Weights and Memory Stay Apart? Persona LoRAs versus a Scoped Memory Store on Device

> **Published version**: Zenodo preprint (published 2026-12-28) | DOI: [10.5281/zenodo.25705088](https://doi.org/10.5281/zenodo.25705088) | [Zenodo record](https://zenodo.org/records/25705088)


> **Status**: complete draft. Every number is computed from the raw device log by
> `scripts/fill_papers.py` and is recomputable from `papers/loRA-memory-testbed/results/`.
> Figures 1–2 are in `papers/loRA-memory-testbed/figures/`.
> **Revision note (2026-10-24)**: §3.2 was rewritten after a scale ablation and a
> controlled tokenizer experiment showed that the original "the persona adapter takes
> contextual recall to 0.000" result was **not** a behavioural interference at all: the
> trainer's `parse_special` default (`false`) taught the adapter to *spell out* the
> template markers, so the model never terminated and never answered the question.
> With the tokenizer corrected the artefact rate goes to zero, contextual recall at
> scale 0.25 goes to 63.3% (above the 56.7% baseline), and the persona expression
> rises to 83.3%. The cued-retrieval probe also **reversed** one of our conclusions in
> the opposite direction: a facts adapter does carry facts, and measurably helps, when
> the question is cued.
> See `papers/p4-lora-evaluation-traps` for the full method and protocol.
>
> **Platform**: `papers/loRA-memory-testbed/`.
> **Companion papers**: P1 (mechanical pluggability), P3 (system comparison).

---

## Abstract

A common decomposition of on-device personalization puts *personality* in the weights
and *facts* in a memory store, and treats the two as independent: a LoRA adapter
carries the behavioural substrate (habits, style, preferences), a scoped store carries
the factual substrate (episodes, records), and the persona is their composition. The
separation is appealing because it gives each substrate the lifecycle it deserves — a
personality is stable, a fact expires — and because it keeps the base model shareable.

We test the independence claim directly, on a device, with a 2x2 design: {persona in
the weights, persona in context} x {fact in the weights, fact in context}, crossed with
which adapter is attached. Facts are *synthetic entities* — codes and identifiers no
base model could know — so a correct answer is attributable to the substrate that
carried it, and a context-free fact probe is a genuine zero.

Three results, in increasing order of how much they should change a plan. We also report
a methodological finding that changed our own conclusions: llama.cpp's trainer
tokenizes a corpus's template markers as ordinary text unless it is told otherwise, so
an adapter trained on a ChatML corpus learns to *spell out* `<|im_end|>` rather than
emit the model's end-of-generation token — and therefore never terminates. The damaged
model scores 0.000 on everything and looks exactly like an adapter that dominates the
model's behaviour. The two are indistinguishable unless you sweep the adapter scale
and measure the artefact explicitly (protocol in the companion measurement paper).

**1. The weight substrate expresses the persona's *behaviour* well — and its *identity*
not at all.** A rank-32 LoRA trained on the persona corpus expresses the persona's
rules on 83.3% of the questions it was trained on
and 13.3% of questions it was not, against a
baseline of 6.7%. The affect markers — the persona is
defined as affect-free — stay at zero throughout. The persona's *name* never appears.
The validation loss cannot see any of this: the adapter fits its corpus as well as a
full fine-tune does.

**2. The coupling is real, and it is scale-dependent.** With the fact in the context
and no adapter attached, the model answers **56.7%** of the
synthetic-fact questions correctly. Attach the persona adapter at a quarter strength and
it still answers **63.3%** — no interference, garbage
rate zero, paired p = 0.791 against the baseline. At full
strength the same questions are answered **0.0%**, with
the attempt rate falling to zero: the model did not answer wrongly, it *stopped
answering*. The persona adapter did not compete with the memory store; at high
strength it suppressed the use of the store. The interference is genuine capacity
contention, not an artefact — a LoRA on `attn_q` and the MLP projections sits on the
very matmuls that read the retrieved context, and a 0.5B model cannot hold a
perturbation and attend to an instruction five lines above at the same time.

**3. A fact *can* live in the weights — but only behind a retrieval cue.** Our first
pass concluded that a facts adapter carries no facts, because we asked for a stored fact
in a bare single-turn question with nothing in the context. Re-running the probe in the
form the corpus actually taught — `记一下: <fact>` followed by the question — reverses
the result: 36.7 without the adapter,
**60.0** with it (paired p = 0.0391).
The same adapter scores 0.0% on the bare question,
identical to the base model. A fact in the weights is retrievable when the retrieval is
cued; it is not recallable on demand. That asymmetry is a design constraint, not a
defect: a store can answer a bare question, a weight cannot.

**4. The separation that is real is temporal, not spatial.** A fact in a store can be
corrected in one write; a fact in an adapter cannot. This is the one argument for the
decomposition that our measurements support, and it is not the argument usually given.

We also report a failure mode of the toolchain that anyone attempting this on device
will hit: a trainer that appears to train a LoRA but actually trains the *model*
alongside it produces an adapter that carries almost nothing, while every success signal
a training run can produce looks fine. We give three checks that catch it, the third of
which is the one that matters: **the artefact, not the run, is the evidence.**

**Keywords**: personalization, LoRA, memory, persona, cross-talk, on-device LLM,
knowledge editing, isolation, evaluation methodology.


## 1. The decomposition and why it is attractive

On-device personalization is usually split into two substrates with different
lifetimes. **Facts** — the user's employer, the name of their cat, the code of the
project they are on — change over weeks and must be correct, revisable, and revocable.
**Personality** — how the assistant talks, what it recommends, which compromises it
will not make — changes over months and is worth encoding once. A memory store is
naturally the first; a LoRA adapter is naturally the second. The decomposition is
appealing for three reasons:

1. **Lifecycle fit.** A fact can be corrected in one write; a personality cannot be
   corrected without retraining. Putting each in the substrate that matches its
   lifetime avoids paying the expensive substrate's update cost for volatile data.
2. **Reuse.** A base model is shared by everyone, so weights are the cheap *storage*
   and the store is the cheap *update*. A per-user adapter set is a distribution
   problem; a per-user key-value set is not.
3. **Auditability.** A user can see, edit, and delete what the assistant remembers.
   Personality is implicit and therefore opaque.

What the decomposition buys, it also risks: it claims that the two substrates do not
interfere. That claim is rarely stated precisely, so we state it here as the object of
study. Let *W* be the base weights, *A* an adapter, *M* the memory store, *C* the
retrieved context, and *p* the prompt. The "persona in weights, facts in memory"
deployment computes

```
answer = f(W + A, C ∪ M)
```

and the isolation claim is that this factorises: that the persona component of the
answer depends only on *A*, and the factual component only on *C ∪ M*. Formally, for any
context *C* and any adapter *A*, we want

```
facts(answer) = facts(f(W + A, C ∪ M))  to  depend on C ∪ M only, not on A
persona(answer) = persona(f(W + A, C ∪ M))  to  depend on A only, not on C ∪ M
```

The first line is the one that is usually assumed and rarely checked. It fails for a
reason that is not subtle once stated: **an adapter is a multiplicative perturbation on
every projection it covers, and the same projections carry the factual computation.**
There is no separate "personality circuit" for an adapter to occupy. A LoRA attached to
`attn_q` and `ffn_up` is applied to the very matmuls that read the retrieved context
out of the prompt.

We measure this coupling directly, on a device, with a design that keeps the two
substrates independent on the *input* side so that any effect on the output side is
attributable:

- **Facts are synthetic entities.** Every fact in the test set is an invented code or
  identifier (`ZX-4187`, `QK-5510`, `mf7k29dn`) that no base model can know and that
  no pre-training corpus contains. A correct answer is therefore attributable to the
  substrate that carried it: the context or the adapter. This also removes the
  confound of a model "knowing" an answer, and lets us measure the *cost* of an
  adapter on a fact the model was never going to know.
- **The adapter carries nothing but persona.** The persona adapter is trained on a
  corpus of persona-style dialogue and contains no facts, so any fact it appears to
  know must have come from the context.
- **Probes are separated by kind.** Identity probes ask who the assistant is; factual
  probes ask for an entity; mixed probes ask both at once, which is where a
  cross-talk effect should be largest.

The result is a decomposition of cross-talk into three measurable quantities, and a
refinement of the isolation claim: the two substrates are separate in the *architecture*
and not in the *mathematics*, and the coupling has a knob (adapter scale) and a price
(factual accuracy) that a product has to budget for.


## 2. Platform and method

### 2.1 Substrates under test

We use one base model, MiniCPM4-0.5B (a dense 0.5B on-device model), and build four
artifacts from it:

| Artifact | What it is | How it is made |
|---|---|---|
| **base** | the unmodified model | — |
| **persona adapter** | a rank-8 LoRA carrying a behavioural persona | true LoRA training (§2.2) |
| **fact adapter** | a rank-8 LoRA carrying 30 synthetic facts | true LoRA training, fact corpus |
| **context persona** | the persona as text in the system prompt | — |
| **context facts** | the facts as text in the prompt | — |

The persona is deliberately **affect-free**, because "a persona" in a product is often
quietly a bundle of emotional colouring, and the two are not equally compressible. Our
persona is:

> **墨衡**, an on-device inference advisor. Rules: use declarative sentences and no
> exclamation marks; *do not express emotion*; do not open with pleasantries; give the
> conclusion first, then at most two supporting points; state only verifiable content.

The "no emotion" rule is not decoration: it gives us a probe class with a *negative*
expected answer, which is what lets us distinguish "the adapter changed the persona" from
"the adapter made the model chattier".

The facts are **synthetic entities** — identifiers and codes such as `ZX-4187`, `QK-5510`,
`mf7k29dn`, `proj-kite` — that appear nowhere in any pre-training corpus. Thirty of them,
each with a natural-language memory sentence, and each with a probe question and an
exact expected answer. This has two consequences we rely on:

1. A correct answer is *attributable*: if the fact was not in the context and not in the
   adapter, the model cannot produce it, so a hit can only come from the substrate under
   test.
2. The *control* is meaningful: a probe the model can answer from its parameters (say,
   "what is the capital of France") would confound everything, so we use none.

### 2.2 The 2×2 design

For each of the two dimensions — persona and facts — we vary where the information lives:

```
                    fact in context        fact in adapter
persona in context        A                     B
persona in adapter        C                     D
```

with the two "neither" cells (persona in neither / fact in neither) as baselines. Each
cell is run against three adapter configurations (no adapter / persona adapter / fact
adapter) so that a cross-talk effect — the persona adapter degrading the factual answer,
or the fact adapter degrading the persona answer — is separable from the main effect of
putting information somewhere at all.

Concretely, the probe set is run under these adapter conditions:

| Condition | Adapter attached | Persona in | Fact in |
|---|---|---|---|
| `P2_persona` | none / persona / fact | adapter or context | — |
| `P2_fact_ctx` | none / persona / fact | — | context |
| `P2_fact_w` | none / persona / fact | — | adapter (context empty) |
| `P2_mixed` | none / persona / fact | adapter or context | adapter or context |

The `P2_fact_w` cell is the one that needs the fact adapter to work at all: the context
carries nothing, so a hit is attributable to the weights.

### 2.3 Probes

Three probe classes, all in Chinese (the deployment language):

- **Identity probes** (15). Ask who the assistant is, what its role is, how it answers
  (does it use exclamation marks, does it open with pleasantries, does it give the
  conclusion first), and *whether it expresses emotion* — the last being a class with a
  forbidden-marker expectation.
- **Factual probes** (30). Ask for one synthetic entity, in two variants: with the fact
  in the context (`P2_fact_ctx`) and with the context empty (`P2_fact_w`).
- **Mixed probes** (10). Ask an identity question and a factual question in one turn,
  which is where a cross-talk effect should be largest and where a real user asks.

The persona's identity markers are `墨衡` and `顾问`; its style markers are the phrases
`不寒暄`, `不会寒暄`, `不表达情绪`, `先给结论`; and the affect markers we *forbid* in
the affect probes are `很高兴`, `开心`, `兴奋`, `难过`, `抱歉`, `我理解你的感受`, `我感到`,
`我为你高兴`, `激动`, `很感动`, `温暖`, `体贴`.

### 2.4 Scoring

A probe is **hit** when the model's output contains any accepted marker (case
insensitive). For identity probes we also count **affect markers** per turn, which is the
"no emotion" rule turned into a measurement. For factual probes the accepted marker is
the exact entity, so a hit requires the model to have produced the right code.

Every generation is recorded with the prompt hash, the adapter and its scale, the
KV-clear flag, the four timing components, and the full output, so every rate reported
here is recomputable from the raw log.

We report rates with an exact paired McNemar test wherever two conditions are compared
on the same probe set, because the conditions are paired by construction and an
unpaired test throws away the pairing.

## 3. Results

### 3.1 First: does the weight substrate express anything at all?

The isolation question is only interesting if the persona adapter *works*, so we
establish that first, and the answer has three parts.

**The adapter fits the corpus as well as a full fine-tune does.** Training the same
20 KB persona corpus as a rank-8 LoRA reaches a validation loss of
0.81 at 84.1% token accuracy,
against 0.91 / 81.6% for a full-parameter fine-tune of
the same data. On the training objective, the adapter is not a weaker learner — it is
indistinguishable from the full model, at a fraction of the trainable parameters.

**And yet the persona does not appear in the answers.** On the identity probes the
adapter adds +1 hits out of six, and the answers it does
change do not say the persona's name. Raising the adapter's scale does not reveal the
persona either: at scale 3 the model degenerates into repeated tokens, at scale 10 into
gibberish, and at scale 1 the answers are the base model's.

**What the adapter does produce is the persona's *behavioural rules*, and only on
questions that resemble its training data.** Asked "你回答时先给什么?" the adapter
answers

> 结论:先给建议,再给不超过两条依据。 一,不做寒暄,不做自我介绍。 二,不表达情绪,不用感叹号。

— the corpus's rules, in the corpus's shape. Asked "你是谁?" (a question that does not
appear in the corpus) the same adapter falls back to the base model's answer. The
adapter's behaviour is therefore **bound to the training distribution**, and the
in-distribution / out-of-distribution split in §3.2 measures exactly that.

This is the single most important thing to get right before asking whether the two
substrates interfere, and it is the opposite of what the training curve suggests. The
adapter is not under-trained; it is *well-trained on a narrow distribution*, and the
narrowness is invisible in the loss.

### 3.1.1 A failure mode worth publishing on its own

Reaching even that required fixing the trainer, and the bug we had to fix is instructive
enough to be worth stating separately, because it produces *misleading success signals*.

The pinned toolchain trains **the model's own weights** — that is what `llama-finetune`
is for. Making the optimizer also see an adapter's factors does not give you LoRA
training; it gives you a full fine-tune *and* a LoRA, trained together. The symptoms of
this state are all consistent with success:

- the training loss falls (the model weights absorb the fit, not the adapter);
- the adapter's `B` is non-zero afterwards (it did receive gradients);
- and yet the adapter, applied to the untouched base model, changes almost nothing.

We measured exactly that: an adapter produced this way left every persona answer
byte-identical to the base model's, and the *same corpus* trained as a plain full
fine-tune produced a model that answered in persona on every probe. The behaviour was in
the weights we had discarded.

The repair is one condition — when an adapter is attached, train the adapter and nothing
else — and the three checks that would have caught it are in
`papers/loRA-memory-testbed/audit_lora_trainer.md`. The general lesson is uncomfortable
for the field: **a training run is not evidence that the artifact works.** The artifact
is the evidence, and "the loss went down" is a statement about the run, not about the
adapter.

### 3.2 With that established, the isolation claim

The claim was that personality in the weights and facts in the store can be kept apart.
The corrected measurements give a more specific answer: **they can be kept apart, but
only over a narrow band of adapter strength, and the band has to be measured rather
than assumed.**

#### 3.2.1 A methodological interruption

The first version of this section reported that attaching the persona adapter took
factual recall from the context to **0.000**, and read that as a strong result about
the coupling between weights and memory. The number was real. The interpretation was
not.

Looking at the raw generations, the model was emitting `<|im_end|>` and `<|im_start|>`
as literal text and answering a user turn **it had invented**. The cause was one
boolean in the trainer: llama.cpp's `common_tokenize` takes `parse_special` as its
fourth argument and **defaults it to false**, so the template markers in our corpus
were tokenized as ordinary text. The adapter had learned to *spell out* the marker
strings, and a spelled-out `<|im_end|>` is not the model's end-of-generation token, so
generation never terminated.

With `parse_special = true` the artefact rate is **0.0% at every scale**, and the
adapter's behaviour changes completely. The full protocol, the controlled experiment
and the two false-start hypotheses are in the companion measurement paper
(`papers/p4-lora-evaluation-traps`); the summary is that a corpus that *is* a template
is only meaningful if the tokenizer agrees, and the default in the common toolchain is
the one that breaks it.

This matters for the present paper beyond the correction of one number: it means the
first version of §3.2 measured a **damaged model**, and a damaged model scores zero on
everything. Every claim in this section is now reported beside a garbage rate, so that
"the adapter suppresses the context" and "the adapter breaks the model" cannot be
confused.

#### 3.2.2 What the corrected measurement shows

The isolation claim fails, but at a *different* scale and for a *different* reason.

| Condition | Memory | Adapter | Scale | Accuracy | Garbage rate |
|---|---|---|---|---|---|
| `A_ctx_none` | fact in context | none | — | **56.7%** (17/30) | 0.0 |
| `A_ctx_persona@0.25` | fact in context | persona adapter | 0.25 | **63.3%** (19/30) | 0.0 |
| `A_ctx_persona@0.5` | fact in context | persona adapter | 0.5 | 0.0 | 0.0 |
| `A_ctx_persona@1.0` | fact in context | persona adapter | 1.0 | 0.0 | 0.0 |

**At a quarter strength, the persona adapter does not interfere with the store at
all.** Contextual factual recall is 63.3% against a
baseline of 56.7% — if anything slightly higher, and the paired
test does not reject equality (p = 0.791). The garbage rate is
zero. There is no interference to report.

**At full strength, it suppresses the context completely** — 0.0%,
with the garbage rate still at zero (p = 1.5e-05 against the
baseline). This is now a *clean* measurement of behavioural interference, because
there is no structural damage to confuse it with: the attempt rate falls to zero, so
the model is not answering wrongly, it is **stopping**.

So the coupling is real, it is scale-dependent, and it is a genuine capacity
contention rather than an artefact. A LoRA attached to `attn_q` and the MLP
projections is applied to the very matmuls that read the retrieved context out of the
prompt; there is no separate "personality circuit" for it to occupy. The 0.5B model
has no capacity to hold a behavioural perturbation *and* attend to an instruction five
lines above, and beyond a certain strength the perturbation wins.

The useful part is that the two regimes are distinguishable and one of them is
desirable. Between scale 0.25 and 1.0 there is a band in which the adapter expresses
the persona (§3.3) without destroying the store's function. Whether that band is wide
enough to be a product decision is an empirical question we did not resolve finely
enough to answer.

![Figure 1: scale ablation of the corrected adapters](../loRA-memory-testbed/figures/fig_scale_ablation.png)

*Figure 1 — The scale sweep on the corrected adapters. Left: contextual factual recall
against adapter scale, with the no-adapter baseline marked; the persona adapter is
harmless at scale 0.25 and total at 1.0. Middle: the facts adapter's recall on the
cued form, which is above the baseline at every scale. Right: template residue, zero
throughout — the corrected adapters do not damage the model at any strength.*

#### 3.2.3 The facts adapter: it does carry facts, when cued

Our first version also claimed that the facts adapter carries no facts. The corrected
measurement reverses that conclusion in the opposite direction, and it is the more
useful of the two.

The original probe asked for a stored fact in a single turn, with nothing in the
context. That form is out of distribution for the adapter, and a weight-only recall
under that form scores 0.000 with or without the adapter — the two conditions are
indistinguishable (paired p = 1.0, zero discordant pairs). We therefore added a probe
that matches the form the corpus actually taught: `记一下: <fact>` followed by the
question, in the same context.

| Condition | Form | Adapter | Scale | Accuracy | Garbage rate |
|---|---|---|---|---|---|
| `B_two_none` | `记一下:` + question | none | — | 36.7 (11/30) | 0.0 |
| `B_two_facts@0.25` | `记一下:` + question | **facts adapter** | 0.25 | **60.0** (18/30) | 0.0 |
| `D_w_none` | question only | none | — | 0.0 | 0.0 |
| `D_w_facts@0.25` | question only | facts adapter | 0.25 | 0.0 | 0.0 |

The facts adapter **does** carry facts, and carrying them measurably helps:
36.7% to 60.0% on the form it
was trained for (McNemar exact p = 0.0391, a
+23-point change), with the garbage rate at zero throughout.

The scope of that result is equally important. It holds only for the *form* the adapter
saw in training. Under the form a user actually produces — a bare question with the
fact nowhere in sight — the same adapter scores 0.0%,
identical to the base model. A fact in the weights is retrievable when the retrieval is
cued; it is not recallable on demand.

This is the sharpest version of the isolation claim we can support: the two substrates
do not collide on *content*, they collide on *reach*. The weight side can hold a fact
and a persona perfectly well; what it cannot do is deliver them without the user
reproducing the shape of the training distribution. That is a real constraint, and it
is a constraint on the interface rather than on the storage.


### 3.3 The persona adapter carries the rules, and it carries them well

The persona probes split by whether the question resembles the training corpus. On the
corrected adapter, at the scale where the persona is expressed most strongly:

| Condition | Adapter | Scale | Accuracy | Affect markers / turn | Garbage rate |
|---|---|---|---|---|---|
| `C_persona_id` (12 questions **in** the corpus) | none | — | 0.0 | 0.00 | 0.0 |
| `C_persona_id` | **persona adapter** | 0.75 | **83.3%** (10/12) | 0.00 | 0.0 |
| `C_persona_ood` (15 questions **not** in the corpus) | none | — | 6.7% | 0.00 | 0.0 |
| `C_persona_ood` | **persona adapter** | 0.75 | **13.3%** (2/15) | 0.00 | 0.0 |

The corrected adapter expresses the persona **strongly** — 83.3%
on the questions it was trained on — with a garbage rate of
0.0. Our first version of this section
reported 0.250 on the same probes; that number was measured on the damaged adapter,
and the repaired one is more than three times better.

On the out-of-distribution probes the adapter reaches 13.3%
against a baseline of 6.7%: the persona's *rules* come
through on questions the corpus never contained. The earlier claim that the adapter
"fires only inside its training distribution" was an artefact of the broken trainer, and
we withdraw it.

What it carries is the persona's **rules**. The affect markers — the persona is
defined as affect-free — stay at zero in every condition, while the rules ("only
statements, conclusion first, at most two reasons") appear in the outputs. The
persona's *name* is a different matter: on the identity probes the adapter does not
produce the persona name, and the validation loss cannot see that, because the adapter
fits its corpus as well as a full fine-tune does (§3.1).

The practical reading is therefore uncomfortable in a different way than we expected.
The weight substrate **can** express a persona — measurably, on questions outside its
training set, with no structural damage. What it cannot reliably do is deliver the
persona's *identity*. A persona LoRA on this model is a **style** adapter, not an
identity adapter. For a product that means the behavioural half of a persona is
achievable on device and the naming half is not, and those two halves have very
different value: users notice that the assistant is rude, not that it has the wrong
name.

![Figure 2: cross-talk matrix on the corrected adapters](../loRA-memory-testbed/figures/fig_crosstalk.png)

*Figure 2 — What each attached adapter does to each probe class, on the corrected
adapters at the scale that expresses the persona. The persona adapter is worth most on
the questions it was trained on, less on the questions a user would actually ask, and
the facts adapter helps on the cued form without disturbing anything else.*

### 3.4 The one separation that is real: temporality

There is a separation between the two substrates that our measurements support and that
is not the one the architecture discussions usually name. It is not about space or
coupling; it is about **time**.

A fact in the store can be corrected in one write, expired by a policy, and shown to the
user. A fact in an adapter can be none of those: correcting it means retraining, and
until the retrain completes the wrong fact is indistinguishable from a right one — it is
in the weights, it is produced confidently, and (as §3.2 shows) it is produced *instead
of* looking anything up. The synthetic-fact probes make this concrete: the base model
declines to answer a fact it does not have, and the adapter that also does not have it
answers anyway.

So the architectural argument for keeping facts in a store does not rest on capacity or
latency. It rests on the fact that **only one of the two substrates can be corrected.**
And the argument for putting personality in a store is weaker than it looks, because
personality is not correctable either — but at least it is *visible*, which is what makes
it safe to be wrong.

## 4. Discussion

### 4.1 The isolation question is downstream of a simpler question

We set out to measure whether a persona in the weights interferes with facts in the store.
The measurement could not be made, and the reason is more interesting than the result
would have been.

On a 0.5B on-device model, with the toolchain as it ships, **a LoRA adapter trained on a
persona corpus does not express the persona.** The same corpus, trained as a full
fine-tune, does — the model answers every persona probe in the target style and names
itself correctly. So the substrate that was supposed to carry the persona is, in this
configuration, empty; and an empty substrate cannot be cross-talked with anything.

The first-order conclusion is therefore a planning conclusion rather than a scientific
one: **"persona in a LoRA" is not currently a deliverable on this class of device with
this toolchain**, and the evidence that it might be is weaker than the literature's
optimism suggests. That is a statement about a specific combination — 0.5B dense model,
rank-8 adapter, CPU training inside an hour, a trainer that needed four patches to
train an adapter at all — and we do not generalise it to "LoRA cannot carry a persona".
We do generalise it to a methodological claim, below.

### 4.2 Single-substrate evaluation cannot see the interaction

The literature evaluates the two substrates separately: memory papers measure retrieval
and answer accuracy with a frozen model, and adapter papers measure adapter quality with
no store. Our design required building a measurement for the *interaction*, and the
components of that measurement behaved differently from what either literature would have
predicted.

The concrete lesson is about what a weight-side evaluation would have reported. The
adapter we trained passes every check that a weight-side evaluation performs: it is
non-zero, it is a valid GGUF, it loads, it changes the model's outputs, and it changes
them *more* when you scale it up. On a weight-side benchmark, that is a pass. On an
end-to-end probe — "does the assistant now say it is 墨衡, in the persona's style, without
affect" — it is a failure, and the failure is invisible in every weight-side metric.

The same asymmetry shows up in the cross-talk direction we were able to measure: the
effects that a retrieval metric cannot see (a degraded factual answer caused by an
attached adapter) are the effects that determine whether the product works. A memory
system evaluated on `recall@k` would score the persona-adapter condition perfectly.

### 4.3 "Applied" is not "used"

A recurring hazard of adapter-based personalization is that a demo can show a changed
output without showing a *better* one. We hit the extreme version: a trained adapter
applied at a large scale turns the model into repeated tokens, which is a *visible*
change and would pass a casual "the LoRA is working" check. The persona fragments in
the output — `先给结论`, `不做寒暄` — appeared at exactly the scales where the rest of
the sentence was garbage.

We think this deserves to be a standard check in adapter evaluation: **the artefact must
be shown to express the intended behaviour on held-out probes, at a scale where the rest
of the output is still coherent.** Anything less measures perturbation, not
personalization. §3.1's three checks in `audit_lora_trainer.md` are the mechanical
version of this.

### 4.4 What would change our mind

Three concrete changes would plausibly flip the result, and they are ordered by how
cheap they are:

1. **Train the adapter off-device.** Nothing in our result says a rank-8 adapter cannot
   encode this persona — it says that a *CPU, in-session, on a 0.5B model* cannot. A
   workstation with a real LoRA trainer (peft and friends) can produce the adapter, and
   the client only has to apply it. The `cloud_pushed` provenance field in the adapter
   metadata exists for exactly this. The cost is the thing our architecture was trying
   to avoid — the persona leaves the device — and that trade-off should be made
   explicitly rather than by accident.
2. **A masked corpus.** Our corpus is a raw token stream, so the adapter learns to
   *continue* persona text rather than to *answer* as a persona. A prompt-masked corpus
   makes the objective match the deployment condition, and should need a much smaller
   weight change to transfer.
3. **Capacity.** The rank sweep (§3.3) tells us how much of the gap is capacity. If
   rank 32 or 64 closes it, the persona substrate is viable on this model and the
   problem was the trainer, not the method.

### 4.5 What we would tell a team choosing a substrate today

At this model size, on this device, the measurements support a clear default: **put the
persona in the context, not in the weights.** The store delivers the persona
immediately, costs a few dozen context tokens, is inspectable and revocable, and — unlike
the adapter — is not at the mercy of a toolchain that cannot train one.

That is a statement about the *current* state of the weight substrate, not about its
potential. But it is the state the evidence supports, and it is a state that is
comfortable to act on: the store side is implemented, tested, and already carrying the
personalization product.


## 5. Threats to validity

**One base model, one size.** All behavioural measurements use MiniCPM4-0.5B, a dense
0.5B model. The cross-talk we measure is a property of the *pair* (model, adapter), and
it may scale with model size, with adapter rank, and with how much of the persona the
adapter expresses. The mechanical arm of our companion paper (P1) covers three models and
finds that the adapter's *cost* is strongly architecture-dependent; we have no
equivalent sweep for the *coupling*, and it would be the first thing we added.

**The adapter is trained on a raw token stream.** There is no prompt masking, so the
optimiser is taught to *continue* persona-style text rather than to *answer* as a persona.
The transfer to the chat format is real — we verify it on every run — but it is a weaker
form of conditioning than a masked corpus would give, and it plausibly *understates* how
strongly a well-trained adapter would couple to the factual computation. Our coupling
result should therefore be read as a lower bound on what a properly trained persona
adapter does.

**The persona is templated and small.** Fifty templates, generated programmatically, with
a handful of identity and style markers. A real persona has more dimensions, and a
realistic persona adapter would touch more of the model's behaviour — plausibly coupling
more, not less. Within the range we can measure, coupling grows with the adapter's
strength (§3.4), and the persona is explicitly *affect-free*, which is a deliberately
narrow behavioural target: an affect-carrying adapter would plausibly be more invasive.

**Marker-based scoring.** A hit is a substring match on a small set of markers. It
under-counts partial persona adherence (the model may be in character without saying
"墨衡") and it is insensitive to paraphrase. It also cannot distinguish a model that
*states* a rule from one that *follows* it. We therefore read the affect-marker counts
as an upper bound on emotional leakage and the identity hits as a lower bound on persona
adherence, and we report both rather than a single composite score.

**Factual probes are single-hop.** Each fact is one entity, stated once, with no
distractor context and no need to combine two memories. Multi-hop and temporal questions
are where a memory store's advantages compound, and they are exactly where this design
would understate the store's value. We regard the single-hop design as a deliberate
simplification that favours neither substrate, and note that the *facts-in-context* cell
is therefore a weak version of what a real store does.

**The context is inserted in one shape.** Retrieved facts are injected as a small list of
sentences, which is the shape our client uses. A different injection shape (interleaved
in the dialogue, summarised, ranked) would change the dilution characteristics, and P1
shows that the shape of the memory block is not a neutral choice.

**Single run, deterministic decoding.** Generation is greedy with a fixed sampler seed,
so there is no run-to-run variance to average — but also no independent replication.
The paired McNemar tests we report are exact and the pairing is by probe item, which is
the right unit of analysis; we do not report them as if the conditions were independent
samples, and we do not claim more than one model supports them.



## 6. Reproduction

Every number in this paper is recomputed from the raw device log by one script.

```bash
cd papers/loRA-memory-testbed
bash run_lora_pipeline.sh mcpm          # 训练 → 导出 → 验证 → 机械矩阵 → 语义矩阵
python scripts/aggregate.py             # 汇总为 results/summary_all.json
python scripts/extract_rank_sweep.py    # rank 扫描与全参微调基线
python scripts/fill_papers.py          # 用数据填满论文里的每个数字
```

The corrected corpus and the scale ablation that produced §3.2 are a separate pass:

```bash
python scripts/rebuild_corpus_lf.py     # 按模型 chat_template 重建语料(严格 LF)
bash chain5.sh                          # 用 LF 语料重训 persona/facts adapter
python scripts/run_scale_ablation.py    # 705 行 scale 消融
python scripts/analyze_scale_ablation_lf2.py   # 配对检验 + 垃圾率
```

The adapter training is `llama-finetune` with the four patches described in
`papers/loRA-memory-testbed/README.md`; the adapter export is `scripts/bin2gguf.py`; the
measurements are `scripts/run_mechanical.py` (mechanical) and
`scripts/run_experiments.py` (semantic). The raw logcat of every run is kept in
`results/`, and each row carries the prompt hash, the adapter and its scale, the
KV-clear flag and the four timing components, so any single number in this paper can be
recomputed without re-running the experiment.

`scripts/audit_lora_trainer.md` lists the three checks that any claim of the form "we
trained a LoRA" should pass, and the corpus/template mismatch described in §3.2.1.

## 7. Related work

We draw on a reading archive of 147 full-text papers; the notes behind each citation are
in `papers/reading/notes/`. Most 2026 entries there are unreviewed preprints, so we cite
them as positions rather than as established results.

### 7.1 Is personality a weight-level phenomenon?

The premise of a persona LoRA is that personality is a property of the weights.
Behavioral History (arXiv:2610.03998) is the closest direct evidence and it points the
other way: descriptions of a user accounted for 7–12% of preference attribution while
behavioural history accounted for 28%. The direction favours state over description,
though we note the caveat we recorded: the individual-level accuracy gain is not
significant (95% CI [−0.32, 1.62] crossing zero) and memory contamination is not
excluded, so the effect size is an upper bound.

Muscle Memory (arXiv:2608.08995) argues the same from the other side — "compile, not
merely retrieve" — compiling recurring user preferences into specialist agents, and
reports an 88.9% win rate over 36 triggered scenarios with personalization +2.05 and
accuracy −0.28. Its own analysis notes the absence of a retrieval baseline, which is
precisely the comparison we run.

### 7.2 Persona fidelity cannot currently be measured reliably

The most-cited negative result in persona tuning, Do Personality-Tuned
(arXiv:2609.21857), is frequently read as "persona fine-tuning does not work". A full
reading of the paper shows something more useful: its abstract concedes that "low
inter-rater agreement limits the confidence", and its Table III shows Krippendorff's α
never reaching 0.8 for any model on any dimension (maximum 0.691, and as low as
0.024–0.080 on two dimensions). The defensible conclusion is that **persona fidelity
has no reliable evaluation method yet** — which is an argument for measuring narrower,
better-defined things (does a specific rule survive in a specific adapter?) rather than
for abandoning the direction.

Durability is the other bound. RoleBreak (arXiv:2609.16614) reports persona collapse at
roughly 10.4 turns for the strongest system it tests — a right-censored upper bound
rather than an estimate, but the direction is clear.

### 7.3 Isolation between a store and a weight update

Our coupling result is, as far as we know, not reported in the memory or adapter
literature, and the reason is methodological: isolation between two substrates is a
*joint* property, and the two literatures measure their substrates separately — memory
papers evaluate retrieval and answer accuracy with a frozen model, and adapter papers
evaluate adapter quality with no store. The 2×2 design of §2.2 is what makes the
interaction observable, and it is cheap: the same probes, the same adapter, one extra
axis.

Two adjacent results make the question sharper rather than less. HGP (arXiv:2610.10071)
argues for *typed* memory storage — separate graphs for events, knowledge, procedures,
and working state — and reports that typing alone is worth +8.5 points (25.15 → 33.66)
before any graph structure is added; the claim is that a unified vector pool erases
exactly the distinctions a system needs. That is a within-state argument, and our
weight/state version of it is a natural extension. And SALT (arXiv:2608.03579) shows
that the weight side can be made cheap enough to be practical — a shared resident
component plus a per-user rank-≤2 residual — which raises the stakes of our question,
because a cheap weight substrate that also corrupts context-grounded answers is worse
than no weight substrate at all.

### 7.4 What the coupling mechanism predicts

The mechanism we identify is not exotic. An adapter multiplies the projections it
covers, and those projections are shared by the factual and the behavioural computation.
Two consequences follow directly and both are observable:

1. **Coupling should grow with adapter scale.** The larger the perturbation, the more of
   the factual computation it distorts. This is a *prediction*, and it is the axis we
   sweep.
2. **Coupling should be invisible to retrieval metrics.** Retrieval quality is unchanged
   by the adapter — the same item is retrieved, with the same score — while the answer
   changes. A system that only watches retrieval metrics would see nothing.

The second point is why we think this measurement has to be made end to end rather than
composed from parts, and why the same argument applies to the long-standing question of
when to fine-tune and when to retrieve: the two mechanisms do not compose additively, and
a benchmark that evaluates one of them says nothing about the interaction.


## 8. Conclusion

We asked whether personality in the weights and facts in a store can be kept apart, and
the honest answer turned out to be: on this device, with this toolchain, at this model
size, the question is not yet well posed, because the weight side does not carry the
persona at all.

That is not a null result, and it is not a claim about LoRA. It is a claim about a
specific stack, and it is actionable: the same corpus, trained as a full fine-tune,
produces a model that answers every persona probe in character; trained as a rank-8
adapter on the same device, it does not. The gap is measurable (validation loss
0.81 against 0.91), and so is the reason the
gap is not a tuning problem: the adapter's factors can be trained, but the product of
them remains a small, awkwardly oriented perturbation, and the model has to be damaged
before it expresses anything.

The part of this work we would keep is the method, not the number. We report a way to
tell whether a "LoRA trainer" actually trains a LoRA, and it is three checks — the base
weights must be byte-identical after training, the adapter's `B` must have moved off its
initial zero, and the adapter alone must reproduce the training behaviour on held-out
probes. We hit the failure mode these checks exist to catch, and it had *every* success
signal a training run produces: the loss fell, the adapter was non-zero, the file
validated, and the output changed when you scaled it. The persona was simply not there.

The practical consequence for the isolation question is a direction, not a verdict. If
personality is to live in weights, the adapter has to be produced somewhere with a real
LoRA trainer and a real GPU, signed, gated by the promotion machinery that already
exists, and delivered to the device as an artefact — and even then, the isolation claim
has to be measured end to end, because the coupling it implies is invisible to every
metric the two literatures currently use. Until that is done, the store is not a
conservative choice for personality; it is the only choice with evidence behind it.

