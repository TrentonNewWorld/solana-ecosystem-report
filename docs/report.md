# Solana Ecosystem Report

_Generated 2027-01-02T03:42:50Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2027-01-02T03:42:50Z` |
| Sources healthy | 8 of 8 |
| Collection time | 11.66s |
| Snapshots in history | 879 |
| Anomalies flagged | 2 (0 critical) |

## At a glance

- The network is processing **2,757 non-vote TPS** (2,757 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **636 active validators** (58 delinquent, holding 0.024% of stake). It takes **17 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $58.1** (-3.17% over 24h), market cap $34.69B.
- **DeFi TVL $4.01B** (-2.36% 7d, -14.06% 30d), against $12.27B of stablecoins settled on Solana.
- **$1.20B of DEX volume in 24h** across 160 protocols, generating $5.97M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 58 | 16 +/- 10.38 (median of last 878) | Delinquent validators is 58, 4.0 robust standard deviations above its recent median of 16 (+262.5%). |
| 🟠 warning | Stablecoin supply | 12267430602.85 | $15,540,685,045 +/- $1,041,937,344 (median of last 878) | Stablecoin supply is $12,267,430,603, 3.1 robust standard deviations below its recent median of $15,540,685,045 (-21.1%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.2 |
| Current epoch | 1131 (59.03% complete) |
| Slot | 255,000 of 432,000 in epoch |
| Absolute slot | 488,847,000 |
| Block height | 466,845,355 |
| Lifetime transactions | 574,189,124,013 |
| TPS (now / mean / peak) | 2,729 / 2,757 / 3,466 |
| True TPS, non-vote (now / mean) | 2,729 / 2,757 |
| Slot time (mean / worst) | 0.216s / 0.221s |

Epoch 1131 has **177,000 slots remaining**, about **10h 37m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 636 / 58 (8.36% delinquent) |
| Total stake | 416,574,744 SOL |
| Delinquent stake | 100,113 SOL (0.024%) |
| Nakamoto coefficient | 17 |
| Top 1 / top 10 stake share | 4.16% / 25.34% |
| Commission (mean / median) | 13.77% / 5.0% |
| Zero-commission validators | 204 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,311,812 | 4.156% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,165,152 | 3.880% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,608,577 | 2.787% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,494,489 | 2.519% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,924,810 | 2.382% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,232,012 | 2.216% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,033,637 | 2.169% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,217,889 | 1.973% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,958,563 | 1.670% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,619,966 | 1.589% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `6QEfJ9JkeWXjjfKyteWVzucq57nGeUvLbZa6kwR5crWC` | 31,785 | 0 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 21,962 | 475,213,698 |
| `kyvvvkDpDCtSxQMPhzRhmv14DgUBVEGGzn8Dnb8ircP` | 15,755 | 487,567,327 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 5,413 | 487,295,999 |
| `9Ptvk2gRREDBhfxHuCtDZ4S18Tqqg2HTFxh2twR4MZ7T` | 4,101 | 488,166,856 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,702 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,249 | 479,039,127 |
| `DzPT1ZWDeURdTj38QBSceWnrpYFxZRBLPRXmUgHVDAGR` | 2,187 | 487,295,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,795 | 480,383,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,443 | 484,255,508 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $58.1 | -3.17% 24h ↓ |
| Market cap | $34.69B | |
| Spot volume 24h | $1.85B | |
| DeFi TVL | $4.01B | -0.81% 1d / -2.36% 7d / -14.06% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.27B | |
| Stablecoin supply (all pegs) | $12.38B | |
| DEX volume 24h | $1.20B | -12.75% 1d |
| DEX volume 7d / 30d | $7.25B / $36.41B | |
| Fees + app revenue 24h | $5.97M | -8.45% 1d |
| Circulating supply | 596,999,888 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| BisonFi | $150.90M | 12.56% |
| Raydium AMM | $145.03M | 12.07% |
| Orca DEX | $131.45M | 10.94% |
| PumpSwap | $122.42M | 10.19% |
| Meteora DLMM | $113.59M | 9.46% |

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

| Metric | 2026-08-28T06:17:33Z | 2027-01-02T03:42:50Z | Change |
|---|---|---|---|
| SOL price | $107 | $58 | -45.92% |
| DeFi TVL | $5.94B | $4.01B | -32.55% |
| Stablecoin supply | $15.97B | $12.27B | -23.20% |
| DEX volume 24h | $3.63B | $1.20B | -66.93% |
| Mean TPS | 3,288 | 2,757 | -16.13% |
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
