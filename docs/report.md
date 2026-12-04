# Solana Ecosystem Report

_Generated 2026-12-04T14:00:03Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-04T14:00:03Z` |
| Sources healthy | 7 of 8 |
| Collection time | 9.29s |
| Snapshots in history | 729 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **1,675 non-vote TPS** (1,675 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **639 active validators** (34 delinquent, holding 0.059% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $66.3** (+1.78% over 24h), market cap $39.29B.
- **DeFi TVL $4.37B** (-5.66% 7d, -18.95% 30d), against $11.89B of stablecoins settled on Solana.
- **$2.53B of DEX volume in 24h** across 150 protocols, generating $10.72M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 11888693219.54 | $15,731,049,355 +/- $662,713,662 (median of last 728) | Stablecoin supply is $11,888,693,220, 5.8 robust standard deviations below its recent median of $15,731,049,355 (-24.4%). |
| 🟠 warning | Delinquent validators | 34 | 13 +/- 5.93 (median of last 728) | Delinquent validators is 34, 3.5 robust standard deviations above its recent median of 13 (+161.5%). |
| 🟠 warning | SOL price | 66.3 | $103 +/- $9 (median of last 721) | SOL price is $66, 3.9 robust standard deviations below its recent median of $103 (-35.6%). |
| 🟠 warning | DeFi TVL | 4365995341 | $5,882,277,371 +/- $449,657,070 (median of last 727) | DeFi TVL is $4,365,995,341, 3.4 robust standard deviations below its recent median of $5,882,277,371 (-25.8%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1105 (9.15% complete) |
| Slot | 39,521 of 432,000 in epoch |
| Absolute slot | 477,399,521 |
| Block height | 455,410,116 |
| Lifetime transactions | 569,656,861,888 |
| TPS (now / mean / peak) | 3,418 / 1,675 / 4,054 |
| True TPS, non-vote (now / mean) | 3,418 / 1,675 |
| Slot time (mean / worst) | 0.215s / 0.22s |

Epoch 1105 has **392,479 slots remaining**, about **23h 26m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 639 / 34 (5.05% delinquent) |
| Total stake | 420,381,217 SOL |
| Delinquent stake | 248,394 SOL (0.059%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.93% / 24.68% |
| Commission (mean / median) | 13.04% / 5% |
| Zero-commission validators | 213 |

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
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,227 | 476,394,437 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 34,590 | 475,199,999 |
| `Gar9q7Ru2sKfVxFnR5xmV8GieJeUSTp7Uf3ixai9BQKS` | 30,084 | 477,082,431 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,442 | 475,213,698 |
| `9hHEiSDTz9LeA4B4N2tJp6SPchwWZbV1X7zWN8hYoMhb` | 24,003 | 477,077,995 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 665 | 476,055,053 |
| `Ht7wK9baFqZe1SPAkQZWbBzrJWuwQvMWjjSozko1Z48t` | 514 | 476,927,999 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 491 | 477,001,832 |
| `MJnfCZPZFDjKVMDSiNAug4gdeURDM1CpJQtFyL23NL9` | 305 | 475,793,801 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $66.3 | +1.78% 24h ↑ |
| Market cap | $39.29B | |
| Spot volume 24h | $7.19B | |
| DeFi TVL | $4.37B | -5.46% 1d / -5.66% 7d / -18.95% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $11.89B | |
| Stablecoin supply (all pegs) | $11.98B | |
| DEX volume 24h | $2.53B | +117.63% 1d |
| DEX volume 7d / 30d | $9.04B / $44.26B | |
| Fees + app revenue 24h | $10.72M | +49.86% 1d |
| Circulating supply | 593,002,469 SOL (92.84% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $509.80M | 20.13% |
| BisonFi | $347.22M | 13.71% |
| Meteora DLMM | $257.80M | 10.18% |
| Raydium AMM | $204.87M | 8.09% |
| PumpSwap | $160.89M | 6.35% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-04T14:00:03Z | Change |
|---|---|---|---|
| SOL price | $107 | $66 | -38.29% |
| DeFi TVL | $5.94B | $4.37B | -26.56% |
| Stablecoin supply | $15.97B | $11.89B | -25.57% |
| DEX volume 24h | $3.63B | $2.53B | -30.27% |
| Mean TPS | 3,288 | 1,675 | -49.04% |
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
