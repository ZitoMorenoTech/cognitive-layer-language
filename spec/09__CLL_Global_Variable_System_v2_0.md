# CLL — Global Variable System (GVS) v2.0
**Cognitive Layer Language — Declared, Reusable Values**

> Normative values: this corpus (single source of truth); `cll_norms.json` planned.

**Version note (v1.2 → v2.0):** major release. Global variables are now declared
**inside an explicit `***Global***` container** (Grammar v2.0, §5.8). This is the
not-backward-compatible change that makes v2.0 a major version.

**Revision note (2026-09, Logs 008 and 009):** two sections were corrected by
measurement. §2a no longer claims a capability floor for natural-mode extraction
(Log 008 measured it as equivalent across model tiers). §4 splits the former
single container rule into V17 (Critical) and V19 (Warning), after Log 009
measured their impacts as 22 and 3 points respectively. The mechanism itself is
unchanged.

**Changes vs v1.2:**
- Declaration moved into the `***Global***` container (§2). The positional
  `# GLOBAL` comment convention is retired — the container is what the parser
  reads, and it may sit anywhere in the CoS.
- **Two authoring modes** formalized (§2a): **formal** (`Var:` lines) and
  **natural** (free text resolved to `Var:` by the executing model).
- V17 re-purposed from a positional Warning to a container-integrity Critical
  check (§4).

## 1. Purpose

The Global Variable System (GVS) lets a CoS declare a value once and reuse it
across modules, avoiding repetition and keeping shared constants (ticker
lists, thresholds, config) in a single place.

## 2. Declaration

All global variables are declared inside the `***Global***` container:

```bnf
<GlobalBlock> ::= "***Global***" <Newline> <GlobalBody> <Newline> "***End Global***"
<VarLine>     ::= "Var:" <SP> <VarName> <SP> "=" <SP> <VarValue>
<VarName>     ::= <Alpha> <AlphaNum>*
<VarValue>    ::= <StringToken> | <Number> | <FlagToken>
```

Rules:
- `VarName` is PascalCase, 2–12 characters.
- Values: quoted strings, comma-separated lists (inside a quoted string), or numbers.
- Declared **inside the `***Global***` block**, which may appear anywhere in the
  CoS but MUST precede execution (resolution happens before any module runs).
- **At most one `***Global***` block per CoS.**
- **Read-only** after declaration.

Formal example:

```cll
***Global***
Var: Pure = "CRWD,PANW,FTNT,ZS"
Var: Hybrid = "MSFT,CSCO,IBM"
Var: ARRThr = 20
***End Global***
```

## 2a. Authoring Modes (New in v2.0)

The container body accepts two modes with one syntax:

- **Formal mode** — the body is `Var:` lines, written directly. Intended for
  super-users fluent in CLL. Validated by the grammar as-is.
- **Natural mode** — the body is free natural-language text describing the
  intended values. The **executing model** resolves it to canonical `Var:` lines
  before the modules run (resolution contract in the Compiler spec). This is the
  on-ramp for users who should not have to learn CLL syntax: they state *what*
  they want; the system produces the `Var:` form.

Natural example (resolves to the three `Var:` lines above):

```cll
***Global***
El portafolio puro son CRWD, PANW, FTNT y ZS.
El hibrido son MSFT, CSCO, IBM.
El umbral minimo de ARR es 20%.
***End Global***
```

**Both modes produce the same internal `Var:` set.** After resolution, V8
verifies that every `$VarName` reference resolves.

**Mode selection (measured, Log 008).** Natural-mode extraction of *values* was
equivalent across all model tiers measured (100% correct, 0% silent failure), so
extraction accuracy is not the criterion for choosing between modes.

- **Formal mode** is preferred for reproducibility and auditability: the `Var:`
  lines are fixed in the artefact and require no resolution step, so the CoS
  behaves identically regardless of which model executes it.
- **Natural mode** is the on-ramp for authors who do not write CLL. It is
  reliable for values stated directly. Where values are embedded in extended
  narrative prose, smaller models may over-extract (creating variables for
  context that is not a value); prefer a larger model or review the result.

Independently of mode, variable names emitted by a model may exceed the 2–12
character convention. This affects readability, not the value carried, and is
addressed by normalisation in the resolution step rather than by model choice.
See doc 05 §3.4.

## 3. Reference

```bnf
<VarRefToken> ::= "$" <VarName>
```

Rules:
- Referenced only inside `Ctx:` or `Cfg:` lines.
- Resolved before block execution.
- Not nestable (`$($x)` is invalid).
- References never compress in Compact Mode (`$Pure` stays `$Pure`).

Example:

```cll
Ctx: D-Data Tickers:$Pure Threshold:$ARRThr
```

## 4. Resolution & Validation

- **V8** (Critical): every `$VarName` reference MUST resolve to a `Var` declared
  inside the `***Global***` block. An unresolved reference is INVALID.
- **V17** (Critical): container integrity — at most one `***Global***` block per
  CoS, with balanced markers and no nesting. A second container is INVALID.
  *Measured impact: 22 points (Log 009).* Two containers declaring conflicting
  values leave the model with no basis for choosing, and the output degrades
  accordingly — the one case among those tested where blocking is warranted.
- **V19** (Warning, new in this revision): every global `Var:` declaration SHOULD
  appear inside the container. A `Var:` outside it is reported but does not block:
  *measured impact 3 points*, because the declaration remains visible to the model
  and the value still resolves. Split from V17, where it had been grouped with the
  22-point violation above — no single severity could be correct for both.
- Resolution collects all `Var` declarations from the container (resolving
  natural-mode text first), then scans `Ctx`/`Cfg` lines for `$` references.
- A `Var` declared but never referenced is permitted (no error).

The container remains the canonical home for globals. V19 is a Warning because
the impact benchmark measures effect on the result, and placement outside the
container does not change it — not because placement is arbitrary. It still
protects readability and composition between artefacts, which that benchmark
cannot observe.

## 5. Relationship to the Dictionary

The GVS mechanism (the `Var:` line key, the `***Global***` container, and `$`
references) is independent of the lexicon. The Canonical Dictionary entry
`Variable | Vr` (#51) exists so a Validation/Reasoning token can *refer to* the
concept of a variable in a block goal (e.g. `Int: A-Analys Variable`); it is not
required to declare or reference a variable — that is done purely with the
`***Global***` container, `Var:`, and `$Name`.

## 6. Style

- Names descriptive but concise: `Pure`, `Hybrid`, `ARRThr` (not `T`, not `MyVeryLongVariableName`).
- Extract to a `Var` when a value appears in 2+ modules (Style Guide §2.8).
- Keep the `***Global***` container as a single, self-contained section; an
  optional `# GLOBAL` comment above it is a fine human label.

## 7. Full Example (fragment)

```text
# META
Ver: 2.0 Dom:CyberSec Auth:Zito Date:2026-09

# GLOBAL
***Global***
Var: Pure = "CRWD,PANW,FTNT,ZS"
Var: ARRThr = 20
***End Global***

# MODULE 1
Int: A-Analys Growth
Ctx: D-Data Targets:$Pure Threshold:$ARRThr
Cfg: C-Konfig Domain:CyberSec
Act: X-Exec Evaluate
Out-Lang: Natural
```

## 8. Implementation Status

The `***Global***` container, both authoring modes, and the V17/V19 split are
implemented in the reference runtime and verified against the regression suite.
The Kernel Conformance Gap recorded for this feature in earlier revisions is
closed.

Remaining gap items for the GVS are documented in doc 05: the runtime does not
yet normalise variable names that exceed the 2–12 character convention (§2a), and
natural-mode resolution has been measured on one vendor's model tiers only.

---
*End of CLL Global Variable System v2.0*
