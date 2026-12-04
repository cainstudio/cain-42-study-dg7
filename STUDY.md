# dg7-decision-grade-2026-11-30

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Decision-grade stopping: most of the true improvements from less than half the budget.

| | |
|---|---|
| OMEGA seal | OMEGA-000001029 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-30T16:00:26Z |
| Merkle root | `277d2c02257e267c8e4d6c7dde5184bea2f1d15fb3f23884059367f4266e0b57` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **DECISION_GRADE_DISCOVERY_SUPPORTED** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/dg7-decision-grade-2026-11-30/`.

## Contents

- `DG7_ENGINE_FREEZE.json`
- `DG7_PREREGISTRATION.json`
- `DG7_ROWS.json`
- `DG7_RUN_REPORT.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `SALTS.revealed.json`
- `VERIFICATION_RESULTS.json`
- `verify_dg7_offline.py`
