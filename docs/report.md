# Solana Ecosystem Report

_Generated 2026-12-10T09:30:31Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-10T09:30:31Z` |
| Sources healthy | 7 of 8 |
| Collection time | 10.42s |
| Snapshots in history | 753 |
| Anomalies flagged | 5 (1 critical) |

## At a glance

- The network is processing **1,515 non-vote TPS** (1,515 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **635 active validators** (40 delinquent, holding 0.304% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.61** (-0.96% over 24h), market cap $35.40B.
- **DeFi TVL $4.20B** (-9.88% 7d, -17.66% 30d), against $13.04B of stablecoins settled on Solana.
- **$1.24B of DEX volume in 24h** across 154 protocols, generating $6.18M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent stake | 0.304 | 0.039% +/- 0.044% (median of last 752) | Delinquent stake is 0.304%, 6.0 robust standard deviations above its recent median of 0.039% (+679.5%). |
| 🟠 warning | Delinquent validators | 40 | 14 +/- 7.413 (median of last 752) | Delinquent validators is 40, 3.5 robust standard deviations above its recent median of 14 (+185.7%). |
| 🟠 warning | SOL price | 59.61 | $103 +/- $10 (median of last 745) | SOL price is $60, 4.2 robust standard deviations below its recent median of $103 (-41.9%). |
| 🟠 warning | DeFi TVL | 4204612198 | $5,869,543,483 +/- $504,493,798 (median of last 751) | DeFi TVL is $4,204,612,198, 3.3 robust standard deviations below its recent median of $5,869,543,483 (-28.4%). |
| 🟠 warning | Stablecoin supply | 13040787237.24 | $15,681,569,230 +/- $743,024,969 (median of last 752) | Stablecoin supply is $13,040,787,237, 3.6 robust standard deviations below its recent median of $15,681,569,230 (-16.8%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1110 (53.19% complete) |
| Slot | 229,772 of 432,000 in epoch |
| Absolute slot | 479,749,772 |
| Block height | 457,757,698 |
| Lifetime transactions | 570,561,371,340 |
| TPS (now / mean / peak) | 1,378 / 1,515 / 2,269 |
| True TPS, non-vote (now / mean) | 1,378 / 1,515 |
| Slot time (mean / worst) | 0.214s / 0.221s |

Epoch 1110 has **202,228 slots remaining**, about **12h 1m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 635 / 40 (5.93% delinquent) |
| Total stake | 413,706,092 SOL |
| Delinquent stake | 1,257,276 SOL (0.304%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.95% / 25.03% |
| Commission (mean / median) | 13.58% / 5% |
| Zero-commission validators | 206 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,329,808 | 3.947% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,203,185 | 3.917% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,479,220 | 2.775% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,197,784 | 2.465% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,103,111 | 2.442% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,931,992 | 2.159% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,901,117 | 2.152% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,947,829 | 1.921% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 7,006,837 | 1.694% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,438,151 | 1.556% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `A5ed2x2wEuHW8KsuhbSaTFU4CYT3WgHfQcwyQXz5SdDw` | 1,037,779 | 479,746,135 |
| `STBRgoYTmMwukhcBVjGpg3A4R9HBsrWo82wJgiBukaW` | 132,304 | 479,705,652 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 37,329 | 479,290,266 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,154 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 11,505 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,533 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.61 | -0.96% 24h ↓ |
| Market cap | $35.40B | |
| Spot volume 24h | $3.99B | |
| DeFi TVL | $4.20B | +1.42% 1d / -9.88% 7d / -17.66% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $13.04B | |
| Stablecoin supply (all pegs) | $13.14B | |
| DEX volume 24h | $1.24B | +20.05% 1d |
| DEX volume 7d / 30d | $11.54B / $43.82B | |
| Fees + app revenue 24h | $6.18M | +7.72% 1d |
| Circulating supply | 593,920,876 SOL (92.94% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $243.21M | 19.54% |
| PumpSwap | $188.94M | 15.18% |
| Raydium AMM | $176.70M | 14.19% |
| Meteora DLMM | $140.87M | 11.32% |
| BisonFi | $119.30M | 9.58% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-10T09:30:31Z | Change |
|---|---|---|---|
| SOL price | $107 | $60 | -44.52% |
| DeFi TVL | $5.94B | $4.20B | -29.27% |
| Stablecoin supply | $15.97B | $13.04B | -18.36% |
| DEX volume 24h | $3.63B | $1.24B | -65.72% |
| Mean TPS | 3,288 | 1,515 | -53.93% |
| Active validators | 689 | 635 | -7.84% |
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
