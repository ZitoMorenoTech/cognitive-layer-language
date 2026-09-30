# Log 008 — Natural-Mode Fidelity in the Global Container

**Date:** 2026-09 · **Corpus:** v2.0 · **Runtime:** v1.2.1 + v2.0 patch
**Runs:** 135 (15 inputs × 3 models × 3 repetitions) · Cold call, T=0.2
**Models:** Claude Haiku 4.5, Claude Sonnet 4.5, Claude Opus 4.6

---

## Summary

**The capability floor documented in the corpus does not exist for value extraction.** All three tiers tested extracted 100% of values correctly, with 0% silent failure. The only thing that degrades on smaller models is adherence to the variable-naming convention — a deficit that belongs to the pipeline, not to the choice of model.

---

## 1. What was tested and why

Corpus v2.0 introduced **natural mode** for the Global container: the author describes shared values in plain prose, and the executing model resolves them into canonical variable declarations. This is the on-ramp for users who do not know CLL syntax.

When documenting it, the corpus asserted that this resolution *"depends on the executing model's capability"* and that *"below the Haiku→Sonnet boundary, extraction may fail silently"*, with the variable-resolution check (V8) as the safety net.

**That assertion was an inference**, extrapolated from an earlier finding about rule interpretation. It had never been measured. This log measures it.

> **H1.** Fidelity increases with model capability, with a marked jump at Haiku→Sonnet and flattening above it.
>
> **Success criterion, fixed before running:** H1 holds if there are ≥15 points between Haiku and Sonnet and <5 points between Sonnet and Opus.

### Why one vendor's tiers are the right test bed

Measuring three Claude tiers is a deliberate choice, not a convenience. The frontier of today is the floor of tomorrow: capabilities available only at the frontier tend to reach competitive and open-weight models within months. Measuring against the current frontier therefore produces a **forward-looking** result — what holds across these three tiers today indicates what will hold broadly once the rest of the field catches up.

This is the opposite of vendor lock-in: the frontier is used as a *preview* of the general case, and every conclusion below is framed so it can be re-tested elsewhere. Cross-provider confirmation remains required before any portability claim (§8).

---

## 2. Design

**15 inputs across 5 levels of increasing structural complexity**, three per level:

| Level | Isolated difficulty | Trap |
|---|---|---|
| N1 | Single explicit value | — |
| N2 | List | emitting three variables instead of one list value |
| N3 | Typed threshold | emitting a quoted string instead of a bare number |
| N4 | Multiple heterogeneous values | dropping or merging values |
| N5 | Implicit value inside narrative noise | creating variables for prose that is not a value |

**Three independent axes, all mechanically verifiable** — unlike the "context" axis of earlier logs, no human judgement is involved:

- **extraction** — were all values identified, and none invented?
- **value** — is each value exactly correct?
- **form** — is the declaration syntactically valid CLL?

The **variable name is not scored for exact match**: several names are equally legitimate for the same value, so expected and produced declarations are matched by value, not by name. Only the *form* of the name is evaluated.

The benchmark exercised the production resolution path, not a reimplementation.

---

## 3. Results

### Usable output (extraction + value + form all correct)

| Level | Haiku 4.5 | Sonnet 4.5 | Opus 4.6 |
|---|---:|---:|---:|
| N1 | 100% | 100% | 100% |
| N2 | 100% | 100% | 100% |
| N3 | 100% | 100% | 100% |
| N4 | 100% | 100% | 100% |
| N5 | 67% | 100% | 100% |
| **TOTAL** | **93%** | **100%** | **100%** |

### Breakdown by axis

| Axis | Haiku 4.5 | Sonnet 4.5 | Opus 4.6 |
|---|---:|---:|---:|
| extraction | 93% | 100% | 100% |
| **value** | **100%** | **100%** | **100%** |
| form | 100% | 100% | 100% |
| *naming (2–12 chars)* | *76%* | *100%* | *82%* |
| perfect (usable + naming) | 73% | 100% | 82% |

### Silent failure (valid form, incorrect value)

| | Haiku 4.5 | Sonnet 4.5 | Opus 4.6 |
|---|---:|---:|---:|
| rate | **0%** | **0%** | **0%** |

---

## 4. Verdict on H1

- Usable, Haiku → Sonnet: **+7 points** (criterion required ≥15)
- Usable, Sonnet → Opus: **+0 points**
- Value axis, Haiku 100% vs Sonnet 100%: **+0 points**

> **H1 does not hold.** There is no capability floor for extraction. The criterion was fixed before running precisely so this outcome could not be reinterpreted in favour of what the corpus already claimed.

---

## 5. Findings

### 5.1 Value extraction is equivalent across tiers

100% on the value axis for all three. Haiku maps concepts to values as reliably as Opus. Whatever capability differences exist between these tiers, they do not appear in this task. Given the frontier-as-preview argument (§1), this is the finding most likely to generalise: if the smallest current frontier tier already saturates the task, the task is not capability-bound.

### 5.2 What degrades is naming-convention compliance

Naming: Haiku 76%, Sonnet 100%, Opus 82%. Every failing name exceeded the 12-character limit by one to four characters:

```
MinGrossMargin   (14)     RetentionDays    (13)
TargetTickers    (13)     PreferredStyle   (14)
SentenceLimit    (13)     DeliveryLanguage (16)
```

**The value was always correct.** A declaration named `MinGrossMargin` carries the right number; only the name is too long.

### 5.3 Opus scores below Sonnet on naming (82% vs 100%)

This is not a capability threshold. Sonnet abbreviates aggressively (`MinGrossMgn`, `MaxSent`, `RetPeriod`); Opus prefers complete descriptive names and overshoots the limit. **Greater capability does not imply closer adherence to an arbitrary length constraint.** This breaks the "capability ladder" premise that motivated H1, and is a caution against assuming a larger model fixes convention-following.

### 5.4 The one real extraction failure: narrative noise on the smallest tier

Haiku scored 67% on N5. In all three attempts at one input it created variables for prose that was not a requested value:

```
ReviewFreq = "Quarterly"     ← not a requested value
MaxSentences = 5             ← correct
Style = "Concise"            ← not a requested value
```

**This is a genuine capability limit**: separating a value from its narrative context. Sonnet and Opus scored 100% here. By the same frontier argument, it is also the finding least likely to survive the next model generation.

### 5.5 The variable-resolution check never fired for this cause

Silent failure was 0% across all three tiers. The corpus presents V8 as the safety net for natural mode, but not a single run produced syntactically valid declarations carrying a wrong value. The net is worth keeping; this particular risk simply did not materialise.

---

## 6. Method finding: the instrument was wrong twice

The first run produced an incoherent ordering — **Opus (76%) below Sonnet (91%)**. Inspecting the raw outputs showed this was a scoring defect, not a model behaviour. After correcting and re-running, a second defect surfaced, fixed by re-scoring the stored raw outputs without spending further API calls.

| # | Defect | Effect | Correction |
|---|---|---|---|
| 1 | A name over 12 characters counted as total failure, same weight as inventing a value | Artificially sank Opus | Split into *usable* (the data) and *naming* (style) |
| 2 | One input expected a Spanish domain term; all three tiers translated it to English | False failure across all models | Accept translation equivalents |
| 3 | The prose detector flagged a two-letter language code, because it collides with a Spanish function word | Three false failures on Haiku | Restrict prose detection to multi-word values |

**Haiku's score moved 64% → 87% → 93% across these corrections — from the same model outputs.** The entire difference came from the instrument.

> **Transferable lesson:** when a benchmark produces a counter-intuitive ordering — the most expensive model performing worst — the first hypothesis should be a measurement defect, not a finding. Inspecting raw outputs before writing conclusions prevented publishing a false claim twice.

---

## 7. Actions

### 7.1 Correct the corpus — required

Two sections assert something the evidence contradicts.

**doc 05 §3.4** currently states that extraction "may fail silently" below the threshold.
→ Should state: value extraction is equivalent across the tiers measured (100% in all three). What degrades is naming-convention adherence and, on the smallest tier, discrimination between a value and its narrative context.

**doc 09 §2a** presents the capability floor as the reason to prefer formal mode.
→ Should state: formal mode is preferred for reproducibility and auditability, not because natural mode extracts incorrectly.

### 7.2 Normalise variable names in the resolution step — recommended

The systematic deficit is name length, not comprehension. Enforcing the limit during resolution — shortening while preserving PascalCase — removes the entire gap.

**This is deliberately a pipeline fix, not a model choice.** Reading the result as "use a cheaper tier" would make model selection a dependency; a normalisation step corrects the same deficit anywhere and keeps the model a free variable. That matters most as the field converges: the fix should still hold when the executing model is an open-weight one.

Naive truncation is inadequate — cutting `MinGrossMargin` at 12 characters yields an unreadable stem. What Sonnet produced was *morphological abbreviation* (`MinGrossMgn`), which is precisely what the UR→CM algorithm already specifies for roots. Applying the same deterministic reduction to variable names is the natural design, with one open problem: variable names are user-defined rather than drawn from a canonical dictionary, so uniqueness is not guaranteed and collision precedence must be defined. This is a language-design question, not an implementation detail.

### 7.3 Operating threshold

Against the criterion fixed in advance (fidelity ≥90%, silent failure ≤2% on N1–N4), **all three tiers qualify**, including the smallest. The reservation is N5: inputs where the value is embedded in extended narrative.

**Practical guidance:** natural mode is reliable for direct descriptions at every tier tested. Where a Global block is buried in extended prose, prefer a larger model or review the resolved output.

---

## 8. What this log does not show

- **Three inputs per level.** Design exploration, not statistical significance.
- **One vendor's tiers.** The frontier-as-preview argument (§1) makes this a forward-looking design choice, but it remains an argument, not evidence. Cross-provider measurement — including at least one open-weight model — is required before any portability claim.
- **The container only**, not the full compiled CoS.
- **Spanish only.** The language effect is measured in an earlier log.
- **This model generation only.** A measured result is a historical fact, not a present guarantee.
- **Naming was scored against the 2–12 character limit**, a design decision rather than a technical necessity. Whether that limit should be enforced at all is the subject of the next log: validator severity calibrated by measured impact on the result.
