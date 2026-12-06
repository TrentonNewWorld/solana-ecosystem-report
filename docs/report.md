# Solana Ecosystem Report

_Generated 2026-12-06T22:29:01Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-06T22:29:01Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.33s |
| Snapshots in history | 740 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **1,701 non-vote TPS** (1,701 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.213s**.
- **640 active validators** (34 delinquent, holding 0.049% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $61.29** (+7.53% over 24h), market cap $36.35B.
- **DeFi TVL $4.17B** (-8.32% 7d, -20.79% 30d), against $11.90B of stablecoins settled on Solana.
- **$2.23B of DEX volume in 24h** across 151 protocols, generating $6.81M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 11898520318.97 | $15,696,836,268 +/- $710,410,201 (median of last 739) | Stablecoin supply is $11,898,520,319, 5.3 robust standard deviations below its recent median of $15,696,836,268 (-24.2%). |
| 🟠 warning | Delinquent validators | 34 | 13 +/- 5.93 (median of last 739) | Delinquent validators is 34, 3.5 robust standard deviations above its recent median of 13 (+161.5%). |
| 🟠 warning | SOL price | 61.29 | $103 +/- $10 (median of last 732) | SOL price is $61, 4.3 robust standard deviations below its recent median of $103 (-40.4%). |
| 🟠 warning | DeFi TVL | 4166722481 | $5,876,490,820 +/- $473,927,532 (median of last 738) | DeFi TVL is $4,166,722,481, 3.6 robust standard deviations below its recent median of $5,876,490,820 (-29.1%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1107 (29.27% complete) |
| Slot | 126,453 of 432,000 in epoch |
| Absolute slot | 478,350,453 |
| Block height | 456,359,534 |
| Lifetime transactions | 570,065,086,821 |
| TPS (now / mean / peak) | 2,804 / 1,701 / 2,804 |
| True TPS, non-vote (now / mean) | 2,804 / 1,701 |
| Slot time (mean / worst) | 0.213s / 0.218s |

Epoch 1107 has **305,547 slots remaining**, about **18h 4m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 640 / 34 (5.04% delinquent) |
| Total stake | 415,666,810 SOL |
| Delinquent stake | 204,787 SOL (0.049%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.92% / 24.78% |
| Commission (mean / median) | 13.35% / 5.0% |
| Zero-commission validators | 210 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,274,084 | 3.915% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,122,930 | 3.879% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,313,098 | 2.722% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,151,958 | 2.442% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,030,194 | 2.413% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,023,172 | 2.171% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,846,835 | 2.128% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,926,475 | 1.907% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,930,094 | 1.667% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,389,601 | 1.537% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,227 | 476,394,437 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 40,413 | 477,545,723 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,364 | 475,213,698 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 490 | 477,001,832 |
| `MJnfCZPZFDjKVMDSiNAug4gdeURDM1CpJQtFyL23NL9` | 305 | 475,793,801 |
| `MicobSZgB9CZNvmnFSYbEtMjy7CUui5o6P3XoGTwZC5` | 237 | 475,735,457 |
| `J6KaKtLRj7eQGuVVL2CAz1AS9kDxsrmej9QbYkEtsiAD` | 216 | 476,977,981 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $61.29 | +7.53% 24h ↑ |
| Market cap | $36.35B | |
| Spot volume 24h | $4.46B | |
| DeFi TVL | $4.17B | +5.33% 1d / -8.32% 7d / -20.79% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $11.90B | |
| Stablecoin supply (all pegs) | $12.00B | |
| DEX volume 24h | $2.23B | -5.40% 1d |
| DEX volume 7d / 30d | $11.79B / $44.26B | |
| Fees + app revenue 24h | $6.81M | -21.12% 1d |
| Circulating supply | 593,111,785 SOL (92.84% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| BisonFi | $327.56M | 14.69% |
| Meteora DLMM | $219.99M | 9.87% |
| Orca DEX | $204.47M | 9.17% |
| Scorch | $185.75M | 8.33% |
| Raydium AMM | $154.92M | 6.95% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-03 |
| - | [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) | 2026-12-03 |
| SIMD-714 | [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) | 2026-12-02 |
| - | [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) | 2026-12-02 |
| - | [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) | 2026-12-02 |
| - | [Bump uuid and @actions/core](https://github.com/solana-foundation/solana-improvement-documents/pull/681) | 2026-12-02 |
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-01 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |
| [`v4.4.2`](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | Release v4.4.2 | 2026-11-27 |
| [`v4.5.0-rc.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | Release v4.5.0-rc.0 | 2026-11-25 |
| [`v5.0.0-alpha.1`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.1) | Release v5.0.0-alpha.1 | 2026-11-19 |
| [`v4.5.0-beta.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-beta.0) | Release v4.5.0-beta.0 | 2026-11-06 |
| [`v4.4.1`](https://github.com/anza-xyz/agave/releases/tag/v4.4.1) | Release v4.4.1 | 2026-11-05 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-06T22:29:01Z | Change |
|---|---|---|---|
| SOL price | $107 | $61 | -42.95% |
| DeFi TVL | $5.94B | $4.17B | -29.91% |
| Stablecoin supply | $15.97B | $11.90B | -25.51% |
| DEX volume 24h | $3.63B | $2.23B | -38.62% |
| Mean TPS | 3,288 | 1,701 | -48.25% |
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
