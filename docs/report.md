# Solana Ecosystem Report

_Generated 2026-12-20T02:25:42Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-20T02:25:42Z` |
| Sources healthy | 7 of 8 |
| Collection time | 9.74s |
| Snapshots in history | 797 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **1,522 non-vote TPS** (1,522 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **637 active validators** (48 delinquent, holding 0.099% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.71** (+0.15% over 24h), market cap $35.58B.
- **DeFi TVL $4.07B** (+1.66% 7d, -14.47% 30d), against $12.51B of stablecoins settled on Solana.
- **$915.53M of DEX volume in 24h** across 159 protocols, generating $5.39M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent validators | 48 | 14 +/- 7.413 (median of last 796) | Delinquent validators is 48, 4.6 robust standard deviations above its recent median of 14 (+242.9%). |
| 🟠 warning | SOL price | 59.71 | $102 +/- $11 (median of last 789) | SOL price is $60, 3.7 robust standard deviations below its recent median of $102 (-41.5%). |
| 🟠 warning | DeFi TVL | 4070865664 | $5,849,874,951 +/- $587,473,617 (median of last 795) | DeFi TVL is $4,070,865,664, 3.0 robust standard deviations below its recent median of $5,849,874,951 (-30.4%). |
| 🟠 warning | Stablecoin supply | 12514846379.33 | $15,628,958,835 +/- $816,340,424 (median of last 796) | Stablecoin supply is $12,514,846,379, 3.8 robust standard deviations below its recent median of $15,628,958,835 (-19.9%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1119 (52.38% complete) |
| Slot | 226,277 of 432,000 in epoch |
| Absolute slot | 483,634,277 |
| Block height | 461,635,923 |
| Lifetime transactions | 571,986,418,887 |
| TPS (now / mean / peak) | 1,284 / 1,522 / 2,091 |
| True TPS, non-vote (now / mean) | 1,284 / 1,522 |
| Slot time (mean / worst) | 0.216s / 0.222s |

Epoch 1119 has **205,723 slots remaining**, about **12h 20m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 637 / 48 (7.01% delinquent) |
| Total stake | 413,653,595 SOL |
| Delinquent stake | 410,908 SOL (0.099%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.03% / 25.18% |
| Commission (mean / median) | 13.59% / 5% |
| Zero-commission validators | 205 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,686,477 | 4.034% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,304,189 | 3.942% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,059,335 | 2.674% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,399,083 | 2.514% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,986,324 | 2.414% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,211,726 | 2.227% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,952,954 | 2.164% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,085,031 | 1.955% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,934,484 | 1.676% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,542,894 | 1.582% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `FdGcvmbpebUwYA3vSywnagsaC3Tq3pAVmcR6VoxVcdV9` | 222,747 | 483,407,999 |
| `1oH9rfyrbKoP7ucJ1Zr2HLHmDU8N6G1G6dEuruFsSqy` | 104,758 | 483,407,999 |
| `SyNdica7qx3njeVKNgXvV7KC1NjPYNS4fyb3NxgevLH` | 30,182 | 483,407,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,074 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,561 | 481,068,629 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,785 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,272 | 479,039,127 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 2,182 | 473,903,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,906 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.71 | +0.15% 24h ↑ |
| Market cap | $35.58B | |
| Spot volume 24h | $2.02B | |
| DeFi TVL | $4.07B | +0.93% 1d / +1.66% 7d / -14.47% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.51B | |
| Stablecoin supply (all pegs) | $12.62B | |
| DEX volume 24h | $915.53M | -9.76% 1d |
| DEX volume 7d / 30d | $6.41B / $37.95B | |
| Fees + app revenue 24h | $5.39M | -16.05% 1d |
| Circulating supply | 595,858,265 SOL (93.17% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| BisonFi | $113.79M | 12.43% |
| Orca DEX | $111.28M | 12.15% |
| Raydium AMM | $108.22M | 11.82% |
| PumpSwap | $100.89M | 11.02% |
| pump.fun | $88.66M | 9.68% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-20T02:25:42Z | Change |
|---|---|---|---|
| SOL price | $107 | $60 | -44.42% |
| DeFi TVL | $5.94B | $4.07B | -31.52% |
| Stablecoin supply | $15.97B | $12.51B | -21.65% |
| DEX volume 24h | $3.63B | $915.53M | -74.79% |
| Mean TPS | 3,288 | 1,522 | -53.71% |
| Active validators | 689 | 637 | -7.55% |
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
