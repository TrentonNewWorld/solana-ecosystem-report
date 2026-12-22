# Solana Ecosystem Report

_Generated 2026-12-22T15:19:08Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-22T15:19:08Z` |
| Sources healthy | 7 of 8 |
| Collection time | 10.96s |
| Snapshots in history | 813 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **1,991 non-vote TPS** (1,991 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.218s**.
- **640 active validators** (48 delinquent, holding 0.058% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.52** (-0.18% over 24h), market cap $34.28B.
- **DeFi TVL $3.93B** (+0.70% 7d, -15.44% 30d), against $12.40B of stablecoins settled on Solana.
- **$956.14M of DEX volume in 24h** across 160 protocols, generating $5.64M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent validators | 48 | 14 +/- 7.413 (median of last 812) | Delinquent validators is 48, 4.6 robust standard deviations above its recent median of 14 (+242.9%). |
| 🟠 warning | SOL price | 57.52 | $102 +/- $12 (median of last 805) | SOL price is $58, 3.8 robust standard deviations below its recent median of $102 (-43.6%). |
| 🟠 warning | DeFi TVL | 3926612176 | $5,843,401,980 +/- $604,596,240 (median of last 811) | DeFi TVL is $3,926,612,176, 3.2 robust standard deviations below its recent median of $5,843,401,980 (-32.8%). |
| 🟠 warning | Stablecoin supply | 12404748096.12 | $15,608,704,244 +/- $844,279,731 (median of last 812) | Stablecoin supply is $12,404,748,096, 3.8 robust standard deviations below its recent median of $15,608,704,244 (-20.5%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1121 (86.85% complete) |
| Slot | 375,183 of 432,000 in epoch |
| Absolute slot | 484,647,183 |
| Block height | 462,648,522 |
| Lifetime transactions | 572,321,560,791 |
| TPS (now / mean / peak) | 2,167 / 1,991 / 2,961 |
| True TPS, non-vote (now / mean) | 2,167 / 1,991 |
| Slot time (mean / worst) | 0.218s / 0.225s |

Epoch 1121 has **56,817 slots remaining**, about **3h 26m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 640 / 48 (6.98% delinquent) |
| Total stake | 413,632,237 SOL |
| Delinquent stake | 238,672 SOL (0.058%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.04% / 25.21% |
| Commission (mean / median) | 13.83% / 5.0% |
| Zero-commission validators | 205 |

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
| `odc2aCE7yWTcV8ApP1cHmVqQZTkLNduqaYyKE1XhpE3` | 86,374 | 484,641,013 |
| `1oH9rfyrbKoP7ucJ1Zr2HLHmDU8N6G1G6dEuruFsSqy` | 68,498 | 483,407,999 |
| `SyNdica7qx3njeVKNgXvV7KC1NjPYNS4fyb3NxgevLH` | 30,174 | 483,407,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,066 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,561 | 481,068,629 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,785 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,259 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,558 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.52 | -0.18% 24h ↓ |
| Market cap | $34.28B | |
| Spot volume 24h | $2.08B | |
| DeFi TVL | $3.93B | -2.41% 1d / +0.70% 7d / -15.44% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.40B | |
| Stablecoin supply (all pegs) | $12.51B | |
| DEX volume 24h | $956.14M | +11.12% 1d |
| DEX volume 7d / 30d | $6.99B / $36.94B | |
| Fees + app revenue 24h | $5.64M | +8.03% 1d |
| Circulating supply | 595,967,911 SOL (93.17% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $138.59M | 14.49% |
| Raydium AMM | $121.90M | 12.75% |
| PumpSwap | $109.62M | 11.46% |
| BisonFi | $102.19M | 10.69% |
| Meteora DLMM | $89.33M | 9.34% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-22T15:19:08Z | Change |
|---|---|---|---|
| SOL price | $107 | $58 | -46.46% |
| DeFi TVL | $5.94B | $3.93B | -33.95% |
| Stablecoin supply | $15.97B | $12.40B | -22.34% |
| DEX volume 24h | $3.63B | $956.14M | -73.67% |
| Mean TPS | 3,288 | 1,991 | -39.43% |
| Active validators | 689 | 640 | -7.11% |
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
