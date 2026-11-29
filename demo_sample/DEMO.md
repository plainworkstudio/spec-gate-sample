# spec-gate demo (synthetic fixtures)

This folder shows the two report states produced by the bundled fixtures, plus a minimal workflow file.

| File | What it shows |
| --- | --- |
| `workflow.yml` | Copy to `.github/workflows/spec-gate.yml`; uses the composite action at the repo root against the fixture specs. |
| `sample_breaking.md` / `sample_report.json` | PASS state: `fixtures/waivers_all.json` approves all 14 breaking changes, so every one appears as `WAIVED`. |
| `sample_breaking_unwaived.md` / `sample_report_unwaived.json` | FAIL state: `fixtures/waivers.json` approves one change and contains one expired approval, leaving 13 unwaived breaks. With `--fail-on-breaking`, the CLI exits 1. |

Reproduce locally from the package root:

```bash
python -m spec_gate diff \
  --baseline fixtures/v1.0.json \
  --head fixtures/v1.1.json \
  --waivers fixtures/waivers_all.json \
  --out-md demo_sample/sample_breaking.md \
  --out-json demo_sample/sample_report.json

python -m spec_gate diff \
  --baseline fixtures/v1.0.json \
  --head fixtures/v1.1.json \
  --waivers fixtures/waivers.json \
  --out-md demo_sample/sample_breaking_unwaived.md \
  --out-json demo_sample/sample_report_unwaived.json \
  --fail-on-breaking   # exits 1
```

All fixtures are synthetic; no real API contract or approval record is included.
