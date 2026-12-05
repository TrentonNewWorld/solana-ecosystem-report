# Solana Ecosystem Report

_Generated 2026-12-05T16:36:29Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-05T16:36:29Z` |
| Sources healthy | 8 of 8 |
| Collection time | 8.57s |
| Snapshots in history | 734 |
| Anomalies flagged | 6 (2 critical) |

## At a glance

- The network is processing **2,117 non-vote TPS** (2,117 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.213s**.
- **638 active validators** (36 delinquent, holding 0.060% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $54.17** (-15.56% over 24h), market cap $32.08B.
- **DeFi TVL $3.87B** (-16.18% 7d, -30.15% 30d), against $11.94B of stablecoins settled on Solana.
- **$2.37B of DEX volume in 24h** across 150 protocols, generating $8.63M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | SOL price | 54.17 | $103 +/- $10 (median of last 726) | SOL price is $54, 5.1 robust standard deviations below its recent median of $103 (-47.4%). |
| 🔴 critical | Stablecoin supply | 11936174561.82 | $15,713,204,976 +/- $695,173,062 (median of last 733) | Stablecoin supply is $11,936,174,562, 5.4 robust standard deviations below its recent median of $15,713,204,976 (-24.0%). |
| 🟠 warning | TVL 1d change | -13.04 | |change| < 10% | DeFi TVL moved -13.04% — a large shift worth attributing to a specific protocol before trusting it. |
| 🟠 warning | SOL 24h change | -15.56 | |change| < 10% | SOL moved -15.56% in 24h. |
| 🟠 warning | Delinquent validators | 36 | 13 +/- 5.93 (median of last 733) | Delinquent validators is 36, 3.9 robust standard deviations above its recent median of 13 (+176.9%). |
| 🟠 warning | DeFi TVL | 3865359265 | $5,877,816,750 +/- $464,067,184 (median of last 732) | DeFi TVL is $3,865,359,265, 4.3 robust standard deviations below its recent median of $5,877,816,750 (-34.2%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1106 (12.66% complete) |
| Slot | 54,693 of 432,000 in epoch |
| Absolute slot | 477,846,693 |
| Block height | 455,856,777 |
| Lifetime transactions | 569,876,007,225 |
| TPS (now / mean / peak) | 2,889 / 2,117 / 3,142 |
| True TPS, non-vote (now / mean) | 2,889 / 2,117 |
| Slot time (mean / worst) | 0.213s / 0.221s |

Epoch 1106 has **377,307 slots remaining**, about **22h 19m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 638 / 36 (5.34% delinquent) |
| Total stake | 416,118,878 SOL |
| Delinquent stake | 247,790 SOL (0.060%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.93% / 24.76% |
| Commission (mean / median) | 13.22% / 5.0% |
| Zero-commission validators | 210 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,348,281 | 3.929% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,113,945 | 3.872% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,313,499 | 2.719% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,150,719 | 2.439% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,001,630 | 2.404% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,016,646 | 2.167% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,863,798 | 2.130% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,924,552 | 1.904% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,929,095 | 1.665% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,367,830 | 1.530% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,227 | 476,394,437 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 82,885 | 477,545,723 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,367 | 475,213,698 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,250 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 665 | 476,055,053 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 490 | 477,001,832 |
| `Ht7wK9baFqZe1SPAkQZWbBzrJWuwQvMWjjSozko1Z48t` | 455 | 476,927,999 |
| `MJnfCZPZFDjKVMDSiNAug4gdeURDM1CpJQtFyL23NL9` | 305 | 475,793,801 |
| `MicobSZgB9CZNvmnFSYbEtMjy7CUui5o6P3XoGTwZC5` | 238 | 475,735,457 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $54.17 | -15.56% 24h ↓ |
| Market cap | $32.08B | |
| Spot volume 24h | $9.87B | |
| DeFi TVL | $3.87B | -13.04% 1d / -16.18% 7d / -30.15% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $11.94B | |
| Stablecoin supply (all pegs) | $12.03B | |
| DEX volume 24h | $2.37B | -6.46% 1d |
| DEX volume 7d / 30d | $10.38B / $44.24B | |
| Fees + app revenue 24h | $8.63M | -19.48% 1d |
| Circulating supply | 593,057,232 SOL (92.84% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $603.51M | 25.47% |
| BisonFi | $289.16M | 12.21% |
| Meteora DLMM | $258.09M | 10.89% |
| Raydium AMM | $236.81M | 10.00% |
| Scorch | $204.91M | 8.65% |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-05T16:36:29Z | Change |
|---|---|---|---|
| SOL price | $107 | $54 | -49.58% |
| DeFi TVL | $5.94B | $3.87B | -34.98% |
| Stablecoin supply | $15.97B | $11.94B | -25.28% |
| DEX volume 24h | $3.63B | $2.37B | -34.77% |
| Mean TPS | 3,288 | 2,117 | -35.60% |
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
