# Solana Ecosystem Report

_Generated 2026-12-24T01:24:04Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-24T01:24:04Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.95s |
| Snapshots in history | 823 |
| Anomalies flagged | 3 (0 critical) |

## At a glance

- The network is processing **1,746 non-vote TPS** (1,746 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **640 active validators** (50 delinquent, holding 0.036% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.07** (-0.34% over 24h), market cap $35.23B.
- **DeFi TVL $4.01B** (+4.25% 7d, -14.26% 30d), against $12.31B of stablecoins settled on Solana.
- **$1.38B of DEX volume in 24h** across 160 protocols, generating $6.47M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 50 | 15 +/- 8.895 (median of last 822) | Delinquent validators is 50, 3.9 robust standard deviations above its recent median of 15 (+233.3%). |
| 🟠 warning | SOL price | 59.07 | $102 +/- $12 (median of last 815) | SOL price is $59, 3.6 robust standard deviations below its recent median of $102 (-42.0%). |
| 🟠 warning | Stablecoin supply | 12311841600.98 | $15,597,581,958 +/- $880,024,158 (median of last 822) | Stablecoin supply is $12,311,841,601, 3.7 robust standard deviations below its recent median of $15,597,581,958 (-21.1%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1123 (18.04% complete) |
| Slot | 77,948 of 432,000 in epoch |
| Absolute slot | 485,213,948 |
| Block height | 463,215,169 |
| Lifetime transactions | 572,554,388,940 |
| TPS (now / mean / peak) | 1,988 / 1,746 / 2,486 |
| True TPS, non-vote (now / mean) | 1,988 / 1,746 |
| Slot time (mean / worst) | 0.216s / 0.22s |

Epoch 1123 has **354,052 slots remaining**, about **21h 14m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 640 / 50 (7.25% delinquent) |
| Total stake | 416,202,155 SOL |
| Delinquent stake | 150,405 SOL (0.036%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.02% / 25.06% |
| Commission (mean / median) | 14.12% / 5.0% |
| Zero-commission validators | 203 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,735,594 | 4.021% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,308,047 | 3.918% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,091,278 | 2.665% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,473,619 | 2.516% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,878,026 | 2.373% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,256,039 | 2.224% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,923,483 | 2.144% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,127,460 | 1.953% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,412 | 1.670% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,576,669 | 1.580% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `Defi89YpAhk3Gst1Jpsi3Nhj7yCu5HropESh37SQ2v9g` | 37,030 | 485,135,999 |
| `SyNdica7qx3njeVKNgXvV7KC1NjPYNS4fyb3NxgevLH` | 30,158 | 483,407,999 |
| `1oH9rfyrbKoP7ucJ1Zr2HLHmDU8N6G1G6dEuruFsSqy` | 25,460 | 483,407,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,028 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,561 | 481,068,629 |
| `9Ptvk2gRREDBhfxHuCtDZ4S18Tqqg2HTFxh2twR4MZ7T` | 4,100 | 485,210,747 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,735 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,259 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.07 | -0.34% 24h ↓ |
| Market cap | $35.23B | |
| Spot volume 24h | $2.91B | |
| DeFi TVL | $4.01B | -0.01% 1d / +4.25% 7d / -14.26% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.31B | |
| Stablecoin supply (all pegs) | $12.42B | |
| DEX volume 24h | $1.38B | -4.42% 1d |
| DEX volume 7d / 30d | $6.79B / $36.19B | |
| Fees + app revenue 24h | $6.47M | +1.54% 1d |
| Circulating supply | 596,527,704 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $174.00M | 12.57% |
| PumpSwap | $148.71M | 10.74% |
| BisonFi | $143.11M | 10.34% |
| Deriverse | $142.96M | 10.33% |
| Raydium AMM | $136.77M | 9.88% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) | 2026-12-24 |
| SIMD-791 | [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) | 2026-12-23 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-21 |
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |
| SIMD-568 | [SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) | 2026-12-08 |
| SIMD-714 | [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) | 2026-12-02 |
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-24T01:24:04Z | Change |
|---|---|---|---|
| SOL price | $107 | $59 | -45.02% |
| DeFi TVL | $5.94B | $4.01B | -32.46% |
| Stablecoin supply | $15.97B | $12.31B | -22.93% |
| DEX volume 24h | $3.63B | $1.38B | -61.89% |
| Mean TPS | 3,288 | 1,746 | -46.91% |
| Active validators | 689 | 640 | -7.11% |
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
