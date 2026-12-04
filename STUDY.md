# e298-index-v5-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000258 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T16:37:43Z |
| Merkle root | `3d41b2b3bf7537dd43a25053f9f54981c19a89764c7b453ea173e9a2b31988da` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e298-index-v5-2026-11-25/`.

## Contents

- `E298_CANONICAL_EVIDENCE_INDEX.json`
- `E298_FINAL_REPORT.md`
- `E298_LIMITATIONS.md`
- `E298_MANIFEST.json`
- `E298_NEXT_PLAN.md`
- `E298_REVIEWER_INVITATION.md`
- `E298_REVIEWER_REGISTRY.json`
- `E298_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e298_offline.py`
