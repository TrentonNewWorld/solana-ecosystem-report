# Solana Ecosystem Report

_Generated 2026-12-28T08:01:18Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-28T08:01:18Z` |
| Sources healthy | 7 of 8 |
| Collection time | 9.77s |
| Snapshots in history | 852 |
| Anomalies flagged | 3 (0 critical) |

## At a glance

- The network is processing **2,648 non-vote TPS** (2,648 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.203s**.
- **638 active validators** (55 delinquent, holding 0.057% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $58.42** (-2.99% over 24h), market cap $34.86B.
- **DeFi TVL $4.03B** (+0.14% 7d, -13.55% 30d), against $12.30B of stablecoins settled on Solana.
- **$767.68M of DEX volume in 24h** across 161 protocols, generating $5.04M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 55 | 15 +/- 8.895 (median of last 851) | Delinquent validators is 55, 4.5 robust standard deviations above its recent median of 15 (+266.7%). |
| 🟠 warning | SOL price | 58.42 | $102 +/- $13 (median of last 844) | SOL price is $58, 3.3 robust standard deviations below its recent median of $102 (-42.6%). |
| 🟠 warning | Stablecoin supply | 12300860362.45 | $15,567,655,353 +/- $969,696,645 (median of last 851) | Stablecoin supply is $12,300,860,362, 3.4 robust standard deviations below its recent median of $15,567,655,353 (-21.0%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.2 |
| Current epoch | 1127 (13.49% complete) |
| Slot | 58,287 of 432,000 in epoch |
| Absolute slot | 486,922,287 |
| Block height | 464,921,404 |
| Lifetime transactions | 573,193,519,492 |
| TPS (now / mean / peak) | 2,242 / 2,648 / 11,442 |
| True TPS, non-vote (now / mean) | 2,242 / 2,648 |
| Slot time (mean / worst) | 0.203s / 0.225s |

Epoch 1127 has **373,713 slots remaining**, about **21h 4m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 638 / 55 (7.94% delinquent) |
| Total stake | 416,794,076 SOL |
| Delinquent stake | 238,889 SOL (0.057%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.13% / 25.21% |
| Commission (mean / median) | 13.44% / 5.0% |
| Zero-commission validators | 206 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,230,478 | 4.134% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,299,722 | 3.911% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,346,919 | 2.722% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,451,857 | 2.508% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,886,366 | 2.372% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,169,867 | 2.200% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,970,865 | 2.152% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,156,652 | 1.957% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,995 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,606,114 | 1.585% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `H2tJNyMHnRF6ahCQLQ1sSycM4FGchymuzyYzUqKEuydk` | 197,528 | 485,692,067 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 21,974 | 475,213,698 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,706 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,254 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,795 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,467 | 484,255,508 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,366 | 473,903,999 |
| `3zH61eoL7aL626arSqKEbfsx2kPb6P3WFU9ERUWciPSq` | 905 | 315,605,349 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $58.42 | -2.99% 24h ↓ |
| Market cap | $34.86B | |
| Spot volume 24h | $1.59B | |
| DeFi TVL | $4.03B | -0.54% 1d / +0.14% 7d / -13.55% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.30B | |
| Stablecoin supply (all pegs) | $12.41B | |
| DEX volume 24h | $767.68M | -15.46% 1d |
| DEX volume 7d / 30d | $7.65B / $35.95B | |
| Fees + app revenue 24h | $5.04M | -4.66% 1d |
| Circulating supply | 596,746,581 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $128.44M | 16.73% |
| Raydium AMM | $103.35M | 13.46% |
| PumpSwap | $99.53M | 12.97% |
| pump.fun | $82.95M | 10.81% |
| BisonFi | $80.89M | 10.54% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-28T08:01:18Z | Change |
|---|---|---|---|
| SOL price | $107 | $58 | -45.63% |
| DeFi TVL | $5.94B | $4.03B | -32.22% |
| Stablecoin supply | $15.97B | $12.30B | -22.99% |
| DEX volume 24h | $3.63B | $767.68M | -78.86% |
| Mean TPS | 3,288 | 2,648 | -19.47% |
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
