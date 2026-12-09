# Solana Ecosystem Report

_Generated 2026-12-09T07:58:44Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-09T07:58:44Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.09s |
| Snapshots in history | 750 |
| Anomalies flagged | 5 (1 critical) |

## At a glance

- The network is processing **1,282 non-vote TPS** (1,282 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.213s**.
- **632 active validators** (42 delinquent, holding 0.205% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $60.33** (+1.40% over 24h), market cap $35.83B.
- **DeFi TVL $4.13B** (-12.25% 7d, -19.84% 30d), against $13.03B of stablecoins settled on Solana.
- **$1.21B of DEX volume in 24h** across 153 protocols, generating $5.74M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent validators | 42 | 13 +/- 5.93 (median of last 749) | Delinquent validators is 42, 4.9 robust standard deviations above its recent median of 13 (+223.1%). |
| 🟠 warning | Delinquent stake | 0.205 | 0.038% +/- 0.043% (median of last 749) | Delinquent stake is 0.205%, 3.9 robust standard deviations above its recent median of 0.038% (+439.5%). |
| 🟠 warning | SOL price | 60.33 | $103 +/- $10 (median of last 742) | SOL price is $60, 4.2 robust standard deviations below its recent median of $103 (-41.3%). |
| 🟠 warning | DeFi TVL | 4126198413 | $5,870,938,471 +/- $499,424,078 (median of last 748) | DeFi TVL is $4,126,198,413, 3.5 robust standard deviations below its recent median of $5,870,938,471 (-29.7%). |
| 🟠 warning | Stablecoin supply | 13029187715.58 | $15,682,755,912 +/- $740,316,226 (median of last 749) | Stablecoin supply is $13,029,187,716, 3.6 robust standard deviations below its recent median of $15,682,755,912 (-16.9%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1109 (53.85% complete) |
| Slot | 232,649 of 432,000 in epoch |
| Absolute slot | 479,320,649 |
| Block height | 457,328,949 |
| Lifetime transactions | 570,410,934,541 |
| TPS (now / mean / peak) | 800 / 1,282 / 3,513 |
| True TPS, non-vote (now / mean) | 800 / 1,282 |
| Slot time (mean / worst) | 0.213s / 0.219s |

Epoch 1109 has **199,351 slots remaining**, about **11h 47m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 632 / 42 (6.23% delinquent) |
| Total stake | 412,795,475 SOL |
| Delinquent stake | 846,014 SOL (0.205%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.94% / 25.07% |
| Commission (mean / median) | 13.61% / 5.0% |
| Zero-commission validators | 207 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,257,790 | 3.938% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,202,296 | 3.925% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,349,123 | 2.749% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,218,770 | 2.476% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,157,192 | 2.461% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,023,233 | 2.186% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,889,432 | 2.153% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,941,890 | 1.924% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 7,033,699 | 1.704% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,421,685 | 1.556% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `2het6nBRLq9LLZER8fqUEk7j5pbLxq2mVGqSse2nS3tf` | 187,107 | 479,302,549 |
| `PineDoC593nrX16W8ZLWfF5Evb6otv7fRfZMLjPAHe3` | 185,194 | 479,296,487 |
| `Gotas1PRPrkqqSNm1ZKcn8Tpx9qL8krSQzTZ5DPKzkFX` | 131,432 | 479,302,194 |
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,226 | 476,394,437 |
| `ABREUtpzkkMiPHrBebpsYDU3mubtSohjDKZbyRoTJLae` | 118,537 | 479,299,035 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 37,297 | 479,290,266 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,177 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 18,750 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $60.33 | +1.40% 24h ↑ |
| Market cap | $35.83B | |
| Spot volume 24h | $2.67B | |
| DeFi TVL | $4.13B | +0.42% 1d / -12.25% 7d / -19.84% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $13.03B | |
| Stablecoin supply (all pegs) | $13.12B | |
| DEX volume 24h | $1.21B | -15.68% 1d |
| DEX volume 7d / 30d | $11.46B / $44.08B | |
| Fees + app revenue 24h | $5.74M | -8.05% 1d |
| Circulating supply | 593,866,151 SOL (92.94% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $175.72M | 14.50% |
| BisonFi | $165.22M | 13.64% |
| Meteora DLMM | $143.78M | 11.87% |
| Raydium AMM | $122.75M | 10.13% |
| PumpSwap | $104.90M | 8.66% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-09 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-09 |
| - | [Experimental Quantum Vault Documentation](https://github.com/solana-foundation/solana-improvement-documents/pull/760) | 2026-12-08 |
| SIMD-568 | [SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) | 2026-12-08 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-07 |
| - | [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) | 2026-12-03 |
| SIMD-714 | [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) | 2026-12-02 |
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-09T07:58:44Z | Change |
|---|---|---|---|
| SOL price | $107 | $60 | -43.85% |
| DeFi TVL | $5.94B | $4.13B | -30.59% |
| Stablecoin supply | $15.97B | $13.03B | -18.44% |
| DEX volume 24h | $3.63B | $1.21B | -66.64% |
| Mean TPS | 3,288 | 1,282 | -61.01% |
| Active validators | 689 | 632 | -8.27% |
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
