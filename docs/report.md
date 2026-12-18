# Solana Ecosystem Report

_Generated 2026-12-18T00:29:49Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-18T00:29:49Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.9s |
| Snapshots in history | 780 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **2,254 non-vote TPS** (2,254 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.218s**.
- **639 active validators** (44 delinquent, holding 0.012% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $56.45** (+4.08% over 24h), market cap $33.63B.
- **DeFi TVL $3.95B** (-1.86% 7d, -18.43% 30d), against $12.66B of stablecoins settled on Solana.
- **$1.14B of DEX volume in 24h** across 156 protocols, generating $6.02M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 44 | 14 +/- 7.413 (median of last 779) | Delinquent validators is 44, 4.0 robust standard deviations above its recent median of 14 (+214.3%). |
| 🟠 warning | SOL price | 56.45 | $102 +/- $11 (median of last 772) | SOL price is $56, 4.3 robust standard deviations below its recent median of $102 (-44.8%). |
| 🟠 warning | DeFi TVL | 3953483731 | $5,856,168,769 +/- $544,632,321 (median of last 778) | DeFi TVL is $3,953,483,731, 3.5 robust standard deviations below its recent median of $5,856,168,769 (-32.5%). |
| 🟠 warning | Stablecoin supply | 12658136081.68 | $15,658,386,638 +/- $789,501,436 (median of last 779) | Stablecoin supply is $12,658,136,082, 3.8 robust standard deviations below its recent median of $15,658,386,638 (-19.2%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1117 (60.63% complete) |
| Slot | 261,927 of 432,000 in epoch |
| Absolute slot | 482,805,927 |
| Block height | 460,807,752 |
| Lifetime transactions | 571,700,360,368 |
| TPS (now / mean / peak) | 2,383 / 2,254 / 3,253 |
| True TPS, non-vote (now / mean) | 2,383 / 2,254 |
| Slot time (mean / worst) | 0.218s / 0.225s |

Epoch 1117 has **170,073 slots remaining**, about **10h 17m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 639 / 44 (6.44% delinquent) |
| Total stake | 413,133,586 SOL |
| Delinquent stake | 50,206 SOL (0.012%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.00% / 25.14% |
| Commission (mean / median) | 13.69% / 5% |
| Zero-commission validators | 205 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,516,919 | 3.998% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,375,158 | 3.964% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,059,286 | 2.677% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,366,289 | 2.509% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,980,527 | 2.416% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,151,826 | 2.215% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,907,483 | 2.156% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,073,209 | 1.954% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,932,691 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,498,498 | 1.573% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,120 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,562 | 481,068,629 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,282 | 479,039,127 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 2,465 | 473,903,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 2,331 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,532 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3zH61eoL7aL626arSqKEbfsx2kPb6P3WFU9ERUWciPSq` | 905 | 315,605,349 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` | 526 | 478,653,331 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $56.45 | +4.08% 24h ↑ |
| Market cap | $33.63B | |
| Spot volume 24h | $2.28B | |
| DeFi TVL | $3.95B | +0.00% 1d / -1.86% 7d / -18.43% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.66B | |
| Stablecoin supply (all pegs) | $12.76B | |
| DEX volume 24h | $1.14B | +6.26% 1d |
| DEX volume 7d / 30d | $6.74B / $40.51B | |
| Fees + app revenue 24h | $6.02M | +2.85% 1d |
| Circulating supply | 595,652,306 SOL (93.15% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $152.12M | 13.39% |
| Raydium AMM | $147.48M | 12.99% |
| BisonFi | $130.05M | 11.45% |
| PumpSwap | $127.50M | 11.23% |
| Meteora DLMM | $110.31M | 9.71% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-558 | [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) | 2026-12-17 |
| SIMD-772 | [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) | 2026-12-17 |
| SIMD-676 | [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) | 2026-12-17 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-17 |
| SIMD-630 | [SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) | 2026-12-15 |
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-12-12 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |
| SIMD-326 | [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) | 2026-12-09 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v4.5.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | Release v4.5.1 | 2026-12-16 |
| [`v4.5.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | Release v4.5.0 | 2026-12-08 |
| [`v5.0.0-alpha.2`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | Release v5.0.0-alpha.2 | 2026-12-08 |
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |
| [`v4.4.2`](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | Release v4.4.2 | 2026-11-27 |
| [`v4.5.0-rc.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | Release v4.5.0-rc.0 | 2026-11-25 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-18T00:29:49Z | Change |
|---|---|---|---|
| SOL price | $107 | $56 | -47.46% |
| DeFi TVL | $5.94B | $3.95B | -33.49% |
| Stablecoin supply | $15.97B | $12.66B | -20.76% |
| DEX volume 24h | $3.63B | $1.14B | -68.73% |
| Mean TPS | 3,288 | 2,254 | -31.45% |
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
