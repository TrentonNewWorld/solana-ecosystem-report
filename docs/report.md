# Solana Ecosystem Report

_Generated 2026-12-04T19:55:05Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-04T19:55:05Z` |
| Sources healthy | 7 of 8 |
| Collection time | 11.14s |
| Snapshots in history | 730 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **2,431 non-vote TPS** (2,431 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **637 active validators** (36 delinquent, holding 0.156% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $62.53** (-6.35% over 24h), market cap $37.08B.
- **DeFi TVL $4.23B** (-8.52% 7d, -21.41% 30d), against $12.07B of stablecoins settled on Solana.
- **$2.53B of DEX volume in 24h** across 150 protocols, generating $10.72M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 12074866719.99 | $15,730,933,269 +/- $665,568,644 (median of last 729) | Stablecoin supply is $12,074,866,720, 5.5 robust standard deviations below its recent median of $15,730,933,269 (-23.2%). |
| 🟠 warning | Delinquent validators | 36 | 13 +/- 5.93 (median of last 729) | Delinquent validators is 36, 3.9 robust standard deviations above its recent median of 13 (+176.9%). |
| 🟠 warning | SOL price | 62.53 | $103 +/- $9 (median of last 722) | SOL price is $63, 4.3 robust standard deviations below its recent median of $103 (-39.3%). |
| 🟠 warning | DeFi TVL | 4233558289 | $5,880,391,386 +/- $454,215,823 (median of last 728) | DeFi TVL is $4,233,558,289, 3.6 robust standard deviations below its recent median of $5,880,391,386 (-28.0%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1105 (32.12% complete) |
| Slot | 138,737 of 432,000 in epoch |
| Absolute slot | 477,498,737 |
| Block height | 455,509,250 |
| Lifetime transactions | 569,706,904,134 |
| TPS (now / mean / peak) | 2,402 / 2,431 / 3,938 |
| True TPS, non-vote (now / mean) | 2,402 / 2,431 |
| Slot time (mean / worst) | 0.215s / 0.224s |

Epoch 1105 has **293,263 slots remaining**, about **17h 30m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 637 / 36 (5.35% delinquent) |
| Total stake | 420,381,217 SOL |
| Delinquent stake | 657,577 SOL (0.156%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.93% / 24.68% |
| Commission (mean / median) | 13.09% / 5% |
| Zero-commission validators | 210 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,534,505 | 3.933% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,961,737 | 3.797% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,618,887 | 2.764% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,148,858 | 2.414% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,955,170 | 2.368% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,122,522 | 2.170% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,883,102 | 2.113% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,082,522 | 1.923% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,725 | 1.653% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,473,754 | 1.540% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `AVD61fbwxDGuLGCanPWQPxRjdqYk3icssz5u7JH8kbta` | 409,141 | 477,496,503 |
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,227 | 476,394,437 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 34,590 | 475,199,999 |
| `Gar9q7Ru2sKfVxFnR5xmV8GieJeUSTp7Uf3ixai9BQKS` | 30,084 | 477,082,431 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,442 | 475,213,698 |
| `9hHEiSDTz9LeA4B4N2tJp6SPchwWZbV1X7zWN8hYoMhb` | 24,003 | 477,077,995 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 665 | 476,055,053 |
| `Ht7wK9baFqZe1SPAkQZWbBzrJWuwQvMWjjSozko1Z48t` | 514 | 476,927,999 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 491 | 477,001,832 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $62.53 | -6.35% 24h ↓ |
| Market cap | $37.08B | |
| Spot volume 24h | $5.92B | |
| DeFi TVL | $4.23B | -8.33% 1d / -8.52% 7d / -21.41% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $12.07B | |
| Stablecoin supply (all pegs) | $12.17B | |
| DEX volume 24h | $2.53B | +117.63% 1d |
| DEX volume 7d / 30d | $9.04B / $44.26B | |
| Fees + app revenue 24h | $10.72M | +49.86% 1d |
| Circulating supply | 593,002,336 SOL (92.84% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $457.74M | 18.07% |
| BisonFi | $347.22M | 13.71% |
| Meteora DLMM | $257.80M | 10.18% |
| Raydium AMM | $205.00M | 8.09% |
| PumpSwap | $160.89M | 6.35% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-04T19:55:05Z | Change |
|---|---|---|---|
| SOL price | $107 | $63 | -41.80% |
| DeFi TVL | $5.94B | $4.23B | -28.78% |
| Stablecoin supply | $15.97B | $12.07B | -24.41% |
| DEX volume 24h | $3.63B | $2.53B | -30.27% |
| Mean TPS | 3,288 | 2,431 | -26.05% |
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
