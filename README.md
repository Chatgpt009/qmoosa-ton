# TON — QMoosa PQC Project Collection (`qmoosa-ton`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **TON** (`ton`)
- **Ecosystem / VM:** Sharded L1 · `TVM`
- **Primary Wallets:** Tonkeeper / MyTonWallet
- **PQC Migration Note:** Programmable wallet contracts support PQC upgrades
- **Total Unique Projects in this Repo:** **2,500** (omniverse: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-ton/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **TON**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 28 | `ZEN` | Zenith Prime | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 68 | `HEL` | Helios Prime | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 108 | `GEN` | Genesis Prime | `omniverse` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 148 | `OMNI` | Omniverse Alpha | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 188 | `PARA` | Paradox Alpha | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 228 | `QGJD` | Solstice Alpha | `omniverse` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 268 | `XJYB` | Vector Alpha | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 308 | `ENMZ` | Chronos Beta | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 348 | `LRBX` | Quantum Beta | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 388 | `SUQV` | Apex Beta | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 428 | `ZYFT` | Monolith Beta | `omniverse` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 468 | `HBUR` | Singularity Gamma | `omniverse` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 508 | `OFJP` | Pulsar Gamma | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 548 | `VIYN` | Cosmos Gamma | `omniverse` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 588 | `CMNL` | Multiverse Delta | `omniverse` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
