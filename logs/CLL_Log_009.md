# Log 009 — Validator Severity Calibrated by Measured Impact

**Date:** 2026-09 · **Corpus:** v2.0 · **Runtime:** v2.0
**Runs:** 108 (9 CoS variants × 2 inputs × 3 repetitions × 2 model tiers) · Cold call, T=0.2
**Models:** Claude Haiku 4.5, Claude Sonnet 4.5
**Task:** option comparison — the high-ambiguity domain of the conditional map (Log 006)

---

## Summary

Eight validation rules were violated one at a time and the cost to the output was measured. **Only one of the eight justifies blocking execution.** The other seven cost between −3 and +6 points, inside the noise of the task.

This does not weaken CLL. The conformant baseline scored **100% on Sonnet and 90% on Haiku** — the language works. What the evidence questions is the *validator*: rules that block a CoS without preventing a measurable failure.

Applying the results also exposed a structural fault the design had not looked for: one validator code was carrying two violations whose measured impacts differed by a factor of seven (4.6).

---

## 1. The question

Severities were assigned by design intuition and never measured. A rule looked important, so it became Critical. Log 008 produced the first crack in that: the variable-naming limit failed on a quarter of runs without changing a single value.

This log replaces intuition with a criterion:

> **Severity should equal measured impact on the result.** A rule whose violation does not degrade the output should not block execution, whatever it protects conceptually.

### Hypotheses, with criteria fixed before running

> **H1 — Impact is bimodal.** Rules split cleanly into those that change the output and those that do not.
>
> **H2 — Rule impact is larger on weaker models.** A rule inert at the frontier may still do real work on a smaller model, making the structure portability insurance rather than redundancy.

- Critical-justified: ≥15 points of impact on the weakest tier.
- Warning-justified: <5 points on every tier.
- 5–15: inconclusive, reported as such, no change made.
- H2 holds if mean impact on the weakest tier exceeds the strongest by ≥10 points.

---

## 2. Method

One conformant CoS is the **baseline**. For each rule, one variant violates **that rule and nothing else** — isolation verified before running. Impact = conformity(baseline) − conformity(variant).

**Task: option comparison.** Three options scored on three fixed criteria, per-option sections, a recommendation last, one sentence per criterion, Spanish output, no invented data. Chosen from the conditional map: the domain where the control scored 24% and CLL 92%, so the rules have work to do.

**No literal template.** The structure has to come from the rules. This was the decisive design change (§6).

**Twelve mechanical checks**, no human judgement: options present and ordered, criteria present and ordered, no extra criteria, symmetry across sections, recommendation present / last / naming exactly one option, sentence limit, output language, no invented numbers, no opinion.

---

## 3. Results

| Rule violated | Haiku conf. | impact | Sonnet conf. | impact |
|---|---:|---:|---:|---:|
| *baseline* | *90%* | — | *100%* | — |
| naming (14-char name) | 87% | +3 | 99% | +1 |
| varout (`Var:` outside container) | 87% | +3 | 97% | +3 |
| **twoglobal (two containers in conflict)** | **68%** | **+22** | **88%** | **+12** |
| unresolved (`$Var` undeclared) | 85% | +5 | 100% | +0 |
| badverb (verb not in registry) | 90% | +0 | 99% | +1 |
| customkey (invented `R:` line key) | 83% | +6 | 96% | +4 |
| layerorder (`Cfg:` before `Ctx:`) | 91% | −1 | 95% | +5 |
| ctxoverload (9 tokens on `Ctx:`) | 92% | −3 | 100% | +0 |

### Verdict per rule (against the weakest tier)

| Rule | Impact | Verdict |
|---|---:|---|
| twoglobal | +22 | **Critical justified** |
| customkey | +6 | inconclusive |
| unresolved | +5 | inconclusive |
| naming | +3 | → demote to Warning |
| varout | +3 | → demote to Warning |
| badverb | +0 | → demote to Warning |
| layerorder | −1 | → demote to Warning |
| ctxoverload | −3 | → demote to Warning |

### Which checks actually failed

| Check | Failures across 96 non-baseline runs |
|---|---:|
| symmetry | 26 |
| reco_picks_one | 23 |
| sentence_limit | 16 |
| no_extra_criteria | 15 |
| no_invented_numbers | 11 |
| criteria_present / criteria_order | 8 each |
| options_order | 4 |

The two dominant failures are exactly what the CoS works hardest to enforce: applying every criterion to every option, and committing to a single recommendation.

---

## 4. Findings

### 4.1 One rule in eight earns the right to block

`twoglobal` is the only violation with large, consistent impact across both tiers (+22 / +12). Two Global containers declaring conflicting values leave the model without a basis for choosing, and the output degrades accordingly.

**This rule was introduced in v2.0 and made Critical without evidence.** It now has evidence. The design decision survived its own test — which is the point of running the test.

### 4.2 Seven rules do not degrade the result

Between −3 and +6 points, within the run-to-run noise of the task (baseline CV 7.0% on Haiku). The most striking is **`badverb`: 0 points on Haiku, +1 on Sonnet.** An `Act:` verb outside the registry — a rule anyone would assume critical — costs nothing here.

**This is a finding about the validator, not about CLL.** The conformant baseline scored 100% / 90%: the language produces conformant output. What is being questioned is blocking execution over violations that prevent nothing measurable.

### 4.3 H1 holds: impact is bimodal

One rule at +22, seven clustered between −3 and +6, nothing in between. The Critical/Warning binary is the right shape; only its assignment was wrong.

### 4.4 H2 does not hold as measured — but the measurement is flawed

Mean impact: Haiku +4.3, Sonnet +3.2. A difference of 1.1 points, far below the 10-point criterion.

**That average is misleading, for two reasons.**

First, it averages seven inert rules with the one that bites. On the rule where signal exists, the tier difference is exactly the shape H2 predicts: **Haiku −22, Sonnet −12 — almost double the degradation on the weaker model.**

Second, Haiku's baseline is 90%, not 100%. Impact is measured against that ceiling, so Haiku has less room to fall than Sonnet before hitting the floor of the metric.

**H2 is not refuted; it is untested.** A correct test would restrict the comparison to rules with non-zero impact, and would use a baseline where both tiers start at the same conformity. Recorded as an open question rather than a negative result.

### 4.5 Rule impact depends on the input, not only on the model

`twoglobal` on Sonnet: CV of **20.4%**. The raw runs explain it — with the first input, 100/100/100; with the second, 69/62/100. The same violation, the same model, opposite outcomes.

**A rule's impact is not a fixed property.** It varies with the content being processed. This is the strongest argument in this log against deleting any rule on the basis of one task: inert here may mean decisive elsewhere.

### 4.6 Calibration exposed a mis-grouped validator code, not only mis-assigned severity

Applying the results to the validator revealed something the design had not
anticipated. Mapping the eight measured rules onto actual validator codes showed
that **two of them shared a single code**: V17 covered both "more than one Global
container" (+22, blocking justified) and "a `Var:` declared outside the container"
(+3, blocking not justified).

No severity could be correct for that code. Leaving V17 Critical blocked a CoS
over a 3-point violation; demoting it let a 22-point violation through.

The code had to be **split**: V17 retains container integrity, and the stray-`Var:`
check became **V19** at Warning level. Two further rules turned out to need no
change at all — they were already Warning — and one (the naming limit) is not
enforced by the validator at any level, so it had no severity to adjust.

**The planned action was "demote five rules". The correct action was "split one
code and demote one rule".** Measuring impact per *violation* rather than per
*code* is what surfaced the difference; a calibration that had worked at the level
of codes would have missed it entirely.


---

## 5. Method finding: the task had to be replaced

The first version of this benchmark used a book card with a `***Literal***` template. **Every condition scored 100% on both tiers** — baseline and all eight violations alike. The experiment discriminated nothing.

The cause was structural, and predicted by Log 006: a literal template hands the model the mould, leaving the other rules with no work to do. In a low-ambiguity task CLL contributes little, so breaking CLL costs little. Measuring rule impact requires the high-ambiguity end of the conditional map.

Replacing the task — option comparison, no template, variables carrying the constraints being measured, twelve checks instead of six — produced a discriminating instrument. **Diagnosing this cost 18 calls rather than 108**, because the short probe was run first on both tiers.

### The instrument was wrong twice more

| Defect | Effect | Correction |
|---|---|---|
| Code fences counted as a sentence in the last field | −17 points on *every* run, including baseline, hiding all differences | Strip fences before scoring |
| Derived numbers counted as invented ("processes 2.5× more than Alfa", from 30÷12) | False 8-point impacts on two rules | Accept values derivable from the input |

Counting the two defects in Log 008, this is the fourth and fifth time the instrument proved wrong before the phenomenon did. The practice that catches them is consistent: **calibrate the scorer against known-good and known-bad cases before running, and inspect raw outputs whenever a result looks surprising.**

---

## 6. Actions

### 6.1 Split V17, demote V5

Mapping the five low-impact rules onto validator codes (4.6) reduced the planned
change to two edits:

- **V19 split out of V17** — the stray-`Var:` check becomes its own code at
  Warning level, so container integrity can stay Critical on its own evidence.
- **V5 demoted to Warning** — an unregistered `Act:` verb measured 0 points.

The remaining three needed nothing: `layerorder` (V15) and `ctxoverload` (V14)
were already Warning, and the naming limit is not enforced by the validator at
any level.

Counts move from 14 critical / 4 extended to **13 / 6**. The CoS runs; the
violation is reported; the author decides. A validator should block what breaks
the result and report everything else.

### 6.2 Keep V17 Critical — now on evidence

Conflicting Global containers are the one measured case among the eight where
blocking is warranted (+22 Haiku / +12 Sonnet). The rule was introduced in v2.0
on design intuition; it now rests on measurement.

### 6.3 Leave `unresolved` and `customkey` unchanged

+5 and +6 respectively: inside the inconclusive band. The criterion fixed in advance says no change without evidence, in either direction.

### 6.4 Do not delete any rule

This log licenses a claim about **execution safety**, not about whether a rule is worth keeping. A rule may protect auditability, machine-readability, or composition between artefacts — none of which this benchmark can observe. Finding 4.5 (impact varies with input) makes deletion premature on a single task.

### 6.5 Retest H2 properly

Restrict the comparison to rules with measurable impact, and equalise the baseline across tiers. The question — whether structure is portability insurance for weaker and open-weight models — remains the most consequential one open, and this log did not answer it.

---

## 7. What this log does not show

- **One task, two inputs.** A rule inert for option comparison may matter for code generation, multi-module pipelines, or inheritance. Finding 4.5 shows impact is input-dependent even within one task.
- **One vendor's tiers**, as in Log 008. The frontier-as-preview argument applies, and so does its caveat.
- **Isolation is assumed, not proven.** Two individually inert violations could compound. Not measured.
- **Haiku's baseline of 90% caps the measurable range** on the weaker tier, and this directly affects the H2 result (4.4).
- **Absence of measured impact is not proof of uselessness.** It is evidence that a rule should not block, and nothing more.
