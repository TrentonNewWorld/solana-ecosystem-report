# Solana Ecosystem Report

_Generated 2026-12-04T23:52:47Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-04T23:52:47Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.96s |
| Snapshots in history | 731 |
| Anomalies flagged | 7 (2 critical) |

## At a glance

- The network is processing **3,998 non-vote TPS** (3,998 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **639 active validators** (34 delinquent, holding 0.066% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.75** (-16.35% over 24h), market cap $34.24B.
- **DeFi TVL $4.09B** (-11.63% 7d, -24.08% 30d), against $11.96B of stablecoins settled on Solana.
- **$2.53B of DEX volume in 24h** across 150 protocols, generating $10.72M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | SOL price | 57.75 | $103 +/- $9 (median of last 723) | SOL price is $58, 4.8 robust standard deviations below its recent median of $103 (-43.9%). |
| 🔴 critical | Stablecoin supply | 11955247465.65 | $15,722,482,589 +/- $671,702,506 (median of last 730) | Stablecoin supply is $11,955,247,466, 5.6 robust standard deviations below its recent median of $15,722,482,589 (-24.0%). |
| 🟠 warning | TVL 1d change | -11.44 | |change| < 10% | DeFi TVL moved -11.44% — a large shift worth attributing to a specific protocol before trusting it. |
| 🟠 warning | SOL 24h change | -16.35 | |change| < 10% | SOL moved -16.35% in 24h. |
| 🟠 warning | True TPS (non-vote) | 3998.4 | 1.84e+03 tx/s +/- 527 tx/s (median of last 730) | True TPS (non-vote) is 4e+03 tx/s, 4.1 robust standard deviations above its recent median of 1.84e+03 tx/s (+117.6%). |
| 🟠 warning | Delinquent validators | 34 | 13 +/- 5.93 (median of last 730) | Delinquent validators is 34, 3.5 robust standard deviations above its recent median of 13 (+161.5%). |
| 🟠 warning | DeFi TVL | 4089705204 | $5,878,505,401 +/- $458,774,575 (median of last 729) | DeFi TVL is $4,089,705,204, 3.9 robust standard deviations below its recent median of $5,878,505,401 (-30.4%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1105 (47.47% complete) |
| Slot | 205,091 of 432,000 in epoch |
| Absolute slot | 477,565,091 |
| Block height | 455,575,427 |
| Lifetime transactions | 569,750,949,645 |
| TPS (now / mean / peak) | 3,723 / 3,998 / 5,204 |
| True TPS, non-vote (now / mean) | 3,723 / 3,998 |
| Slot time (mean / worst) | 0.214s / 0.221s |

Epoch 1105 has **226,909 slots remaining**, about **13h 29m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 639 / 34 (5.05% delinquent) |
| Total stake | 420,381,217 SOL |
| Delinquent stake | 277,559 SOL (0.066%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.93% / 24.68% |
| Commission (mean / median) | 13.22% / 5% |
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
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,227 | 476,394,437 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 83,211 | 477,545,723 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 34,590 | 475,199,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,442 | 475,213,698 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 665 | 476,055,053 |
| `Ht7wK9baFqZe1SPAkQZWbBzrJWuwQvMWjjSozko1Z48t` | 514 | 476,927,999 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 491 | 477,001,832 |
| `MJnfCZPZFDjKVMDSiNAug4gdeURDM1CpJQtFyL23NL9` | 305 | 475,793,801 |
| `MicobSZgB9CZNvmnFSYbEtMjy7CUui5o6P3XoGTwZC5` | 248 | 475,735,457 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.75 | -16.35% 24h ↓ |
| Market cap | $34.24B | |
| Spot volume 24h | $7.84B | |
| DeFi TVL | $4.09B | -11.44% 1d / -11.63% 7d / -24.08% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $11.96B | |
| Stablecoin supply (all pegs) | $12.05B | |
| DEX volume 24h | $2.53B | +117.63% 1d |
| DEX volume 7d / 30d | $9.04B / $44.26B | |
| Fees + app revenue 24h | $10.72M | +49.86% 1d |
| Circulating supply | 593,002,221 SOL (92.84% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $425.06M | 16.78% |
| BisonFi | $347.22M | 13.71% |
| Meteora DLMM | $257.80M | 10.18% |
| Raydium AMM | $161.14M | 6.36% |
| PumpSwap | $160.89M | 6.35% |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-04T23:52:47Z | Change |
|---|---|---|---|
| SOL price | $107 | $58 | -46.25% |
| DeFi TVL | $5.94B | $4.09B | -31.20% |
| Stablecoin supply | $15.97B | $11.96B | -25.16% |
| DEX volume 24h | $3.63B | $2.53B | -30.27% |
| Mean TPS | 3,288 | 3,998 | +21.62% |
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
