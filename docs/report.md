# Solana Ecosystem Report

_Generated 2026-12-18T06:30:27Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-18T06:30:27Z` |
| Sources healthy | 8 of 8 |
| Collection time | 14.89s |
| Snapshots in history | 782 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,570 non-vote TPS** (1,570 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.218s**.
- **638 active validators** (45 delinquent, holding 0.012% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $55.78** (+0.22% over 24h), market cap $33.23B.
- **DeFi TVL $3.89B** (-3.49% 7d, -19.79% 30d), against $12.69B of stablecoins settled on Solana.
- **$1.08B of DEX volume in 24h** across 156 protocols, generating $6.22M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 45 | 14 +/- 7.413 (median of last 781) | Delinquent validators is 45, 4.2 robust standard deviations above its recent median of 14 (+221.4%). |
| 🟠 warning | SOL price | 55.78 | $102 +/- $11 (median of last 774) | SOL price is $56, 4.3 robust standard deviations below its recent median of $102 (-45.4%). |
| 🟠 warning | DeFi TVL | 3887808227 | $5,855,536,354 +/- $548,475,273 (median of last 780) | DeFi TVL is $3,887,808,227, 3.6 robust standard deviations below its recent median of $5,855,536,354 (-33.6%). |
| 🟠 warning | Stablecoin supply | 12686005603.44 | $15,653,207,692 +/- $785,149,241 (median of last 781) | Stablecoin supply is $12,686,005,603, 3.8 robust standard deviations below its recent median of $15,653,207,692 (-19.0%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1117 (83.65% complete) |
| Slot | 361,359 of 432,000 in epoch |
| Absolute slot | 482,905,359 |
| Block height | 460,907,172 |
| Lifetime transactions | 571,734,612,846 |
| TPS (now / mean / peak) | 1,301 / 1,570 / 2,142 |
| True TPS, non-vote (now / mean) | 1,301 / 1,570 |
| Slot time (mean / worst) | 0.218s / 0.226s |

Epoch 1117 has **70,641 slots remaining**, about **4h 16m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 638 / 45 (6.59% delinquent) |
| Total stake | 413,133,586 SOL |
| Delinquent stake | 50,209 SOL (0.012%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.00% / 25.14% |
| Commission (mean / median) | 13.56% / 5.0% |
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
| SOL price | $55.78 | +0.22% 24h ↑ |
| Market cap | $33.23B | |
| Spot volume 24h | $2.36B | |
| DeFi TVL | $3.89B | +0.95% 1d / -3.49% 7d / -19.79% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.69B | |
| Stablecoin supply (all pegs) | $12.79B | |
| DEX volume 24h | $1.08B | -4.88% 1d |
| DEX volume 7d / 30d | $6.16B / $39.53B | |
| Fees + app revenue 24h | $6.22M | +3.41% 1d |
| Circulating supply | 595,652,212 SOL (93.15% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $151.58M | 14.03% |
| Raydium AMM | $132.32M | 12.25% |
| BisonFi | $130.05M | 12.04% |
| PumpSwap | $111.13M | 10.29% |
| Meteora DLMM | $110.31M | 10.21% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-18 |
| SIMD-558 | [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) | 2026-12-17 |
| SIMD-772 | [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) | 2026-12-17 |
| SIMD-676 | [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) | 2026-12-17 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-18T06:30:27Z | Change |
|---|---|---|---|
| SOL price | $107 | $56 | -48.08% |
| DeFi TVL | $5.94B | $3.89B | -34.60% |
| Stablecoin supply | $15.97B | $12.69B | -20.58% |
| DEX volume 24h | $3.63B | $1.08B | -70.25% |
| Mean TPS | 3,288 | 1,570 | -52.23% |
| Active validators | 689 | 638 | -7.40% |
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
