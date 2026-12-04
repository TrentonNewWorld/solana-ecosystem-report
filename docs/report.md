# Solana Ecosystem Report

_Generated 2026-12-04T01:58:00Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-04T01:58:00Z` |
| Sources healthy | 8 of 8 |
| Collection time | 11.25s |
| Snapshots in history | 727 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **2,068 non-vote TPS** (2,068 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **639 active validators** (34 delinquent, holding 0.088% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $68.86** (-3.40% over 24h), market cap $40.83B.
- **DeFi TVL $4.46B** (-3.63% 7d, -17.21% 30d), against $11.71B of stablecoins settled on Solana.
- **$1.89B of DEX volume in 24h** across 150 protocols, generating $9.27M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 11706768141.84 | $15,733,294,494 +/- $655,672,996 (median of last 726) | Stablecoin supply is $11,706,768,142, 6.1 robust standard deviations below its recent median of $15,733,294,494 (-25.6%). |
| 🟠 warning | Delinquent validators | 34 | 13 +/- 5.93 (median of last 726) | Delinquent validators is 34, 3.5 robust standard deviations above its recent median of 13 (+161.5%). |
| 🟠 warning | SOL price | 68.86 | $103 +/- $9 (median of last 719) | SOL price is $69, 3.7 robust standard deviations below its recent median of $103 (-33.2%). |
| 🟠 warning | DeFi TVL | 4459715613 | $5,882,718,074 +/- $446,097,951 (median of last 725) | DeFi TVL is $4,459,715,613, 3.2 robust standard deviations below its recent median of $5,882,718,074 (-24.2%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1104 (62.35% complete) |
| Slot | 269,354 of 432,000 in epoch |
| Absolute slot | 477,197,354 |
| Block height | 455,208,100 |
| Lifetime transactions | 569,589,089,247 |
| TPS (now / mean / peak) | 1,666 / 2,068 / 3,089 |
| True TPS, non-vote (now / mean) | 1,666 / 2,068 |
| Slot time (mean / worst) | 0.214s / 0.218s |

Epoch 1104 has **162,646 slots remaining**, about **9h 40m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 639 / 34 (5.05% delinquent) |
| Total stake | 422,585,461 SOL |
| Delinquent stake | 372,429 SOL (0.088%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.97% / 24.93% |
| Commission (mean / median) | 13.2% / 5% |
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
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,227 | 476,394,437 |
| `BaHDa4q6kQDggCKwx24p3zut5pZANjVavYPKmwx3vEu4` | 88,810 | 0 |
| `6XPxXV2VZMNqSquPUF3bjnGt5u8R884A9UVYS6jv8g5f` | 35,466 | 474,335,999 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 34,682 | 475,199,999 |
| `Gar9q7Ru2sKfVxFnR5xmV8GieJeUSTp7Uf3ixai9BQKS` | 30,084 | 477,082,431 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,469 | 475,213,698 |
| `9hHEiSDTz9LeA4B4N2tJp6SPchwWZbV1X7zWN8hYoMhb` | 24,003 | 477,077,995 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 491 | 477,001,832 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $68.86 | -3.40% 24h ↓ |
| Market cap | $40.83B | |
| Spot volume 24h | $9.57B | |
| DeFi TVL | $4.46B | -0.27% 1d / -3.63% 7d / -17.21% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $11.71B | |
| Stablecoin supply (all pegs) | $11.79B | |
| DEX volume 24h | $1.89B | +62.18% 1d |
| DEX volume 7d / 30d | $7.85B / $43.07B | |
| Fees + app revenue 24h | $9.27M | +29.91% 1d |
| Circulating supply | 592,947,411 SOL (92.84% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $543.34M | 28.79% |
| Raydium AMM | $257.93M | 13.67% |
| PumpSwap | $160.89M | 8.52% |
| BisonFi | $148.25M | 7.85% |
| Meteora DLMM | $146.28M | 7.75% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-580 | [SAFU (SIMD-0580) — Quantum-Resistant Token](https://github.com/solana-foundation/solana-improvement-documents/pull/754) | 2026-12-04 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-03 |
| - | [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) | 2026-12-03 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-04T01:58:00Z | Change |
|---|---|---|---|
| SOL price | $107 | $69 | -35.91% |
| DeFi TVL | $5.94B | $4.46B | -24.98% |
| Stablecoin supply | $15.97B | $11.71B | -26.71% |
| DEX volume 24h | $3.63B | $1.89B | -48.04% |
| Mean TPS | 3,288 | 2,068 | -37.10% |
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
