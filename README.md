# CLL Specification — Corpus v3.0

The normative definition of the Cognitive Layer Language. **This corpus is the single source of truth**: where a document here and any other material disagree, this corpus wins.

New to CLL? Read [`00__CLL_Overview_and_Reading_Guide_v3_0.md`](./00__CLL_Overview_and_Reading_Guide_v3_0.md) first.

---

## Documents

| # | Document | Read it when you want to… |
|---|---|---|
| 00 | [Overview & Reading Guide](./00__CLL_Overview_and_Reading_Guide_v3_0.md) | get the whole picture fast |
| 01 | [Core Architecture](./01__CLL_Core_Architecture_v3_0.md) | understand the concepts and the five layers |
| 02 | [SPEC](./02__CLL-SPEC-v3_0.md) | know the exact rules and the validation schema |
| 03 | [Grammar](./03__CLL-Grammar-v3_0.md) | know the precise syntax (BNF) |
| 04 | [Style Guide](./04__CLL-Style-Guide-v3_0.md) | write clean CLL and good source rules |
| 05 | [Model Compatibility Note](./05__CLL_Model_Compatibility_Note_v3_0.md) | see what is measured, on what, and what is not |
| 06 | [Literal Preservation Spec](./06__CLL_Literal_Preservation_Spec_v3_0.md) | keep content verbatim (templates, code) |
| 07 | [Action Verb Registry](./07__CLL_Action_Verb_Registry_v3_0.md) | see which verbs go in an `Action:` line |
| 08 | [CoS Container & Inheritance](./08__CLL_CoS_Container_and_Inheritance_v3_0.md) | package blocks into a CoS |
| 09 | [Global Variable System](./09__CLL_Global_Variable_System_v3_0.md) | declare and reuse values in the `***Global***` container |
| A | [Annex A — Legacy Vocabulary](./A__CLL_Legacy_Vocabulary_v2.md) | see the v1–v2 roots, prefixes and Compact Mode (non-normative) |

**Shortest path to writing CLL:** 00 → 04 → 07. Add 09 and 06 when you need them; reach for 02 and 03 when you need the letter of the law.

---

## What changed in v3.0

CLL is now written in **plain English**. The five layers are spelled out — `Intention`, `Context`, `Configuration`, `Action`, `Output` — and their content is ordinary words in short phrases. What stays is the structure: the five-layer block, the `***Global***` and `***Literal***` containers, and the validator.

What left the language: category prefixes (`A-`, `D-`, …), the dictionary of roots, the compression algorithm and Compact Mode. They are kept in Annex A as a record of how the design was reached. What the five source languages contributed survives as four writing principles in the Style Guide (precision, simplicity, balance, regularity).

This is a breaking change: a v2 CoS must be migrated (SPEC §10).

**Why.** Rule-by-rule measurement (Log 009) found that vocabulary-level violations cost close to nothing while a structural contradiction cost the most, and a side-by-side run of one CoS in both forms gave near-equal output. That evidence is real and it is narrow — one task and one model for the side-by-side run. The Model Compatibility Note (doc 05 §4) lists what remains to be measured.

---

## Two things to know before reading

**On claims.** CLL's efficiency claim is *convergence efficiency* — fewer iterations to reach a standardized, acceptable output — measured per model and per provider. Flat token-reduction percentages are prohibited without per-tokenizer measurement (SPEC §8). The benefit is conditional on the task: structure helps most where the shape of the output is open, and adds little where the input already fixes it.

**On the corpus and the runtime.** These documents are the specification. The runtime that compiles and validates CLL is a separate build maintained in a private repository, and at the time of this release it implements the v2 form. Doc 05 §6 records the difference.
