# iop2-meta-research-2026-11-29

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Two meta-generations work; the third changes nothing. The plateau is the result.

| | |
|---|---|
| OMEGA seal | OMEGA-000000931 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-29T14:22:36Z |
| Merkle root | `d58080e678da227800f3118c3a4608f513f6f27c780e9c6c711d1280c031a2e8` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **RSI1_RSI2_CUMULATIVE_META_SUPPORTED_RSI3_PLATEAU** |
| Files | 35 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/iop2-meta-research-2026-11-29/`.

## Contents

- `IOP2_ENGINE_FREEZE.json`
- `IOP2_FINAL_REPORT.md`
- `IOP2_LIMITATIONS.md`
- `IOP2_PREREGISTRATION.json`
- `IOP2_PREREGISTRATION_AMENDMENT_A1.json`
- `IOP2_PUBKEY.pem`
- `IOP2_REGISTRY_PUBKEY.json`
- `IOP2_RUN_REPORT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.revealed.json`
- `collective_salt1.json`
- `collective_salt2.json`
- `meta_salt1_cost_g0.json`
- `meta_salt1_cost_g1.json`
- `meta_salt1_cost_g2.json`
- `meta_salt1_greedy_g0.json`
- `meta_salt1_greedy_g1.json`
- `meta_salt1_greedy_g2.json`
- `meta_salt2_cost_g0.json`
- `meta_salt2_cost_g1.json`
- `meta_salt2_cost_g2.json`
- `meta_salt2_greedy_g0.json`
- `meta_salt2_greedy_g1.json`
- `meta_salt2_greedy_g2.json`
- `registry_salt1_cost.json`
- `registry_salt1_greedy.json`
- `registry_salt2_cost.json`
- `registry_salt2_greedy.json`
- `sealed_salt1_cost.json`
- `sealed_salt1_greedy.json`
- `sealed_salt2_cost.json`
- `sealed_salt2_greedy.json`
- `verify_iop2_offline.py`
