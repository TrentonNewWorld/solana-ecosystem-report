# Solana Ecosystem Report

_Generated 2026-12-09T18:53:46Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-09T18:53:46Z` |
| Sources healthy | 8 of 8 |
| Collection time | 8.34s |
| Snapshots in history | 751 |
| Anomalies flagged | 5 (1 critical) |

## At a glance

- The network is processing **1,973 non-vote TPS** (1,973 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **635 active validators** (39 delinquent, holding 0.522% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $62.31** (+2.71% over 24h), market cap $36.99B.
- **DeFi TVL $4.35B** (-7.42% 7d, -15.42% 30d), against $13.01B of stablecoins settled on Solana.
- **$1.04B of DEX volume in 24h** across 153 protocols, generating $5.86M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent stake | 0.522 | 0.038% +/- 0.044% (median of last 750) | Delinquent stake is 0.522%, 11.1 robust standard deviations above its recent median of 0.038% (+1255.8%). |
| 🟠 warning | Delinquent validators | 39 | 13.5 +/- 6.672 (median of last 750) | Delinquent validators is 39, 3.8 robust standard deviations above its recent median of 13.5 (+188.9%). |
| 🟠 warning | SOL price | 62.31 | $103 +/- $10 (median of last 743) | SOL price is $62, 4.0 robust standard deviations below its recent median of $103 (-39.3%). |
| 🟠 warning | DeFi TVL | 4353450208 | $5,869,819,224 +/- $500,803,846 (median of last 749) | DeFi TVL is $4,353,450,208, 3.0 robust standard deviations below its recent median of $5,869,819,224 (-25.8%). |
| 🟠 warning | Stablecoin supply | 13011271173.46 | $15,682,514,276 +/- $741,187,182 (median of last 750) | Stablecoin supply is $13,011,271,173, 3.6 robust standard deviations below its recent median of $15,682,514,276 (-17.0%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1109 (96.44% complete) |
| Slot | 416,601 of 432,000 in epoch |
| Absolute slot | 479,504,601 |
| Block height | 457,512,713 |
| Lifetime transactions | 570,471,493,287 |
| TPS (now / mean / peak) | 1,702 / 1,973 / 2,725 |
| True TPS, non-vote (now / mean) | 1,702 / 1,973 |
| Slot time (mean / worst) | 0.214s / 0.221s |

Epoch 1109 has **15,399 slots remaining**, about **54m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 635 / 39 (5.79% delinquent) |
| Total stake | 412,795,475 SOL |
| Delinquent stake | 2,153,225 SOL (0.522%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.94% / 25.07% |
| Commission (mean / median) | 13.58% / 5% |
| Zero-commission validators | 206 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,257,790 | 3.938% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,202,296 | 3.925% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,349,123 | 2.749% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,218,770 | 2.476% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,157,192 | 2.461% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,023,233 | 2.186% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,889,432 | 2.153% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,941,890 | 1.924% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 7,033,699 | 1.704% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,421,685 | 1.556% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `H43AYFsvhNuALQieHpLXefp1ECgEBT6oVnS4EcTsC25C` | 1,929,481 | 479,502,997 |
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,226 | 479,497,721 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 37,297 | 479,290,266 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,177 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 18,750 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,533 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $62.31 | +2.71% 24h ↑ |
| Market cap | $36.99B | |
| Spot volume 24h | $3.23B | |
| DeFi TVL | $4.35B | +5.95% 1d / -7.42% 7d / -15.42% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $13.01B | |
| Stablecoin supply (all pegs) | $13.11B | |
| DEX volume 24h | $1.04B | -27.83% 1d |
| DEX volume 7d / 30d | $11.96B / $44.58B | |
| Fees + app revenue 24h | $5.86M | -7.82% 1d |
| Circulating supply | 593,865,977 SOL (92.94% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $197.37M | 19.03% |
| Meteora DLMM | $140.87M | 13.58% |
| Raydium AMM | $124.49M | 12.00% |
| BisonFi | $119.30M | 11.50% |
| PumpSwap | $104.90M | 10.12% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-09 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-09 |
| SIMD-568 | [SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) | 2026-12-08 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-07 |
| - | [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) | 2026-12-03 |
| SIMD-714 | [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) | 2026-12-02 |
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-01 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v4.5.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | Release v4.5.0 | 2026-12-08 |
| [`v5.0.0-alpha.2`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | Release v5.0.0-alpha.2 | 2026-12-08 |
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |
| [`v4.4.2`](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | Release v4.4.2 | 2026-11-27 |
| [`v4.5.0-rc.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | Release v4.5.0-rc.0 | 2026-11-25 |
| [`v5.0.0-alpha.1`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.1) | Release v5.0.0-alpha.1 | 2026-11-19 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-09T18:53:46Z | Change |
|---|---|---|---|
| SOL price | $107 | $62 | -42.00% |
| DeFi TVL | $5.94B | $4.35B | -26.77% |
| Stablecoin supply | $15.97B | $13.01B | -18.55% |
| DEX volume 24h | $3.63B | $1.04B | -71.45% |
| Mean TPS | 3,288 | 1,973 | -40.00% |
| Active validators | 689 | 635 | -7.84% |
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
