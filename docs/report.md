# Solana Ecosystem Report

_Generated 2026-12-31T22:38:15Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-31T22:38:15Z` |
| Sources healthy | 8 of 8 |
| Collection time | 9.22s |
| Snapshots in history | 872 |
| Anomalies flagged | 2 (0 critical) |

## At a glance

- The network is processing **2,351 non-vote TPS** (2,351 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **637 active validators** (56 delinquent, holding 0.034% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $60.25** (+0.60% over 24h), market cap $35.97B.
- **DeFi TVL $4.05B** (+0.69% 7d, -13.62% 30d), against $12.33B of stablecoins settled on Solana.
- **$1.25B of DEX volume in 24h** across 160 protocols, generating $6.16M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 56 | 16 +/- 10.38 (median of last 871) | Delinquent validators is 56, 3.9 robust standard deviations above its recent median of 16 (+250.0%). |
| 🟠 warning | Stablecoin supply | 12329450586.37 | $15,551,053,741 +/- $1,021,162,694 (median of last 871) | Stablecoin supply is $12,329,450,586, 3.2 robust standard deviations below its recent median of $15,551,053,741 (-20.7%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.2 |
| Current epoch | 1130 (46.93% complete) |
| Slot | 202,759 of 432,000 in epoch |
| Absolute slot | 488,362,759 |
| Block height | 466,361,335 |
| Lifetime transactions | 573,930,007,597 |
| TPS (now / mean / peak) | 2,356 / 2,351 / 3,675 |
| True TPS, non-vote (now / mean) | 2,356 / 2,351 |
| Slot time (mean / worst) | 0.217s / 0.222s |

Epoch 1130 has **229,241 slots remaining**, about **13h 49m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 637 / 56 (8.08% delinquent) |
| Total stake | 416,529,036 SOL |
| Delinquent stake | 142,854 SOL (0.034%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.15% / 25.26% |
| Commission (mean / median) | 13.59% / 5% |
| Zero-commission validators | 206 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,295,942 | 4.152% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,157,164 | 3.879% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,533,974 | 2.769% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,440,317 | 2.507% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,892,609 | 2.375% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,207,546 | 2.211% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,909,570 | 2.139% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,202,424 | 1.969% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,957,718 | 1.670% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,614,213 | 1.588% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `kyvvvkDpDCtSxQMPhzRhmv14DgUBVEGGzn8Dnb8ircP` | 68,462 | 487,567,327 |
| `BSGMtRHy9qvsPbUKtT8yqd7nNqn2urTcSMVUgzj9zJVd` | 23,345 | 487,828,588 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 21,962 | 475,213,698 |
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
| SOL price | $60.25 | +0.60% 24h ↑ |
| Market cap | $35.97B | |
| Spot volume 24h | $3.23B | |
| DeFi TVL | $4.05B | -0.74% 1d / +0.69% 7d / -13.62% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.33B | |
| Stablecoin supply (all pegs) | $12.44B | |
| DEX volume 24h | $1.25B | +9.65% 1d |
| DEX volume 7d / 30d | $7.97B / $36.99B | |
| Fees + app revenue 24h | $6.16M | -2.08% 1d |
| Circulating supply | 596,906,233 SOL (93.23% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $209.49M | 16.76% |
| Raydium AMM | $167.73M | 13.42% |
| PumpSwap | $150.84M | 12.07% |
| BisonFi | $131.80M | 10.54% |
| Manifest Trade | $127.51M | 10.20% |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-31T22:38:15Z | Change |
|---|---|---|---|
| SOL price | $107 | $60 | -43.92% |
| DeFi TVL | $5.94B | $4.05B | -31.90% |
| Stablecoin supply | $15.97B | $12.33B | -22.82% |
| DEX volume 24h | $3.63B | $1.25B | -65.59% |
| Mean TPS | 3,288 | 2,351 | -28.50% |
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
