# Solana Ecosystem Report

_Generated 2027-01-02T17:33:42Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2027-01-02T17:33:42Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.64s |
| Snapshots in history | 882 |
| Anomalies flagged | 2 (0 critical) |

## At a glance

- The network is processing **2,852 non-vote TPS** (2,852 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **636 active validators** (58 delinquent, holding 0.016% of stake). It takes **17 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.17** (-6.58% over 24h), market cap $34.12B.
- **DeFi TVL $3.95B** (-3.82% 7d, -15.35% 30d), against $12.19B of stablecoins settled on Solana.
- **$1.05B of DEX volume in 24h** across 160 protocols, generating $5.88M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 58 | 16 +/- 10.38 (median of last 881) | Delinquent validators is 58, 4.0 robust standard deviations above its recent median of 16 (+262.5%). |
| 🟠 warning | Stablecoin supply | 12186860424.56 | $15,538,906,230 +/- $1,044,954,146 (median of last 881) | Stablecoin supply is $12,186,860,425, 3.2 robust standard deviations below its recent median of $15,538,906,230 (-21.6%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.2 |
| Current epoch | 1132 (12.43% complete) |
| Slot | 53,708 of 432,000 in epoch |
| Absolute slot | 489,077,708 |
| Block height | 467,075,992 |
| Lifetime transactions | 574,307,689,637 |
| TPS (now / mean / peak) | 2,345 / 2,852 / 3,772 |
| True TPS, non-vote (now / mean) | 2,345 / 2,852 |
| Slot time (mean / worst) | 0.216s / 0.221s |

Epoch 1132 has **378,292 slots remaining**, about **22h 41m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 636 / 58 (8.36% delinquent) |
| Total stake | 417,697,829 SOL |
| Delinquent stake | 66,213 SOL (0.016%) |
| Nakamoto coefficient | 17 |
| Top 1 / top 10 stake share | 4.15% / 25.30% |
| Commission (mean / median) | 13.62% / 5.0% |
| Zero-commission validators | 204 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,332,043 | 4.149% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,179,260 | 3.873% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,641,523 | 2.787% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,525,284 | 2.520% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,926,125 | 2.376% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,228,391 | 2.209% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,035,625 | 2.163% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,228,680 | 1.970% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,959,414 | 1.666% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,633,546 | 1.588% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 21,962 | 475,213,698 |
| `kyvvvkDpDCtSxQMPhzRhmv14DgUBVEGGzn8Dnb8ircP` | 13,750 | 487,567,327 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 5,413 | 487,295,999 |
| `9Ptvk2gRREDBhfxHuCtDZ4S18Tqqg2HTFxh2twR4MZ7T` | 4,101 | 488,166,856 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,702 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,249 | 479,039,127 |
| `DzPT1ZWDeURdTj38QBSceWnrpYFxZRBLPRXmUgHVDAGR` | 1,964 | 487,295,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,795 | 480,383,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,443 | 484,255,508 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,166 | 477,545,723 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.17 | -6.58% 24h ↓ |
| Market cap | $34.12B | |
| Spot volume 24h | $1.99B | |
| DeFi TVL | $3.95B | -2.98% 1d / -3.82% 7d / -15.35% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.19B | |
| Stablecoin supply (all pegs) | $12.30B | |
| DEX volume 24h | $1.05B | -23.61% 1d |
| DEX volume 7d / 30d | $7.74B / $36.90B | |
| Fees + app revenue 24h | $5.88M | -9.90% 1d |
| Circulating supply | 597,054,635 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Deriverse | $164.38M | 15.63% |
| Orca DEX | $149.37M | 14.20% |
| Raydium AMM | $144.59M | 13.75% |
| PumpSwap | $122.42M | 11.64% |
| Manifest Trade | $115.39M | 10.97% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-706 | [Amend SIMD-0706: clarify that ExtendProgram and core program migrations are unaffected](https://github.com/solana-foundation/solana-improvement-documents/pull/800) | 2026-12-31 |
| - | [SIMD-XXXX: Native Signer Policy](https://github.com/solana-foundation/solana-improvement-documents/pull/798) _(draft)_ | 2026-12-30 |
| SIMD-792 | [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) | 2026-12-26 |
| SIMD-385 | [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) | 2026-12-25 |
| SIMD-433 | [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) | 2026-12-25 |
| SIMD-791 | [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) | 2026-12-25 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) | 2026-12-24 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-21 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v5.0.0-beta.0`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) | Release v5.0.0-beta.0 | 2026-12-23 |
| [`v4.5.2`](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) | Release v4.5.2 | 2026-12-22 |
| [`v4.5.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | Release v4.5.1 | 2026-12-16 |
| [`v4.5.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | Release v4.5.0 | 2026-12-08 |
| [`v5.0.0-alpha.2`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | Release v5.0.0-alpha.2 | 2026-12-08 |
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2027-01-02T17:33:42Z | Change |
|---|---|---|---|
| SOL price | $107 | $57 | -46.79% |
| DeFi TVL | $5.94B | $3.95B | -33.56% |
| Stablecoin supply | $15.97B | $12.19B | -23.71% |
| DEX volume 24h | $3.63B | $1.05B | -71.05% |
| Mean TPS | 3,288 | 2,852 | -13.25% |
| Active validators | 689 | 636 | -7.69% |
| Nakamoto coefficient | 18 | 17 | -5.56% |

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
