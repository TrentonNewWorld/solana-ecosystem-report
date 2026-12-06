# Solana Ecosystem Report

_Generated 2026-12-06T14:20:30Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-06T14:20:30Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.95s |
| Snapshots in history | 739 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **1,682 non-vote TPS** (1,682 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **639 active validators** (35 delinquent, holding 0.059% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $60.78** (+7.97% over 24h), market cap $36.06B.
- **DeFi TVL $4.10B** (-9.89% 7d, -22.15% 30d), against $11.77B of stablecoins settled on Solana.
- **$2.23B of DEX volume in 24h** across 151 protocols, generating $6.79M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 11768198656.5 | $15,697,685,751 +/- $710,125,069 (median of last 738) | Stablecoin supply is $11,768,198,656, 5.5 robust standard deviations below its recent median of $15,697,685,751 (-25.0%). |
| 🟠 warning | Delinquent validators | 35 | 13 +/- 5.93 (median of last 738) | Delinquent validators is 35, 3.7 robust standard deviations above its recent median of 13 (+169.2%). |
| 🟠 warning | SOL price | 60.78 | $103 +/- $10 (median of last 731) | SOL price is $61, 4.3 robust standard deviations below its recent median of $103 (-40.9%). |
| 🟠 warning | DeFi TVL | 4095366334 | $5,876,814,208 +/- $470,138,999 (median of last 737) | DeFi TVL is $4,095,366,334, 3.8 robust standard deviations below its recent median of $5,876,814,208 (-30.3%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1106 (97.48% complete) |
| Slot | 421,124 of 432,000 in epoch |
| Absolute slot | 478,213,124 |
| Block height | 456,222,291 |
| Lifetime transactions | 570,007,766,945 |
| TPS (now / mean / peak) | 1,570 / 1,682 / 2,711 |
| True TPS, non-vote (now / mean) | 1,570 / 1,682 |
| Slot time (mean / worst) | 0.214s / 0.219s |

Epoch 1106 has **10,876 slots remaining**, about **38m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 639 / 35 (5.19% delinquent) |
| Total stake | 416,118,878 SOL |
| Delinquent stake | 247,335 SOL (0.059%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.93% / 24.76% |
| Commission (mean / median) | 13.37% / 5% |
| Zero-commission validators | 209 |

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
| `MJnfCZPZFDjKVMDSiNAug4gdeURDM1CpJQtFyL23NL9` | 305 | 475,793,801 |
| `MicobSZgB9CZNvmnFSYbEtMjy7CUui5o6P3XoGTwZC5` | 238 | 475,735,457 |
| `J6KaKtLRj7eQGuVVL2CAz1AS9kDxsrmej9QbYkEtsiAD` | 214 | 476,977,981 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $60.78 | +7.97% 24h ↑ |
| Market cap | $36.06B | |
| Spot volume 24h | $5.77B | |
| DeFi TVL | $4.10B | +3.52% 1d / -9.89% 7d / -22.15% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $11.77B | |
| Stablecoin supply (all pegs) | $11.87B | |
| DEX volume 24h | $2.23B | -5.40% 1d |
| DEX volume 7d / 30d | $11.79B / $44.26B | |
| Fees + app revenue 24h | $6.79M | -21.18% 1d |
| Circulating supply | 593,056,878 SOL (92.84% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| BisonFi | $327.56M | 14.69% |
| Orca DEX | $289.85M | 13.00% |
| Meteora DLMM | $219.99M | 9.87% |
| Scorch | $185.75M | 8.33% |
| Raydium AMM | $165.47M | 7.42% |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-06T14:20:30Z | Change |
|---|---|---|---|
| SOL price | $107 | $61 | -43.43% |
| DeFi TVL | $5.94B | $4.10B | -31.11% |
| Stablecoin supply | $15.97B | $11.77B | -26.33% |
| DEX volume 24h | $3.63B | $2.23B | -38.62% |
| Mean TPS | 3,288 | 1,682 | -48.84% |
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
