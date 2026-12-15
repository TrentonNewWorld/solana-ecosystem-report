# Solana Ecosystem Report

_Generated 2026-12-15T13:16:44Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-15T13:16:44Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.66s |
| Snapshots in history | 767 |
| Anomalies flagged | 5 (0 critical) |

## At a glance

- The network is processing **1,263 non-vote TPS** (1,263 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **635 active validators** (47 delinquent, holding 0.223% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $56.3** (-1.57% over 24h), market cap $33.54B.
- **DeFi TVL $3.90B** (-4.99% 7d, -16.45% 30d), against $12.70B of stablecoins settled on Solana.
- **$972.04M of DEX volume in 24h** across 156 protocols, generating $5.89M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent stake | 0.223 | 0.040% +/- 0.045% (median of last 766) | Delinquent stake is 0.223%, 4.1 robust standard deviations above its recent median of 0.040% (+464.6%). |
| 🟠 warning | Delinquent validators | 47 | 14 +/- 7.413 (median of last 766) | Delinquent validators is 47, 4.5 robust standard deviations above its recent median of 14 (+235.7%). |
| 🟠 warning | SOL price | 56.3 | $102 +/- $10 (median of last 759) | SOL price is $56, 4.4 robust standard deviations below its recent median of $102 (-45.0%). |
| 🟠 warning | DeFi TVL | 3903771143 | $5,861,320,059 +/- $524,223,982 (median of last 765) | DeFi TVL is $3,903,771,143, 3.7 robust standard deviations below its recent median of $5,861,320,059 (-33.4%). |
| 🟠 warning | Stablecoin supply | 12703090492.16 | $15,664,430,887 +/- $767,465,012 (median of last 766) | Stablecoin supply is $12,703,090,492, 3.9 robust standard deviations below its recent median of $15,664,430,887 (-18.9%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1115 (32.56% complete) |
| Slot | 140,652 of 432,000 in epoch |
| Absolute slot | 481,820,652 |
| Block height | 459,823,415 |
| Lifetime transactions | 571,298,548,179 |
| TPS (now / mean / peak) | 1,309 / 1,263 / 2,675 |
| True TPS, non-vote (now / mean) | 1,309 / 1,263 |
| Slot time (mean / worst) | 0.217s / 0.222s |

Epoch 1115 has **291,348 slots remaining**, about **17h 33m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 635 / 47 (6.89% delinquent) |
| Total stake | 414,872,773 SOL |
| Delinquent stake | 925,247 SOL (0.223%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.98% / 25.03% |
| Commission (mean / median) | 13.47% / 5% |
| Zero-commission validators | 204 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,495,182 | 3.976% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,378,457 | 3.948% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,161,811 | 2.690% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,337,340 | 2.492% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,973,181 | 2.404% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,154,687 | 2.207% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,879,307 | 2.140% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,071,577 | 1.946% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,919,730 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,454,112 | 1.556% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `7VGU4ZwR1e1AFekqbqv2gvjeg47e1PwMPm4BfLt6rxNk` | 528,341 | 481,396,693 |
| `62Kq7aKea8minoTaVamC9HV4jEi2CNk6nt5xNHcvVUDD` | 250,000 | 0 |
| `41HgiTYQ3qDWFW8jSDkecH2mEHUqZsmwFGDPndtmyLDR` | 84,326 | 481,679,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,122 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 13,564 | 481,068,629 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 5,255 | 479,290,266 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,283 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 3,084 | 480,383,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $56.3 | -1.57% 24h ↓ |
| Market cap | $33.54B | |
| Spot volume 24h | $2.89B | |
| DeFi TVL | $3.90B | -2.57% 1d / -4.99% 7d / -16.45% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.70B | |
| Stablecoin supply (all pegs) | $12.80B | |
| DEX volume 24h | $972.04M | +46.41% 1d |
| DEX volume 7d / 30d | $6.89B / $41.13B | |
| Fees + app revenue 24h | $5.89M | +17.68% 1d |
| Circulating supply | 595,541,532 SOL (93.15% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $169.86M | 17.47% |
| Raydium AMM | $119.12M | 12.25% |
| Meteora DLMM | $112.44M | 11.57% |
| PumpSwap | $109.61M | 11.28% |
| BisonFi | $108.42M | 11.15% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-558 | [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) | 2026-12-14 |
| SIMD-676 | [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) | 2026-12-14 |
| SIMD-630 | [SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) | 2026-12-14 |
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-12-12 |
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-12 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-15T13:16:44Z | Change |
|---|---|---|---|
| SOL price | $107 | $56 | -47.60% |
| DeFi TVL | $5.94B | $3.90B | -34.33% |
| Stablecoin supply | $15.97B | $12.70B | -20.48% |
| DEX volume 24h | $3.63B | $972.04M | -73.24% |
| Mean TPS | 3,288 | 1,263 | -61.58% |
| Active validators | 689 | 635 | -7.84% |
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
