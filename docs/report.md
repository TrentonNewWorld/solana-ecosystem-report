# Solana Ecosystem Report

_Generated 2026-12-27T17:30:47Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-27T17:30:47Z` |
| Sources healthy | 7 of 8 |
| Collection time | 9.77s |
| Snapshots in history | 848 |
| Anomalies flagged | 3 (0 critical) |

## At a glance

- The network is processing **2,062 non-vote TPS** (2,062 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **638 active validators** (53 delinquent, holding 0.057% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $60.53** (+0.58% over 24h), market cap $36.12B.
- **DeFi TVL $4.09B** (+0.75% 7d, -12.41% 30d), against $12.21B of stablecoins settled on Solana.
- **$908.11M of DEX volume in 24h** across 161 protocols, generating $5.33M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 53 | 15 +/- 8.895 (median of last 847) | Delinquent validators is 53, 4.3 robust standard deviations above its recent median of 15 (+253.3%). |
| 🟠 warning | SOL price | 60.53 | $102 +/- $13 (median of last 840) | SOL price is $61, 3.2 robust standard deviations below its recent median of $102 (-40.5%). |
| 🟠 warning | Stablecoin supply | 12213377339.64 | $15,570,091,455 +/- $956,371,870 (median of last 847) | Stablecoin supply is $12,213,377,340, 3.5 robust standard deviations below its recent median of $15,570,091,455 (-21.6%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1126 (57.60% complete) |
| Slot | 248,821 of 432,000 in epoch |
| Absolute slot | 486,680,821 |
| Block height | 464,680,079 |
| Lifetime transactions | 573,089,118,994 |
| TPS (now / mean / peak) | 2,075 / 2,062 / 2,684 |
| True TPS, non-vote (now / mean) | 2,075 / 2,062 |
| Slot time (mean / worst) | 0.217s / 0.222s |

Epoch 1126 has **183,179 slots remaining**, about **11h 2m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 638 / 53 (7.67% delinquent) |
| Total stake | 415,765,459 SOL |
| Delinquent stake | 238,483 SOL (0.057%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.14% / 25.19% |
| Commission (mean / median) | 13.75% / 5.0% |
| Zero-commission validators | 204 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,221,211 | 4.142% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,295,510 | 3.919% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,154,319 | 2.683% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,445,423 | 2.512% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,884,768 | 2.377% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,065,285 | 2.180% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,966,481 | 2.157% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,154,256 | 1.961% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,403 | 1.672% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,600,848 | 1.588% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `H2tJNyMHnRF6ahCQLQ1sSycM4FGchymuzyYzUqKEuydk` | 197,111 | 485,692,067 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,019 | 475,213,698 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,706 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,254 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,867 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,467 | 484,255,508 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,405 | 473,903,999 |
| `3zH61eoL7aL626arSqKEbfsx2kPb6P3WFU9ERUWciPSq` | 905 | 315,605,349 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $60.53 | +0.58% 24h ↑ |
| Market cap | $36.12B | |
| Spot volume 24h | $972.06M | |
| DeFi TVL | $4.09B | -0.28% 1d / +0.75% 7d / -12.41% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.21B | |
| Stablecoin supply (all pegs) | $12.32B | |
| DEX volume 24h | $908.11M | -27.10% 1d |
| DEX volume 7d / 30d | $8.08B / $36.57B | |
| Fees + app revenue 24h | $5.33M | +9.92% 1d |
| Circulating supply | 596,691,611 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| PumpSwap | $196.41M | 21.63% |
| Raydium AMM | $83.41M | 9.19% |
| pump.fun | $82.95M | 9.13% |
| BisonFi | $80.89M | 8.91% |
| Orca DEX | $60.54M | 6.67% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-27T17:30:47Z | Change |
|---|---|---|---|
| SOL price | $107 | $61 | -43.66% |
| DeFi TVL | $5.94B | $4.09B | -31.12% |
| Stablecoin supply | $15.97B | $12.21B | -23.54% |
| DEX volume 24h | $3.63B | $908.11M | -75.00% |
| Mean TPS | 3,288 | 2,062 | -37.29% |
| Active validators | 689 | 638 | -7.40% |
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
