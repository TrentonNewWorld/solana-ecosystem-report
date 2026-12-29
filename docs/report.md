# Solana Ecosystem Report

_Generated 2026-12-29T19:13:07Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-29T19:13:07Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.13s |
| Snapshots in history | 859 |
| Anomalies flagged | 3 (1 critical) |

## At a glance

- The network is processing **3,260 non-vote TPS** (3,260 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **637 active validators** (56 delinquent, holding 0.012% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.06** (+0.21% over 24h), market cap $35.24B.
- **DeFi TVL $4.05B** (+2.55% 7d, -11.77% 30d), against $12.46B of stablecoins settled on Solana.
- **$1.21B of DEX volume in 24h** across 161 protocols, generating $6.01M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent validators | 56 | 15 +/- 8.895 (median of last 858) | Delinquent validators is 56, 4.6 robust standard deviations above its recent median of 15 (+273.3%). |
| 🟠 warning | SOL price | 59.06 | $102 +/- $14 (median of last 851) | SOL price is $59, 3.1 robust standard deviations below its recent median of $102 (-41.9%). |
| 🟠 warning | Stablecoin supply | 12460366607.57 | $15,561,555,393 +/- $993,590,633 (median of last 858) | Stablecoin supply is $12,460,366,608, 3.1 robust standard deviations below its recent median of $15,561,555,393 (-19.9%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.2 |
| Current epoch | 1128 (48.86% complete) |
| Slot | 211,061 of 432,000 in epoch |
| Absolute slot | 487,507,061 |
| Block height | 465,506,066 |
| Lifetime transactions | 573,460,351,182 |
| TPS (now / mean / peak) | 3,316 / 3,260 / 3,846 |
| True TPS, non-vote (now / mean) | 3,316 / 3,260 |
| Slot time (mean / worst) | 0.217s / 0.225s |

Epoch 1128 has **220,939 slots remaining**, about **13h 19m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 637 / 56 (8.08% delinquent) |
| Total stake | 416,325,776 SOL |
| Delinquent stake | 49,170 SOL (0.012%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.14% / 25.34% |
| Commission (mean / median) | 13.45% / 5% |
| Zero-commission validators | 205 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,226,893 | 4.138% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,290,300 | 3.913% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,608,982 | 2.788% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,514,677 | 2.526% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,888,437 | 2.375% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,174,047 | 2.204% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,050,842 | 2.174% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,165,233 | 1.961% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,955,106 | 1.671% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,605,505 | 1.587% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 21,974 | 475,213,698 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 5,389 | 487,295,999 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,706 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,249 | 479,039,127 |
| `DzPT1ZWDeURdTj38QBSceWnrpYFxZRBLPRXmUgHVDAGR` | 2,421 | 487,295,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,795 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,467 | 484,255,508 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,366 | 473,903,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.06 | +0.21% 24h ↑ |
| Market cap | $35.24B | |
| Spot volume 24h | $1.39B | |
| DeFi TVL | $4.05B | +0.40% 1d / +2.55% 7d / -11.77% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.46B | |
| Stablecoin supply (all pegs) | $12.57B | |
| DEX volume 24h | $1.21B | +49.84% 1d |
| DEX volume 7d / 30d | $8.28B / $36.73B | |
| Fees + app revenue 24h | $6.01M | +18.23% 1d |
| Circulating supply | 596,800,989 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| PumpSwap | $175.58M | 14.52% |
| Raydium AMM | $150.74M | 12.47% |
| Orca DEX | $128.40M | 10.62% |
| BisonFi | $106.67M | 8.82% |
| Manifest Trade | $79.50M | 6.58% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-792 | [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) | 2026-12-26 |
| SIMD-385 | [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) | 2026-12-25 |
| SIMD-433 | [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) | 2026-12-25 |
| SIMD-791 | [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) | 2026-12-25 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) | 2026-12-24 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-21 |
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-29T19:13:07Z | Change |
|---|---|---|---|
| SOL price | $107 | $59 | -45.03% |
| DeFi TVL | $5.94B | $4.05B | -31.81% |
| Stablecoin supply | $15.97B | $12.46B | -22.00% |
| DEX volume 24h | $3.63B | $1.21B | -66.71% |
| Mean TPS | 3,288 | 3,260 | -0.85% |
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
