# Solana Ecosystem Report

_Generated 2026-12-12T23:23:04Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-12T23:23:04Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.43s |
| Snapshots in history | 760 |
| Anomalies flagged | 5 (0 critical) |

## At a glance

- The network is processing **1,684 non-vote TPS** (1,684 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **638 active validators** (43 delinquent, holding 0.202% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.02** (-0.25% over 24h), market cap $33.87B.
- **DeFi TVL $4.01B** (+0.22% 7d, -21.17% 30d), against $12.87B of stablecoins settled on Solana.
- **$1.11B of DEX volume in 24h** across 154 protocols, generating $9.16M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent stake | 0.202 | 0.039% +/- 0.044% (median of last 759) | Delinquent stake is 0.202%, 3.7 robust standard deviations above its recent median of 0.039% (+417.9%). |
| 🟠 warning | Delinquent validators | 43 | 14 +/- 7.413 (median of last 759) | Delinquent validators is 43, 3.9 robust standard deviations above its recent median of 14 (+207.1%). |
| 🟠 warning | SOL price | 57.02 | $103 +/- $10 (median of last 752) | SOL price is $57, 4.4 robust standard deviations below its recent median of $103 (-44.4%). |
| 🟠 warning | DeFi TVL | 4011135415 | $5,865,616,412 +/- $513,942,295 (median of last 758) | DeFi TVL is $4,011,135,415, 3.6 robust standard deviations below its recent median of $5,865,616,412 (-31.6%). |
| 🟠 warning | Stablecoin supply | 12869143392.9 | $15,672,145,938 +/- $764,113,708 (median of last 759) | Stablecoin supply is $12,869,143,393, 3.7 robust standard deviations below its recent median of $15,672,145,938 (-17.9%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1112 (93.60% complete) |
| Slot | 404,331 of 432,000 in epoch |
| Absolute slot | 480,788,331 |
| Block height | 458,795,605 |
| Lifetime transactions | 570,937,487,812 |
| TPS (now / mean / peak) | 1,861 / 1,684 / 2,712 |
| True TPS, non-vote (now / mean) | 1,861 / 1,684 |
| Slot time (mean / worst) | 0.215s / 0.22s |

Epoch 1112 has **27,669 slots remaining**, about **1h 39m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 638 / 43 (6.31% delinquent) |
| Total stake | 414,695,851 SOL |
| Delinquent stake | 836,543 SOL (0.202%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.94% / 24.97% |
| Commission (mean / median) | 13.98% / 5.0% |
| Zero-commission validators | 204 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,346,658 | 3.942% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,329,427 | 3.938% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,401,710 | 2.749% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,238,975 | 2.469% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,968,109 | 2.404% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,988,782 | 2.168% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,928,114 | 2.153% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,985,455 | 1.926% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,910,242 | 1.666% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,461,344 | 1.558% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `62Kq7aKea8minoTaVamC9HV4jEi2CNk6nt5xNHcvVUDD` | 250,000 | 0 |
| `3jmR3ckwirFLDN1ru4pWMV9uaoHE3E8pesD5GLYQEqkC` | 250,000 | 0 |
| `B8kXgbbWghaWVacvR8y4Ct4fgfEzJRaxtn9dXXXNGGRb` | 250,000 | 0 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 37,312 | 479,290,266 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,046 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 6,519 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 4,455 | 480,383,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,532 | 477,545,723 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.02 | -0.25% 24h ↓ |
| Market cap | $33.87B | |
| Spot volume 24h | $1.79B | |
| DeFi TVL | $4.01B | -0.43% 1d / +0.22% 7d / -21.17% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.87B | |
| Stablecoin supply (all pegs) | $12.97B | |
| DEX volume 24h | $1.11B | +0.12% 1d |
| DEX volume 7d / 30d | $9.44B / $43.63B | |
| Fees + app revenue 24h | $9.16M | +52.91% 1d |
| Circulating supply | 594,235,547 SOL (92.98% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| PumpSwap | $164.46M | 14.85% |
| BisonFi | $131.16M | 11.84% |
| Meteora DLMM | $116.49M | 10.52% |
| Raydium AMM | $104.23M | 9.41% |
| Orca DEX | $103.56M | 9.35% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-12-12 |
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-12 |
| SIMD-558 | [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) | 2026-12-11 |
| SIMD-676 | [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) | 2026-12-11 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-12T23:23:04Z | Change |
|---|---|---|---|
| SOL price | $107 | $57 | -46.93% |
| DeFi TVL | $5.94B | $4.01B | -32.52% |
| Stablecoin supply | $15.97B | $12.87B | -19.44% |
| DEX volume 24h | $3.63B | $1.11B | -69.50% |
| Mean TPS | 3,288 | 1,684 | -48.79% |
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
