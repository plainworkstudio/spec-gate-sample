# spec-gate — static sample of synthetic specs and outputs

This repository is a **static sample only**. It contains synthetic OpenAPI specs
and example reports that were generated locally, so you can see what the output
looks like before deciding anything. Nothing here runs: there is no CLI, no
library, no GitHub Action and no test suite in this repository.

The full toolkit is at https://payhip.com/b/Qgn78

## What is in this sample

| File | What it shows |
| --- | --- |
| `fixtures/v1.0.json`, `fixtures/v1.0.yaml` | A synthetic baseline OpenAPI 3.0 spec (JSON and YAML). |
| `fixtures/v1.1.json`, `fixtures/v1.1.yaml` | A synthetic head spec with deliberate breaking and additive changes. |
| `fixtures/waivers.json` | A synthetic waiver file: one valid approval and one expired approval. |
| `demo_sample/sample_breaking.md` | Example PASS report: every breaking change is waived. |
| `demo_sample/sample_report.json` | The machine-readable version of that report. |
| `demo_sample/sample_breaking_unwaived.md` | Example FAIL report: approvals missing or expired. |
| `demo_sample/DEMO.md` | Index of the sample files and how they were produced. |
| `demo_sample/workflow.yml` | A minimal workflow file showing how a gate would be called. |

## Provenance and limits

The specs, waivers and reports are **synthetic**. They contain no real customer,
partner or employee data, and they are not a real API contract or approval
record. The reports were produced locally by a deterministic, offline process:
the same inputs always produce the same bytes, and no network calls were made.

This sample is a contract-diff and governance illustration, not a validator,
certification, security audit or legal advice. A breaking-change report is not
a guarantee that an API migration is safe; all output requires human review.

Questions? Contact Plainwork Studio.
