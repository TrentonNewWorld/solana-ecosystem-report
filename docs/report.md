# Solana Ecosystem Report

_Generated 2026-12-17T10:36:32Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-17T10:36:32Z` |
| Sources healthy | 7 of 8 |
| Collection time | 9.98s |
| Snapshots in history | 775 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,486 non-vote TPS** (1,486 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **638 active validators** (45 delinquent, holding 0.012% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.08** (+3.57% over 24h), market cap $34.00B.
- **DeFi TVL $3.93B** (-7.75% 7d, -17.47% 30d), against $12.70B of stablecoins settled on Solana.
- **$1.11B of DEX volume in 24h** across 156 protocols, generating $5.89M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 45 | 14 +/- 7.413 (median of last 774) | Delinquent validators is 45, 4.2 robust standard deviations above its recent median of 14 (+221.4%). |
| 🟠 warning | SOL price | 57.08 | $102 +/- $11 (median of last 767) | SOL price is $57, 4.2 robust standard deviations below its recent median of $102 (-44.2%). |
| 🟠 warning | DeFi TVL | 3926645688 | $5,857,966,226 +/- $536,374,999 (median of last 773) | DeFi TVL is $3,926,645,688, 3.6 robust standard deviations below its recent median of $5,857,966,226 (-33.0%). |
| 🟠 warning | Stablecoin supply | 12698854141.34 | $15,660,479,914 +/- $775,314,331 (median of last 774) | Stablecoin supply is $12,698,854,141, 3.8 robust standard deviations below its recent median of $15,660,479,914 (-18.9%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1117 (7.02% complete) |
| Slot | 30,340 of 432,000 in epoch |
| Absolute slot | 482,574,340 |
| Block height | 460,576,414 |
| Lifetime transactions | 571,592,806,073 |
| TPS (now / mean / peak) | 1,732 / 1,486 / 2,930 |
| True TPS, non-vote (now / mean) | 1,732 / 1,486 |
| Slot time (mean / worst) | 0.214s / 0.221s |

Epoch 1117 has **401,660 slots remaining**, about **23h 52m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 638 / 45 (6.59% delinquent) |
| Total stake | 413,133,586 SOL |
| Delinquent stake | 50,209 SOL (0.012%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.00% / 25.14% |
| Commission (mean / median) | 13.4% / 5.0% |
| Zero-commission validators | 206 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,516,919 | 3.998% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,375,158 | 3.964% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,059,286 | 2.677% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,366,289 | 2.509% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,980,527 | 2.416% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,151,826 | 2.215% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,907,483 | 2.156% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,073,209 | 1.954% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,932,691 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,498,498 | 1.573% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,120 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,562 | 481,068,629 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,282 | 479,039,127 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 2,465 | 473,903,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 2,331 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,532 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3zH61eoL7aL626arSqKEbfsx2kPb6P3WFU9ERUWciPSq` | 905 | 315,605,349 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` | 526 | 478,653,331 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.08 | +3.57% 24h ↑ |
| Market cap | $34.00B | |
| Spot volume 24h | $2.13B | |
| DeFi TVL | $3.93B | +1.65% 1d / -7.75% 7d / -17.47% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.70B | |
| Stablecoin supply (all pegs) | $12.80B | |
| DEX volume 24h | $1.11B | +3.87% 1d |
| DEX volume 7d / 30d | $6.19B / $39.97B | |
| Fees + app revenue 24h | $5.89M | +0.69% 1d |
| Circulating supply | 595,652,675 SOL (93.15% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $165.97M | 14.95% |
| Raydium AMM | $129.77M | 11.69% |
| PumpSwap | $127.50M | 11.48% |
| BisonFi | $118.28M | 10.65% |
| Meteora DLMM | $112.31M | 10.12% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-17T10:36:32Z | Change |
|---|---|---|---|
| SOL price | $107 | $57 | -46.87% |
| DeFi TVL | $5.94B | $3.93B | -33.95% |
| Stablecoin supply | $15.97B | $12.70B | -20.50% |
| DEX volume 24h | $3.63B | $1.11B | -69.43% |
| Mean TPS | 3,288 | 1,486 | -54.80% |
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
