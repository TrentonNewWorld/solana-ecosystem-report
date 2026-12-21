# Solana Ecosystem Report

_Generated 2026-12-21T18:53:18Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-21T18:53:18Z` |
| Sources healthy | 8 of 8 |
| Collection time | 8.52s |
| Snapshots in history | 808 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,952 non-vote TPS** (1,952 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **641 active validators** (47 delinquent, holding 0.037% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.27** (-5.13% over 24h), market cap $34.13B.
- **DeFi TVL $3.97B** (-1.04% 7d, -13.77% 30d), against $12.45B of stablecoins settled on Solana.
- **$860.48M of DEX volume in 24h** across 159 protocols, generating $5.22M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 47 | 14 +/- 7.413 (median of last 807) | Delinquent validators is 47, 4.5 robust standard deviations above its recent median of 14 (+235.7%). |
| 🟠 warning | SOL price | 57.27 | $102 +/- $12 (median of last 800) | SOL price is $57, 3.8 robust standard deviations below its recent median of $102 (-43.9%). |
| 🟠 warning | DeFi TVL | 3965114657 | $5,846,358,484 +/- $600,097,555 (median of last 806) | DeFi TVL is $3,965,114,657, 3.1 robust standard deviations below its recent median of $5,846,358,484 (-32.2%). |
| 🟠 warning | Stablecoin supply | 12451185027.7 | $15,614,224,001 +/- $834,815,100 (median of last 807) | Stablecoin supply is $12,451,185,028, 3.8 robust standard deviations below its recent median of $15,614,224,001 (-20.3%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1121 (8.22% complete) |
| Slot | 35,526 of 432,000 in epoch |
| Absolute slot | 484,307,526 |
| Block height | 462,308,982 |
| Lifetime transactions | 572,196,586,800 |
| TPS (now / mean / peak) | 2,086 / 1,952 / 2,558 |
| True TPS, non-vote (now / mean) | 2,086 / 1,952 |
| Slot time (mean / worst) | 0.217s / 0.221s |

Epoch 1121 has **396,474 slots remaining**, about **23h 53m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 641 / 47 (6.83% delinquent) |
| Total stake | 413,632,237 SOL |
| Delinquent stake | 152,298 SOL (0.037%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.04% / 25.21% |
| Commission (mean / median) | 13.66% / 5% |
| Zero-commission validators | 206 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,705,804 | 4.039% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,293,659 | 3.939% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,068,164 | 2.676% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,432,151 | 2.522% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,988,496 | 2.415% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,239,145 | 2.234% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,932,400 | 2.160% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,104,879 | 1.959% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,939,401 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,563,335 | 1.587% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `1oH9rfyrbKoP7ucJ1Zr2HLHmDU8N6G1G6dEuruFsSqy` | 68,498 | 483,407,999 |
| `SyNdica7qx3njeVKNgXvV7KC1NjPYNS4fyb3NxgevLH` | 30,174 | 483,407,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,066 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,561 | 481,068,629 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,785 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,259 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,558 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.27 | -5.13% 24h ↓ |
| Market cap | $34.13B | |
| Spot volume 24h | $1.75B | |
| DeFi TVL | $3.97B | -2.45% 1d / -1.04% 7d / -13.77% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.45B | |
| Stablecoin supply (all pegs) | $12.56B | |
| DEX volume 24h | $860.48M | +0.62% 1d |
| DEX volume 7d / 30d | $7.02B / $37.34B | |
| Fees + app revenue 24h | $5.22M | +4.49% 1d |
| Circulating supply | 595,968,252 SOL (93.17% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Raydium AMM | $133.90M | 15.56% |
| PumpSwap | $130.26M | 15.14% |
| Orca DEX | $129.55M | 15.06% |
| BisonFi | $102.77M | 11.94% |
| Meteora DLMM | $73.64M | 8.56% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-676 | [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) | 2026-12-21 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-21 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) _(draft)_ | 2026-12-21 |
| SIMD-782 | [SIMD-0782: Q-Day Cutover and Two-Stage Recovery Verify](https://github.com/solana-foundation/solana-improvement-documents/pull/782) | 2026-12-21 |
| SIMD-772 | [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) | 2026-12-21 |
| SIMD-788 | [SIMD-0788: SHAKE256 Syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/788) | 2026-12-21 |
| SIMD-781 | [SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) | 2026-12-20 |
| SIMD-784 | [SIMD-0784: Increase TxV1/TxV2 Size Limit to 12288 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/784) | 2026-12-20 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v4.5.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | Release v4.5.1 | 2026-12-16 |
| [`v4.5.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | Release v4.5.0 | 2026-12-08 |
| [`v5.0.0-alpha.2`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | Release v5.0.0-alpha.2 | 2026-12-08 |
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |
| [`v4.4.2`](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | Release v4.4.2 | 2026-11-27 |
| [`v4.5.0-rc.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | Release v4.5.0-rc.0 | 2026-11-25 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-21T18:53:18Z | Change |
|---|---|---|---|
| SOL price | $107 | $57 | -46.70% |
| DeFi TVL | $5.94B | $3.97B | -33.30% |
| Stablecoin supply | $15.97B | $12.45B | -22.05% |
| DEX volume 24h | $3.63B | $860.48M | -76.31% |
| Mean TPS | 3,288 | 1,952 | -40.62% |
| Active validators | 689 | 641 | -6.97% |
| Nakamoto coefficient | 18 | 18 | +0.00% |

## Data sources

| Source | Used for | Key required |
|---|---|---|
| `https://api.mainnet-beta.solana.com` (Solana JSON-RPC) | epoch, slots, TPS, slot time, supply, validator set | no |
| CoinGecko public API | SOL price, market cap, spot volume | no |
| DeFiLlama | DeFi TVL (90d series), DEX volume, chain fees | no |
| DeFiLlama stablecoins | stablecoin supply settled on Solana, by peg | no |
| GitHub public API | open SIMD proposals, Agave validator client releases | no |

Every request is a plain HTTPS GET/POST from `urllib` in the Python standard library. There are no API keys, no accounts and no third-party packages, so the pipeline runs on a bare `python:3-slim` image or a GitHub Actions runner with no setup step.

---

Report and dashboard regenerated automatically by [`solreport`](README.md). Snapshot history: `data/history.jsonl`.
