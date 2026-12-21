# Solana Ecosystem Report

_Generated 2026-12-21T20:27:56Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-21T20:27:56Z` |
| Sources healthy | 7 of 8 |
| Collection time | 10.1s |
| Snapshots in history | 809 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **1,876 non-vote TPS** (1,876 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **639 active validators** (49 delinquent, holding 0.037% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.11** (-5.48% over 24h), market cap $34.03B.
- **DeFi TVL $3.95B** (-1.39% 7d, -14.08% 30d), against $12.47B of stablecoins settled on Solana.
- **$860.48M of DEX volume in 24h** across 160 protocols, generating $5.22M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent validators | 49 | 14 +/- 7.413 (median of last 808) | Delinquent validators is 49, 4.7 robust standard deviations above its recent median of 14 (+250.0%). |
| 🟠 warning | SOL price | 57.11 | $102 +/- $12 (median of last 801) | SOL price is $57, 3.8 robust standard deviations below its recent median of $102 (-44.0%). |
| 🟠 warning | DeFi TVL | 3950954795 | $5,846,229,237 +/- $600,390,756 (median of last 807) | DeFi TVL is $3,950,954,795, 3.2 robust standard deviations below its recent median of $5,846,229,237 (-32.4%). |
| 🟠 warning | Stablecoin supply | 12469762753.66 | $15,614,097,455 +/- $836,441,803 (median of last 808) | Stablecoin supply is $12,469,762,754, 3.8 robust standard deviations below its recent median of $15,614,097,455 (-20.1%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1121 (14.29% complete) |
| Slot | 61,748 of 432,000 in epoch |
| Absolute slot | 484,333,748 |
| Block height | 462,335,204 |
| Lifetime transactions | 572,207,315,476 |
| TPS (now / mean / peak) | 2,255 / 1,876 / 2,684 |
| True TPS, non-vote (now / mean) | 2,255 / 1,876 |
| Slot time (mean / worst) | 0.216s / 0.224s |

Epoch 1121 has **370,252 slots remaining**, about **22h 12m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 639 / 49 (7.12% delinquent) |
| Total stake | 413,632,237 SOL |
| Delinquent stake | 152,379 SOL (0.037%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.04% / 25.21% |
| Commission (mean / median) | 13.55% / 5% |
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
| SOL price | $57.11 | -5.48% 24h ↓ |
| Market cap | $34.03B | |
| Spot volume 24h | $1.86B | |
| DeFi TVL | $3.95B | -2.80% 1d / -1.39% 7d / -14.08% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.47B | |
| Stablecoin supply (all pegs) | $12.57B | |
| DEX volume 24h | $860.48M | +0.62% 1d |
| DEX volume 7d / 30d | $7.02B / $37.34B | |
| Fees + app revenue 24h | $5.22M | +4.50% 1d |
| Circulating supply | 595,968,224 SOL (93.17% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Raydium AMM | $136.26M | 15.84% |
| PumpSwap | $130.26M | 15.14% |
| Orca DEX | $129.55M | 15.06% |
| BisonFi | $102.77M | 11.94% |
| Meteora DLMM | $73.64M | 8.56% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-21T20:27:56Z | Change |
|---|---|---|---|
| SOL price | $107 | $57 | -46.84% |
| DeFi TVL | $5.94B | $3.95B | -33.54% |
| Stablecoin supply | $15.97B | $12.47B | -21.94% |
| DEX volume 24h | $3.63B | $860.48M | -76.31% |
| Mean TPS | 3,288 | 1,876 | -42.92% |
| Active validators | 689 | 639 | -7.26% |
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
