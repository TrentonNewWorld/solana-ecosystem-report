# Solana Ecosystem Report

_Generated 2026-12-15T17:03:42Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-15T17:03:42Z` |
| Sources healthy | 8 of 8 |
| Collection time | 8.83s |
| Snapshots in history | 768 |
| Anomalies flagged | 6 (2 critical) |

## At a glance

- The network is processing **2,204 non-vote TPS** (2,204 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **631 active validators** (51 delinquent, holding 2.341% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $55.47** (-2.94% over 24h), market cap $33.04B.
- **DeFi TVL $3.91B** (-4.83% 7d, -16.31% 30d), against $12.69B of stablecoins settled on Solana.
- **$972.04M of DEX volume in 24h** across 156 protocols, generating $5.89M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent stake | 2.341 | 0.040% +/- 0.046% (median of last 767) | Delinquent stake is 2.341%, 50.1 robust standard deviations above its recent median of 0.040% (+5752.5%). |
| 🔴 critical | Delinquent validators | 51 | 14 +/- 7.413 (median of last 767) | Delinquent validators is 51, 5.0 robust standard deviations above its recent median of 14 (+264.3%). |
| 🟠 warning | Delinquent stake | 2.341 | < 2% | 2.34% of stake is delinquent, above the usual sub-1% band. |
| 🟠 warning | SOL price | 55.47 | $102 +/- $10 (median of last 760) | SOL price is $55, 4.5 robust standard deviations below its recent median of $102 (-45.8%). |
| 🟠 warning | DeFi TVL | 3910603886 | $5,860,907,322 +/- $526,743,457 (median of last 766) | DeFi TVL is $3,910,603,886, 3.7 robust standard deviations below its recent median of $5,860,907,322 (-33.3%). |
| 🟠 warning | Stablecoin supply | 12693110804.79 | $15,664,215,429 +/- $767,803,969 (median of last 767) | Stablecoin supply is $12,693,110,805, 3.9 robust standard deviations below its recent median of $15,664,215,429 (-19.0%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0 |
| Current epoch | 1115 (47.10% complete) |
| Slot | 203,490 of 432,000 in epoch |
| Absolute slot | 481,883,490 |
| Block height | 459,886,233 |
| Lifetime transactions | 571,324,975,471 |
| TPS (now / mean / peak) | 2,309 / 2,204 / 3,011 |
| True TPS, non-vote (now / mean) | 2,309 / 2,204 |
| Slot time (mean / worst) | 0.216s / 0.221s |

Epoch 1115 has **228,510 slots remaining**, about **13h 42m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 631 / 51 (7.48% delinquent) |
| Total stake | 414,872,773 SOL |
| Delinquent stake | 9,712,717 SOL (2.341%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.98% / 25.03% |
| Commission (mean / median) | 13.08% / 5% |
| Zero-commission validators | 203 |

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
| `7xENfwKCajMB5aVTgmTB6h7d7Su91wTcnfMjoAQCMvKq` | 2,916,669 | 481,883,331 |
| `2uXzxR2EZVaHE3CuaDaUJ8C9Qr54LMfwkY5BtRPAzbPE` | 2,502,392 | 481,883,310 |
| `AzbQjKoLepbDS8C6hgkRY7UCRwbwZZ9HqdtnWyef9WjX` | 1,207,980 | 481,883,329 |
| `8zHJtME22tiY3UsSHtDJXo2J8hUfwikBxXNbVqQzA92r` | 1,151,356 | 481,883,331 |
| `5sMmkL4BXjU6vZXQxE3RquH2CR8v8Zbfi1EAAFxLfxMx` | 1,009,075 | 481,883,331 |
| `7VGU4ZwR1e1AFekqbqv2gvjeg47e1PwMPm4BfLt6rxNk` | 528,341 | 481,396,693 |
| `62Kq7aKea8minoTaVamC9HV4jEi2CNk6nt5xNHcvVUDD` | 250,000 | 0 |
| `41HgiTYQ3qDWFW8jSDkecH2mEHUqZsmwFGDPndtmyLDR` | 84,326 | 481,679,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,122 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 13,564 | 481,068,629 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $55.47 | -2.94% 24h ↓ |
| Market cap | $33.04B | |
| Spot volume 24h | $2.91B | |
| DeFi TVL | $3.91B | -2.40% 1d / -4.83% 7d / -16.31% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.69B | |
| Stablecoin supply (all pegs) | $12.79B | |
| DEX volume 24h | $972.04M | +46.41% 1d |
| DEX volume 7d / 30d | $6.89B / $41.13B | |
| Fees + app revenue 24h | $5.89M | +17.69% 1d |
| Circulating supply | 595,541,461 SOL (93.15% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $176.88M | 18.20% |
| Raydium AMM | $130.92M | 13.47% |
| Meteora DLMM | $112.44M | 11.57% |
| PumpSwap | $109.61M | 11.28% |
| BisonFi | $108.42M | 11.15% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-630 | [SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) | 2026-12-15 |
| SIMD-558 | [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) | 2026-12-14 |
| SIMD-676 | [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) | 2026-12-14 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-15T17:03:42Z | Change |
|---|---|---|---|
| SOL price | $107 | $55 | -48.37% |
| DeFi TVL | $5.94B | $3.91B | -34.22% |
| Stablecoin supply | $15.97B | $12.69B | -20.54% |
| DEX volume 24h | $3.63B | $972.04M | -73.24% |
| Mean TPS | 3,288 | 2,204 | -32.95% |
| Active validators | 689 | 631 | -8.42% |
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
