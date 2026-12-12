# Solana Ecosystem Report

_Generated 2026-12-12T02:24:31Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-12T02:24:31Z` |
| Sources healthy | 7 of 8 |
| Collection time | 10.95s |
| Snapshots in history | 757 |
| Anomalies flagged | 5 (0 critical) |

## At a glance

- The network is processing **1,565 non-vote TPS** (1,565 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **636 active validators** (45 delinquent, holding 0.202% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.41** (-1.28% over 24h), market cap $34.12B.
- **DeFi TVL $3.98B** (-0.47% 7d, -21.71% 30d), against $12.84B of stablecoins settled on Solana.
- **$1.10B of DEX volume in 24h** across 154 protocols, generating $5.71M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent stake | 0.202 | 0.038% +/- 0.044% (median of last 756) | Delinquent stake is 0.202%, 3.7 robust standard deviations above its recent median of 0.038% (+424.7%). |
| 🟠 warning | Delinquent validators | 45 | 14 +/- 7.413 (median of last 756) | Delinquent validators is 45, 4.2 robust standard deviations above its recent median of 14 (+221.4%). |
| 🟠 warning | SOL price | 57.41 | $103 +/- $10 (median of last 749) | SOL price is $57, 4.4 robust standard deviations below its recent median of $103 (-44.0%). |
| 🟠 warning | DeFi TVL | 3983453241 | $5,869,025,045 +/- $510,467,331 (median of last 755) | DeFi TVL is $3,983,453,241, 3.7 robust standard deviations below its recent median of $5,869,025,045 (-32.1%). |
| 🟠 warning | Stablecoin supply | 12841435993.91 | $15,676,098,216 +/- $754,670,202 (median of last 756) | Stablecoin supply is $12,841,435,994, 3.8 robust standard deviations below its recent median of $15,676,098,216 (-18.1%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1112 (12.06% complete) |
| Slot | 52,096 of 432,000 in epoch |
| Absolute slot | 480,436,096 |
| Block height | 458,443,531 |
| Lifetime transactions | 570,823,623,019 |
| TPS (now / mean / peak) | 1,136 / 1,565 / 2,342 |
| True TPS, non-vote (now / mean) | 1,136 / 1,565 |
| Slot time (mean / worst) | 0.214s / 0.221s |

Epoch 1112 has **379,904 slots remaining**, about **22h 34m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 636 / 45 (6.61% delinquent) |
| Total stake | 414,695,851 SOL |
| Delinquent stake | 836,694 SOL (0.202%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.94% / 24.97% |
| Commission (mean / median) | 13.56% / 5.0% |
| Zero-commission validators | 206 |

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
| `3jmR3ckwirFLDN1ru4pWMV9uaoHE3E8pesD5GLYQEqkC` | 250,000 | 0 |
| `62Kq7aKea8minoTaVamC9HV4jEi2CNk6nt5xNHcvVUDD` | 250,000 | 0 |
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
| SOL price | $57.41 | -1.28% 24h ↓ |
| Market cap | $34.12B | |
| Spot volume 24h | $3.28B | |
| DeFi TVL | $3.98B | -0.03% 1d / -0.47% 7d / -21.71% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.84B | |
| Stablecoin supply (all pegs) | $12.94B | |
| DEX volume 24h | $1.10B | -0.53% 1d |
| DEX volume 7d / 30d | $8.91B / $43.10B | |
| Fees + app revenue 24h | $5.71M | -0.13% 1d |
| Circulating supply | 594,235,856 SOL (92.98% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $164.85M | 14.98% |
| PumpSwap | $164.46M | 14.95% |
| Raydium AMM | $142.20M | 12.92% |
| Meteora DLMM | $135.73M | 12.33% |
| BisonFi | $117.01M | 10.63% |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-12T02:24:31Z | Change |
|---|---|---|---|
| SOL price | $107 | $57 | -46.57% |
| DeFi TVL | $5.94B | $3.98B | -32.99% |
| Stablecoin supply | $15.97B | $12.84B | -19.61% |
| DEX volume 24h | $3.63B | $1.10B | -69.70% |
| Mean TPS | 3,288 | 1,565 | -52.40% |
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
