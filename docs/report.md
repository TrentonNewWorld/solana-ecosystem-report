# Solana Ecosystem Report

_Generated 2026-12-08T02:57:12Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-08T02:57:12Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.74s |
| Snapshots in history | 745 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,809 non-vote TPS** (1,809 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.213s**.
- **637 active validators** (37 delinquent, holding 0.041% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.16** (-3.93% over 24h), market cap $35.14B.
- **DeFi TVL $4.11B** (-12.39% 7d, -21.56% 30d), against $12.92B of stablecoins settled on Solana.
- **$1.38B of DEX volume in 24h** across 151 protocols, generating $6.29M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 37 | 13 +/- 5.93 (median of last 744) | Delinquent validators is 37, 4.0 robust standard deviations above its recent median of 13 (+184.6%). |
| 🟠 warning | SOL price | 59.16 | $103 +/- $10 (median of last 737) | SOL price is $59, 4.4 robust standard deviations below its recent median of $103 (-42.5%). |
| 🟠 warning | DeFi TVL | 4106166764 | $5,873,718,708 +/- $483,189,133 (median of last 743) | DeFi TVL is $4,106,166,764, 3.7 robust standard deviations below its recent median of $5,873,718,708 (-30.1%). |
| 🟠 warning | Stablecoin supply | 12918937278.72 | $15,692,615,393 +/- $726,211,472 (median of last 744) | Stablecoin supply is $12,918,937,279, 3.8 robust standard deviations below its recent median of $15,692,615,393 (-17.7%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1108 (40.56% complete) |
| Slot | 175,228 of 432,000 in epoch |
| Absolute slot | 478,831,228 |
| Block height | 456,840,014 |
| Lifetime transactions | 570,252,233,580 |
| TPS (now / mean / peak) | 1,171 / 1,809 / 2,529 |
| True TPS, non-vote (now / mean) | 1,171 / 1,809 |
| Slot time (mean / worst) | 0.213s / 0.219s |

Epoch 1108 has **256,772 slots remaining**, about **15h 11m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 637 / 37 (5.49% delinquent) |
| Total stake | 414,556,239 SOL |
| Delinquent stake | 168,158 SOL (0.041%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.93% / 24.82% |
| Commission (mean / median) | 13.37% / 5% |
| Zero-commission validators | 210 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,274,243 | 3.926% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,182,802 | 3.904% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,051,685 | 2.666% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,154,923 | 2.450% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,081,223 | 2.432% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,027,323 | 2.178% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,860,043 | 2.137% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,932,068 | 1.913% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,931,308 | 1.672% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,409,411 | 1.546% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,226 | 476,394,437 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,206 | 475,213,698 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,533 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` | 538 | 478,653,331 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 490 | 477,001,832 |
| `Ht7wK9baFqZe1SPAkQZWbBzrJWuwQvMWjjSozko1Z48t` | 379 | 478,407,419 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.16 | -3.93% 24h ↓ |
| Market cap | $35.14B | |
| Spot volume 24h | $4.06B | |
| DeFi TVL | $4.11B | -1.74% 1d / -12.39% 7d / -21.56% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.92B | |
| Stablecoin supply (all pegs) | $13.01B | |
| DEX volume 24h | $1.38B | +14.57% 1d |
| DEX volume 7d / 30d | $11.56B / $43.92B | |
| Fees + app revenue 24h | $6.29M | +9.92% 1d |
| Circulating supply | 593,811,401 SOL (92.94% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $241.34M | 17.54% |
| BisonFi | $171.58M | 12.47% |
| Raydium AMM | $167.36M | 12.16% |
| PumpSwap | $158.09M | 11.49% |
| Meteora DLMM | $122.75M | 8.92% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-08 |
| SIMD-568 | [SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) | 2026-12-08 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-07 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-03 |
| - | [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) | 2026-12-03 |
| SIMD-714 | [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) | 2026-12-02 |
| - | [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) | 2026-12-02 |
| - | [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) | 2026-12-02 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-08T02:57:12Z | Change |
|---|---|---|---|
| SOL price | $107 | $59 | -44.94% |
| DeFi TVL | $5.94B | $4.11B | -30.93% |
| Stablecoin supply | $15.97B | $12.92B | -19.13% |
| DEX volume 24h | $3.63B | $1.38B | -62.11% |
| Mean TPS | 3,288 | 1,809 | -44.97% |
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
