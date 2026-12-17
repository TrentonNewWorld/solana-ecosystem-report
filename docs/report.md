# Solana Ecosystem Report

_Generated 2026-12-17T01:45:50Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-17T01:45:50Z` |
| Sources healthy | 8 of 8 |
| Collection time | 9.35s |
| Snapshots in history | 773 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,914 non-vote TPS** (1,914 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **636 active validators** (46 delinquent, holding 0.035% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $55.15** (+0.38% over 24h), market cap $32.81B.
- **DeFi TVL $3.82B** (-10.34% 7d, -19.79% 30d), against $12.61B of stablecoins settled on Solana.
- **$1.08B of DEX volume in 24h** across 156 protocols, generating $5.97M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 46 | 14 +/- 7.413 (median of last 772) | Delinquent validators is 46, 4.3 robust standard deviations above its recent median of 14 (+228.6%). |
| 🟠 warning | SOL price | 55.15 | $102 +/- $11 (median of last 765) | SOL price is $55, 4.4 robust standard deviations below its recent median of $102 (-46.1%). |
| 🟠 warning | DeFi TVL | 3816250465 | $5,858,459,765 +/- $534,784,468 (median of last 771) | DeFi TVL is $3,816,250,465, 3.8 robust standard deviations below its recent median of $5,858,459,765 (-34.9%). |
| 🟠 warning | Stablecoin supply | 12611234847.74 | $15,661,597,498 +/- $772,197,972 (median of last 772) | Stablecoin supply is $12,611,234,848, 4.0 robust standard deviations below its recent median of $15,661,597,498 (-19.5%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0 |
| Current epoch | 1116 (72.62% complete) |
| Slot | 313,698 of 432,000 in epoch |
| Absolute slot | 482,425,698 |
| Block height | 460,427,798 |
| Lifetime transactions | 571,546,361,095 |
| TPS (now / mean / peak) | 2,243 / 1,914 / 2,604 |
| True TPS, non-vote (now / mean) | 2,243 / 1,914 |
| Slot time (mean / worst) | 0.214s / 0.22s |

Epoch 1116 has **118,302 slots remaining**, about **7h 1m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 636 / 46 (6.74% delinquent) |
| Total stake | 415,897,404 SOL |
| Delinquent stake | 144,836 SOL (0.035%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.97% / 24.95% |
| Commission (mean / median) | 13.79% / 5.0% |
| Zero-commission validators | 203 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,501,859 | 3.968% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,384,367 | 3.940% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,056,443 | 2.658% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,352,948 | 2.489% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,978,660 | 2.399% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,145,846 | 2.199% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,903,590 | 2.141% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,059,707 | 1.938% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,920,373 | 1.664% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,470,953 | 1.556% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `41HgiTYQ3qDWFW8jSDkecH2mEHUqZsmwFGDPndtmyLDR` | 88,858 | 481,679,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,121 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,562 | 481,068,629 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 5,255 | 479,290,266 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,282 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 2,853 | 480,383,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 2,465 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,532 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3zH61eoL7aL626arSqKEbfsx2kPb6P3WFU9ERUWciPSq` | 905 | 315,605,349 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $55.15 | +0.38% 24h ↑ |
| Market cap | $32.81B | |
| Spot volume 24h | $2.04B | |
| DeFi TVL | $3.82B | -0.00% 1d / -10.34% 7d / -19.79% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.61B | |
| Stablecoin supply (all pegs) | $12.71B | |
| DEX volume 24h | $1.08B | +0.98% 1d |
| DEX volume 7d / 30d | $6.05B / $39.80B | |
| Fees + app revenue 24h | $5.97M | +1.92% 1d |
| Circulating supply | 595,597,520 SOL (93.15% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $167.15M | 15.49% |
| Raydium AMM | $160.21M | 14.84% |
| BisonFi | $118.28M | 10.96% |
| Meteora DLMM | $112.31M | 10.41% |
| PumpSwap | $88.48M | 8.20% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-772 | [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) | 2026-12-16 |
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-16 |
| SIMD-676 | [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) | 2026-12-16 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-16 |
| SIMD-630 | [SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) | 2026-12-15 |
| SIMD-558 | [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) | 2026-12-14 |
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-12-12 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-17T01:45:50Z | Change |
|---|---|---|---|
| SOL price | $107 | $55 | -48.67% |
| DeFi TVL | $5.94B | $3.82B | -35.80% |
| Stablecoin supply | $15.97B | $12.61B | -21.05% |
| DEX volume 24h | $3.63B | $1.08B | -70.28% |
| Mean TPS | 3,288 | 1,914 | -41.79% |
| Active validators | 689 | 636 | -7.69% |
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
