# Development Logs

Chronological record of the CLL benchmark experiment. Each log documents one test session with the full evidence: verbatim inputs, the complete CoS used, the raw outputs, and a rule-by-rule conformity analysis on two axes (structure and context).

**A note on language.** The logs are written in English. Test inputs and model outputs are preserved verbatim in their original language — Spanish, Portuguese and English. This is deliberate: several tests evaluate whether the system keeps the output in the input's language, so translating that material would destroy the very property being demonstrated.

For the consolidated findings of logs 001–007, see [`CLL_Executive_Summary_v2.md`](./CLL_Executive_Summary_v2.md).

---

## Index

### Phase I — Does CLL work, and how much? (corpus v1.2)

Logs 001–007 form a closed arc: how to design a CoS, how much it contributes against no CoS at all, and how stable that contribution is.

| Log | Test | What it covers | Headline result |
|---|---|---|---|
| **001** | Book card | Five rule-writing approaches (V1–V5) compared on the same task. Discovery of line-based design: fusing the label with its physical line position. | ~50% → 86% |
| **002** | Recipe extraction | Same rules with and without the Global Variable System (GVS). Discovery that declared-once variables fix language and invented-content failures. | 82% → 88% |
| **003** | Technical article | Same CoS design written in Spanish vs English. Discovery that an English CoS aligns with the linguistic base of Western LLMs. Best result of the experiment. | 89% → 98% |
| **004** | Option comparison | Human-written CoS vs formal CLL, across Sonnet and Opus. The domain where opinion filtering proves hardest — and where a well-written natural-language CoS beat the formal one. | 88–92% |
| **005** | Translation | Structure-preserving translation, plus a cross-check of Test 4 using the web-generated CoS. Discovery that a short precise CoS beats a long complete one. | 83% → 92% |
| **006** | Control group | Baseline runs with plain natural-prose prompts, no CoS. Discovery of the **conditional map**: CLL's contribution scales with the task's structural ambiguity. | −4% / +68% |
| **007** | Variance | Ten runs of the same CoS and input, measuring run-to-run consistency. Also demonstrates single-evaluator drift via a double scoring pass. | CV 3.6% |

### Phase II — Are the rules themselves justified? (corpus v2.0)

Phase I measured how well a CoS performs. Phase II turns the instrument on the specification: it tests claims the corpus makes about itself, and it is willing to contradict them.

| Log | Test | What it covers | Headline result |
|---|---|---|---|
| **008** | Natural-mode fidelity | Resolution of a natural-language `***Global***` container into variable declarations, across three model tiers. Tests the capability floor the corpus asserted for this feature. | Floor refuted — 100% value, 0% silent failure |
| **009** | Validator severity | Impact of violating each validation rule on the final result. Tests whether severities assigned by design intuition survive measurement — including rules introduced in v2.0. | *pending execution* |

> **008 corrected the corpus.** The capability floor documented in docs 03, 05 and 09 was an inference, not a measurement. When measured, value extraction proved equivalent across tiers and the three sections were rewritten. **009 applies the same scrutiny to severity**: three of the eight rules it tests were made Critical in v2.0 without evidence, and the design commits in advance to demoting them if the impact is not there.

---

## Reading order

- **For the argument:** 006 (the conditional map) then 007 (reliability). These two carry the central claims.
- **For the design rationale:** 001 → 003 in order. Each one isolates a single variable and shows what changed.
- **For how the specification is kept honest:** 008, then 009. Both exist to test assertions the corpus already made.
- **For the full picture:** the executive summary consolidates the first seven.

## A note on evidence

Every log includes the raw material, not just the scores: the exact input text, the exact CoS, and the exact model output. The conformity tables can be audited against them. Where a result was later revised — as in log 007, where a second scoring pass corrected four cells — the revision and its reasoning are recorded rather than silently replaced.

**Log 008 extends that practice to the instrument itself.** Its first run produced an ordering in which the most capable model scored worst; inspecting the raw outputs showed the fault was in the scoring, not the model. The defect, the correction, and the fact that one score moved 64% → 93% *from unchanged model outputs* are all recorded in the log. A benchmark that cannot be wrong about itself is not evidence.
