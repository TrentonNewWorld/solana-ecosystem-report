# Solana Ecosystem Report

_Generated 2026-12-14T20:03:34Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-14T20:03:34Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.39s |
| Snapshots in history | 766 |
| Anomalies flagged | 5 (2 critical) |

## At a glance

- The network is processing **2,288 non-vote TPS** (2,288 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **634 active validators** (48 delinquent, holding 0.246% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.11** (-1.12% over 24h), market cap $33.95B.
- **DeFi TVL $3.97B** (-4.96% 7d, -18.93% 30d), against $12.73B of stablecoins settled on Solana.
- **$663.93M of DEX volume in 24h** across 154 protocols, generating $5.00M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent stake | 0.246 | 0.039% +/- 0.044% (median of last 765) | Delinquent stake is 0.246%, 4.7 robust standard deviations above its recent median of 0.039% (+530.8%). |
| 🔴 critical | Delinquent validators | 48 | 14 +/- 7.413 (median of last 765) | Delinquent validators is 48, 4.6 robust standard deviations above its recent median of 14 (+242.9%). |
| 🟠 warning | SOL price | 57.11 | $102 +/- $10 (median of last 758) | SOL price is $57, 4.3 robust standard deviations below its recent median of $102 (-44.3%). |
| 🟠 warning | DeFi TVL | 3974194516 | $5,862,954,076 +/- $521,503,434 (median of last 764) | DeFi TVL is $3,974,194,516, 3.6 robust standard deviations below its recent median of $5,862,954,076 (-32.2%). |
| 🟠 warning | Stablecoin supply | 12732302419.73 | $15,664,646,345 +/- $767,165,102 (median of last 765) | Stablecoin supply is $12,732,302,420, 3.8 robust standard deviations below its recent median of $15,664,646,345 (-18.7%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1114 (66.50% complete) |
| Slot | 287,289 of 432,000 in epoch |
| Absolute slot | 481,535,289 |
| Block height | 459,538,431 |
| Lifetime transactions | 571,189,515,661 |
| TPS (now / mean / peak) | 1,989 / 2,288 / 3,609 |
| True TPS, non-vote (now / mean) | 1,989 / 2,288 |
| Slot time (mean / worst) | 0.217s / 0.226s |

Epoch 1114 has **144,711 slots remaining**, about **8h 43m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 634 / 48 (7.04% delinquent) |
| Total stake | 414,590,813 SOL |
| Delinquent stake | 1,018,491 SOL (0.246%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.97% / 24.96% |
| Commission (mean / median) | 13.59% / 5.0% |
| Zero-commission validators | 204 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,457,490 | 3.970% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,351,297 | 3.944% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,114,374 | 2.681% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,289,150 | 2.482% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,972,248 | 2.405% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,979,716 | 2.166% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,868,352 | 2.139% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,055,889 | 1.943% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,913,854 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,471,853 | 1.561% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `7VGU4ZwR1e1AFekqbqv2gvjeg47e1PwMPm4BfLt6rxNk` | 525,004 | 481,396,693 |
| `62Kq7aKea8minoTaVamC9HV4jEi2CNk6nt5xNHcvVUDD` | 250,000 | 0 |
| `Defi89YpAhk3Gst1Jpsi3Nhj7yCu5HropESh37SQ2v9g` | 118,705 | 481,247,999 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 40,725 | 481,068,629 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 37,063 | 479,290,266 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,122 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 6,518 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 3,084 | 480,383,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.11 | -1.12% 24h ↓ |
| Market cap | $33.95B | |
| Spot volume 24h | $2.03B | |
| DeFi TVL | $3.97B | -0.76% 1d / -4.96% 7d / -18.93% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.73B | |
| Stablecoin supply (all pegs) | $12.83B | |
| DEX volume 24h | $663.93M | -2.95% 1d |
| DEX volume 7d / 30d | $7.35B / $41.86B | |
| Fees + app revenue 24h | $5.00M | +0.28% 1d |
| Circulating supply | 594,381,450 SOL (92.98% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $120.64M | 18.17% |
| PumpSwap | $117.41M | 17.68% |
| BisonFi | $80.42M | 12.11% |
| pump.fun | $77.41M | 11.66% |
| Meteora DLMM | $57.58M | 8.67% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-676 | [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) | 2026-12-14 |
| SIMD-630 | [SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) | 2026-12-14 |
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-12-12 |
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-12 |
| SIMD-558 | [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) | 2026-12-11 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |
| SIMD-326 | [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) | 2026-12-09 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-09 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-14T20:03:34Z | Change |
|---|---|---|---|
| SOL price | $107 | $57 | -46.84% |
| DeFi TVL | $5.94B | $3.97B | -33.15% |
| Stablecoin supply | $15.97B | $12.73B | -20.29% |
| DEX volume 24h | $3.63B | $663.93M | -81.72% |
| Mean TPS | 3,288 | 2,288 | -30.42% |
| Active validators | 689 | 634 | -7.98% |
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
