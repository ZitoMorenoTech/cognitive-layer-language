# CLL Civil Protection

CoS (Cognitive Operating System) prompts written in CLL that turn citizen reports into structured JSON records.

| Skill | What it does |
|---|---|
| `earthquake-citizen-report` | Earthquake report with damage, hazards, trapped people and missing persons |
| `drone-sighting-record` | Witness account of a drone sighting |

## How to test

1. Copy the `.md` file of a skill and use it as the prompt (system prompt if your tool allows it).
2. Paste one file from `inputs/` as the message.
3. Compare the result with the file of the same name in `expected/`.

## About the expected outputs

They are reference outputs, not exact answers. Text fields can be worded differently.
What must match:

- Valid JSON, with the same keys in the same order
- `null` where the input gives no data
- Integer fields: only exact numbers, otherwise `null`
- Each piece of information in the right field (for example, beliefs and what other people said go in `unverified_info`, not in the observed fields)

## Tested with

| Skill | Version | Model | Structure |
|---|---|---|---|
| earthquake-citizen-report | v3 | Gemini Flash Lite (medium) | 3/3 |
| drone-sighting-record | v4 | Gemini Flash Lite (medium) | 2/2 |

Results from other models are welcome.
