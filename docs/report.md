# Solana Ecosystem Report

_Generated 2026-12-24T19:29:42Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-24T19:29:42Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.94s |
| Snapshots in history | 827 |
| Anomalies flagged | 3 (0 critical) |

## At a glance

- The network is processing **1,814 non-vote TPS** (1,814 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **641 active validators** (49 delinquent, holding 0.035% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.93** (+1.13% over 24h), market cap $35.74B.
- **DeFi TVL $4.09B** (+6.20% 7d, -12.67% 30d), against $12.39B of stablecoins settled on Solana.
- **$1.24B of DEX volume in 24h** across 161 protocols, generating $6.40M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 49 | 15 +/- 8.895 (median of last 826) | Delinquent validators is 49, 3.8 robust standard deviations above its recent median of 15 (+226.7%). |
| 🟠 warning | SOL price | 59.93 | $102 +/- $12 (median of last 819) | SOL price is $60, 3.5 robust standard deviations below its recent median of $102 (-41.2%). |
| 🟠 warning | Stablecoin supply | 12390620925.83 | $15,594,402,959 +/- $886,639,596 (median of last 826) | Stablecoin supply is $12,390,620,926, 3.6 robust standard deviations below its recent median of $15,594,402,959 (-20.5%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1123 (87.61% complete) |
| Slot | 378,496 of 432,000 in epoch |
| Absolute slot | 485,514,496 |
| Block height | 463,515,225 |
| Lifetime transactions | 572,657,054,775 |
| TPS (now / mean / peak) | 1,730 / 1,814 / 2,718 |
| True TPS, non-vote (now / mean) | 1,730 / 1,814 |
| Slot time (mean / worst) | 0.217s / 0.224s |

Epoch 1123 has **53,504 slots remaining**, about **3h 13m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 641 / 49 (7.10% delinquent) |
| Total stake | 416,202,155 SOL |
| Delinquent stake | 146,305 SOL (0.035%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.02% / 25.06% |
| Commission (mean / median) | 14.41% / 5% |
| Zero-commission validators | 202 |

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
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,735 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,259 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.93 | +1.13% 24h ↑ |
| Market cap | $35.74B | |
| Spot volume 24h | $2.99B | |
| DeFi TVL | $4.09B | +1.56% 1d / +6.20% 7d / -12.67% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.39B | |
| Stablecoin supply (all pegs) | $12.50B | |
| DEX volume 24h | $1.24B | -14.10% 1d |
| DEX volume 7d / 30d | $7.45B / $36.85B | |
| Fees + app revenue 24h | $6.40M | +0.50% 1d |
| Circulating supply | 596,527,420 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $153.30M | 12.32% |
| Manifest Trade | $145.48M | 11.69% |
| Raydium AMM | $137.76M | 11.07% |
| Deriverse | $127.81M | 10.27% |
| BisonFi | $127.23M | 10.23% |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-24T19:29:42Z | Change |
|---|---|---|---|
| SOL price | $107 | $60 | -44.22% |
| DeFi TVL | $5.94B | $4.09B | -31.20% |
| Stablecoin supply | $15.97B | $12.39B | -22.43% |
| DEX volume 24h | $3.63B | $1.24B | -65.75% |
| Mean TPS | 3,288 | 1,814 | -44.82% |
| Active validators | 689 | 641 | -6.97% |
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
