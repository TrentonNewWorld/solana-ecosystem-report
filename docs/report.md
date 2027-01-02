# Solana Ecosystem Report

_Generated 2027-01-02T12:08:57Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2027-01-02T12:08:57Z` |
| Sources healthy | 7 of 8 |
| Collection time | 10.86s |
| Snapshots in history | 881 |
| Anomalies flagged | 2 (0 critical) |

## At a glance

- The network is processing **2,020 non-vote TPS** (2,020 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **636 active validators** (58 delinquent, holding 0.024% of stake). It takes **17 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.6** (-5.17% over 24h), market cap $34.40B.
- **DeFi TVL $3.97B** (-3.32% 7d, -14.90% 30d), against $12.27B of stablecoins settled on Solana.
- **$1.05B of DEX volume in 24h** across 160 protocols, generating $5.88M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 58 | 16 +/- 10.38 (median of last 880) | Delinquent validators is 58, 4.0 robust standard deviations above its recent median of 16 (+262.5%). |
| 🟠 warning | Stablecoin supply | 12274107210.85 | $15,539,314,246 +/- $1,043,763,193 (median of last 880) | Stablecoin supply is $12,274,107,211, 3.1 robust standard deviations below its recent median of $15,539,314,246 (-21.0%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.2 |
| Current epoch | 1131 (91.59% complete) |
| Slot | 395,656 of 432,000 in epoch |
| Absolute slot | 488,987,656 |
| Block height | 466,985,962 |
| Lifetime transactions | 574,256,938,282 |
| TPS (now / mean / peak) | 2,175 / 2,020 / 3,250 |
| True TPS, non-vote (now / mean) | 2,175 / 2,020 |
| Slot time (mean / worst) | 0.216s / 0.223s |

Epoch 1131 has **36,344 slots remaining**, about **2h 10m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 636 / 58 (8.36% delinquent) |
| Total stake | 416,574,744 SOL |
| Delinquent stake | 100,113 SOL (0.024%) |
| Nakamoto coefficient | 17 |
| Top 1 / top 10 stake share | 4.16% / 25.34% |
| Commission (mean / median) | 13.77% / 5.0% |
| Zero-commission validators | 204 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,311,812 | 4.156% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,165,152 | 3.880% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,608,577 | 2.787% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,494,489 | 2.519% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,924,810 | 2.382% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,232,012 | 2.216% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,033,637 | 2.169% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,217,889 | 1.973% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,958,563 | 1.670% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,619,966 | 1.589% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `6QEfJ9JkeWXjjfKyteWVzucq57nGeUvLbZa6kwR5crWC` | 31,785 | 0 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 21,962 | 475,213,698 |
| `kyvvvkDpDCtSxQMPhzRhmv14DgUBVEGGzn8Dnb8ircP` | 15,755 | 487,567,327 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 5,413 | 487,295,999 |
| `9Ptvk2gRREDBhfxHuCtDZ4S18Tqqg2HTFxh2twR4MZ7T` | 4,101 | 488,166,856 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,702 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,249 | 479,039,127 |
| `DzPT1ZWDeURdTj38QBSceWnrpYFxZRBLPRXmUgHVDAGR` | 2,187 | 487,295,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,795 | 480,383,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,443 | 484,255,508 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.6 | -5.17% 24h ↓ |
| Market cap | $34.40B | |
| Spot volume 24h | $2.04B | |
| DeFi TVL | $3.97B | -2.47% 1d / -3.32% 7d / -14.90% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.27B | |
| Stablecoin supply (all pegs) | $12.38B | |
| DEX volume 24h | $1.05B | -23.61% 1d |
| DEX volume 7d / 30d | $7.74B / $36.90B | |
| Fees + app revenue 24h | $5.88M | -9.87% 1d |
| Circulating supply | 596,999,704 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $140.93M | 13.40% |
| Raydium AMM | $129.97M | 12.36% |
| PumpSwap | $122.42M | 11.64% |
| Deriverse | $115.47M | 10.98% |
| Manifest Trade | $106.49M | 10.13% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2027-01-02T12:08:57Z | Change |
|---|---|---|---|
| SOL price | $107 | $58 | -46.39% |
| DeFi TVL | $5.94B | $3.97B | -33.21% |
| Stablecoin supply | $15.97B | $12.27B | -23.16% |
| DEX volume 24h | $3.63B | $1.05B | -71.05% |
| Mean TPS | 3,288 | 2,020 | -38.55% |
| Active validators | 689 | 636 | -7.69% |
| Nakamoto coefficient | 18 | 17 | -5.56% |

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
