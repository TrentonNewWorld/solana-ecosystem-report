# Solana Ecosystem Report

_Generated 2026-12-03T17:30:52Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-03T17:30:52Z` |
| Sources healthy | 7 of 8 |
| Collection time | 10.31s |
| Snapshots in history | 726 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **2,881 non-vote TPS** (2,881 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **639 active validators** (34 delinquent, holding 0.153% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $68.25** (-5.40% over 24h), market cap $40.45B.
- **DeFi TVL $4.42B** (-3.61% 7d, -18.28% 30d), against $11.88B of stablecoins settled on Solana.
- **$1.16B of DEX volume in 24h** across 150 protocols, generating $7.21M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 11876774049.06 | $15,735,423,547 +/- $653,136,405 (median of last 725) | Stablecoin supply is $11,876,774,049, 5.9 robust standard deviations below its recent median of $15,735,423,547 (-24.5%). |
| 🟠 warning | Delinquent validators | 34 | 13 +/- 5.93 (median of last 725) | Delinquent validators is 34, 3.5 robust standard deviations above its recent median of 13 (+161.5%). |
| 🟠 warning | SOL price | 68.25 | $103 +/- $9 (median of last 718) | SOL price is $68, 3.7 robust standard deviations below its recent median of $103 (-33.8%). |
| 🟠 warning | DeFi TVL | 4416081014 | $5,883,209,164 +/- $442,366,876 (median of last 724) | DeFi TVL is $4,416,081,014, 3.3 robust standard deviations below its recent median of $5,883,209,164 (-24.9%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1104 (29.50% complete) |
| Slot | 127,425 of 432,000 in epoch |
| Absolute slot | 477,055,425 |
| Block height | 455,066,334 |
| Lifetime transactions | 569,522,772,051 |
| TPS (now / mean / peak) | 2,226 / 2,881 / 4,511 |
| True TPS, non-vote (now / mean) | 2,226 / 2,881 |
| Slot time (mean / worst) | 0.215s / 0.223s |

Epoch 1104 has **304,575 slots remaining**, about **18h 11m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 639 / 34 (5.05% delinquent) |
| Total stake | 422,585,461 SOL |
| Delinquent stake | 644,836 SOL (0.153%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.97% / 24.93% |
| Commission (mean / median) | 13.21% / 5% |
| Zero-commission validators | 212 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,786,177 | 3.972% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,323,681 | 3.863% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,610,276 | 2.747% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,147,349 | 2.401% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,942,453 | 2.353% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,623,623 | 2.277% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,125,958 | 2.160% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,081,405 | 1.912% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,320 | 1.645% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,745,202 | 1.596% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `CV7uvPY1Hk5Avb2NvkGJoUzGnipZrEZK27j5rQJoUae9` | 175,510 | 476,999,633 |
| `7K8DVxtNJGnMtUY1CQJT5jcs8sFGSZTDiG7kowvFpECh` | 150,985 | 477,054,882 |
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,227 | 476,394,437 |
| `BaHDa4q6kQDggCKwx24p3zut5pZANjVavYPKmwx3vEu4` | 88,810 | 0 |
| `6XPxXV2VZMNqSquPUF3bjnGt5u8R884A9UVYS6jv8g5f` | 35,466 | 474,335,999 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 34,682 | 475,199,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,469 | 475,213,698 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 491 | 477,001,832 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $68.25 | -5.40% 24h ↓ |
| Market cap | $40.45B | |
| Spot volume 24h | $7.61B | |
| DeFi TVL | $4.42B | -5.13% 1d / -3.61% 7d / -18.28% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $11.88B | |
| Stablecoin supply (all pegs) | $11.96B | |
| DEX volume 24h | $1.16B | -11.46% 1d |
| DEX volume 7d / 30d | $7.38B / $43.66B | |
| Fees + app revenue 24h | $7.21M | -2.76% 1d |
| Circulating supply | 592,946,091 SOL (92.84% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $319.67M | 27.47% |
| Raydium AMM | $231.19M | 19.87% |
| BisonFi | $148.25M | 12.74% |
| Meteora DLMM | $146.28M | 12.57% |
| Manifest Trade | $128.04M | 11.00% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-03T17:30:52Z | Change |
|---|---|---|---|
| SOL price | $107 | $68 | -36.48% |
| DeFi TVL | $5.94B | $4.42B | -25.71% |
| Stablecoin supply | $15.97B | $11.88B | -25.65% |
| DEX volume 24h | $3.63B | $1.16B | -67.96% |
| Mean TPS | 3,288 | 2,881 | -12.37% |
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
