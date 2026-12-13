# Solana Ecosystem Report

_Generated 2026-12-13T09:05:26Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-13T09:05:26Z` |
| Sources healthy | 8 of 8 |
| Collection time | 6.35s |
| Snapshots in history | 761 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,231 non-vote TPS** (1,231 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **638 active validators** (44 delinquent, holding 0.137% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.84** (+0.09% over 24h), market cap $34.38B.
- **DeFi TVL $4.03B** (-0.12% 7d, -20.17% 30d), against $12.87B of stablecoins settled on Solana.
- **$888.29M of DEX volume in 24h** across 154 protocols, generating $7.92M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 44 | 14 +/- 7.413 (median of last 760) | Delinquent validators is 44, 4.0 robust standard deviations above its recent median of 14 (+214.3%). |
| 🟠 warning | SOL price | 57.84 | $103 +/- $10 (median of last 753) | SOL price is $58, 4.3 robust standard deviations below its recent median of $103 (-43.6%). |
| 🟠 warning | DeFi TVL | 4030754495 | $5,865,376,907 +/- $515,875,987 (median of last 759) | DeFi TVL is $4,030,754,495, 3.6 robust standard deviations below its recent median of $5,865,376,907 (-31.3%). |
| 🟠 warning | Stablecoin supply | 12871587119.2 | $15,669,887,566 +/- $761,124,313 (median of last 760) | Stablecoin supply is $12,871,587,119, 3.7 robust standard deviations below its recent median of $15,669,887,566 (-17.9%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1113 (31.29% complete) |
| Slot | 135,173 of 432,000 in epoch |
| Absolute slot | 480,951,173 |
| Block height | 458,958,302 |
| Lifetime transactions | 570,986,092,929 |
| TPS (now / mean / peak) | 1,471 / 1,231 / 1,854 |
| True TPS, non-vote (now / mean) | 1,471 / 1,231 |
| Slot time (mean / worst) | 0.214s / 0.22s |

Epoch 1113 has **296,827 slots remaining**, about **17h 38m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 638 / 44 (6.45% delinquent) |
| Total stake | 414,632,828 SOL |
| Delinquent stake | 568,140 SOL (0.137%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.95% / 24.99% |
| Commission (mean / median) | 13.68% / 5.0% |
| Zero-commission validators | 205 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,370,083 | 3.948% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,344,582 | 3.942% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,392,762 | 2.748% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,265,394 | 2.476% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,970,399 | 2.405% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,975,460 | 2.165% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,932,297 | 2.154% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,971,463 | 1.923% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,910,641 | 1.667% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,470,768 | 1.561% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `62Kq7aKea8minoTaVamC9HV4jEi2CNk6nt5xNHcvVUDD` | 250,000 | 0 |
| `H2tJNyMHnRF6ahCQLQ1sSycM4FGchymuzyYzUqKEuydk` | 232,818 | 480,910,536 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 37,067 | 479,290,266 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,122 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 6,519 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 4,446 | 480,383,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,532 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.84 | +0.09% 24h ↑ |
| Market cap | $34.38B | |
| Spot volume 24h | $1.65B | |
| DeFi TVL | $4.03B | +0.81% 1d / -0.12% 7d / -20.17% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.87B | |
| Stablecoin supply (all pegs) | $12.97B | |
| DEX volume 24h | $888.29M | -19.81% 1d |
| DEX volume 7d / 30d | $7.58B / $42.47B | |
| Fees + app revenue 24h | $7.92M | -13.51% 1d |
| Circulating supply | 594,326,992 SOL (92.98% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| BisonFi | $131.16M | 14.77% |
| Meteora DLMM | $116.49M | 13.11% |
| PumpSwap | $109.95M | 12.38% |
| Raydium AMM | $85.26M | 9.60% |
| pump.fun | $84.87M | 9.55% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-676 | [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) | 2026-12-13 |
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-12-12 |
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-12 |
| SIMD-558 | [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) | 2026-12-11 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |
| SIMD-326 | [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) | 2026-12-09 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-09 |
| SIMD-568 | [SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) | 2026-12-08 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-13T09:05:26Z | Change |
|---|---|---|---|
| SOL price | $107 | $58 | -46.17% |
| DeFi TVL | $5.94B | $4.03B | -32.19% |
| Stablecoin supply | $15.97B | $12.87B | -19.42% |
| DEX volume 24h | $3.63B | $888.29M | -75.54% |
| Mean TPS | 3,288 | 1,231 | -62.57% |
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
