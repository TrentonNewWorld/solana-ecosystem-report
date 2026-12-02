# Solana Ecosystem Report

_Generated 2026-12-02T22:40:37Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-02T22:40:37Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.06s |
| Snapshots in history | 725 |
| Anomalies flagged | 2 (1 critical) |

## At a glance

- The network is processing **2,061 non-vote TPS** (2,061 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **645 active validators** (28 delinquent, holding 0.062% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $71.45** (-1.40% over 24h), market cap $42.34B.
- **DeFi TVL $4.65B** (+2.94% 7d, -14.78% 30d), against $12.27B of stablecoins settled on Solana.
- **$1.31B of DEX volume in 24h** across 150 protocols, generating $7.41M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 12266641511.62 | $15,735,816,248 +/- $652,716,484 (median of last 724) | Stablecoin supply is $12,266,641,512, 5.3 robust standard deviations below its recent median of $15,735,816,248 (-22.0%). |
| 🟠 warning | SOL price | 71.45 | $103 +/- $9 (median of last 717) | SOL price is $71, 3.4 robust standard deviations below its recent median of $103 (-30.7%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1103 (56.40% complete) |
| Slot | 243,660 of 432,000 in epoch |
| Absolute slot | 476,739,660 |
| Block height | 454,751,083 |
| Lifetime transactions | 569,388,416,136 |
| TPS (now / mean / peak) | 1,446 / 2,061 / 3,287 |
| True TPS, non-vote (now / mean) | 1,446 / 2,061 |
| Slot time (mean / worst) | 0.215s / 0.221s |

Epoch 1103 has **188,340 slots remaining**, about **11h 14m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 645 / 28 (4.16% delinquent) |
| Total stake | 424,455,994 SOL |
| Delinquent stake | 261,854 SOL (0.062%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.97% / 24.78% |
| Commission (mean / median) | 13.27% / 5% |
| Zero-commission validators | 213 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,834,059 | 3.966% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,049,455 | 3.781% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,641,380 | 2.743% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,145,838 | 2.390% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,932,152 | 2.340% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,623,223 | 2.267% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,175,403 | 2.162% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,077,603 | 1.903% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,977,214 | 1.644% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,744,355 | 1.589% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,227 | 476,394,437 |
| `6XPxXV2VZMNqSquPUF3bjnGt5u8R884A9UVYS6jv8g5f` | 35,467 | 474,335,999 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 34,773 | 475,199,999 |
| `8LMatbjxgUW1S7CyuBhGk89BC9vhRzCRLwtXbyJru4Qi` | 28,582 | 476,181,040 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,512 | 475,213,698 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `DG6fVEB2Qy1jntvHVPui3R12CMqcwNNnjYPYdsbQ9ACP` | 2,266 | 473,749,295 |
| `Rn3ERP5cLVcB4oWRZpoujk5VRPM7SLrM2txPVHGYwn2` | 2,238 | 326,553,475 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 665 | 476,055,053 |
| `MJnfCZPZFDjKVMDSiNAug4gdeURDM1CpJQtFyL23NL9` | 305 | 475,793,801 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $71.45 | -1.40% 24h ↓ |
| Market cap | $42.34B | |
| Spot volume 24h | $2.28B | |
| DeFi TVL | $4.65B | +0.35% 1d / +2.94% 7d / -14.78% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $12.27B | |
| Stablecoin supply (all pegs) | $12.35B | |
| DEX volume 24h | $1.31B | +6.10% 1d |
| DEX volume 7d / 30d | $7.73B / $44.39B | |
| Fees + app revenue 24h | $7.41M | +5.36% 1d |
| Circulating supply | 592,650,108 SOL (92.81% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $167.00M | 12.70% |
| PumpSwap | $155.58M | 11.84% |
| Raydium AMM | $154.11M | 11.72% |
| Meteora DLMM | $139.31M | 10.60% |
| BisonFi | $131.44M | 10.00% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| - | [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) | 2026-12-02 |
| SIMD-676 | [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) | 2026-12-02 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-02 |
| SIMD-714 | [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) | 2026-12-02 |
| - | [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) | 2026-12-02 |
| - | [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) | 2026-12-02 |
| - | [Bump uuid and @actions/core](https://github.com/solana-foundation/solana-improvement-documents/pull/681) | 2026-12-02 |
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-02T22:40:37Z | Change |
|---|---|---|---|
| SOL price | $107 | $71 | -33.50% |
| DeFi TVL | $5.94B | $4.65B | -21.70% |
| Stablecoin supply | $15.97B | $12.27B | -23.21% |
| DEX volume 24h | $3.63B | $1.31B | -63.81% |
| Mean TPS | 3,288 | 2,061 | -37.30% |
| Active validators | 689 | 645 | -6.39% |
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
