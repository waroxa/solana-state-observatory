# Solana State Observatory — Snapshot

Generated **2026-12-17T09:47:00Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.28K tx/s |
| Slot time (sampled) | 0.2142 s |
| Epoch progress | 3.80% |
| Active validators | 637 |
| Delinquent stake | 0.2634% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 56.45 USD | 2.27% |
| DeFi TVL | 3.95B USD | — |
| Stablecoin supply | 12.69B USD | — |
| DEX volume | 1.11B USD | 3.87% |
| Protocol fees | 5.87M USD | 0.40% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| CRITICAL | Delinquent stake | 0.26% | +344.56% |
| WARNING | SOL price | 56.45USD | -8.47% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `CcaHc2L4…BzoTN1` | 16.52M SOL | 7% |
| `he1iusun…PauBtk` | 16.38M SOL | 0% |
| `3N7s9zXM…eWiD5g` | 11.06M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.37M SOL | 10% |
| `8GbwASqd…GJF8iD` | 9.98M SOL | 0% |
| `26pV97Ce…c53dJx` | 9.15M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.91M SOL | 5% |
| `9QU2QSxh…aM29mF` | 8.07M SOL | 7% |

## Source coverage

12 of 12 source calls succeeded.

| Source | Metrics |
|---|---|
| [Solana JSON-RPC](https://api.mainnet-beta.solana.com) | network, validators, supply |
| [CoinGecko](https://www.coingecko.com/en/coins/solana) | SOL price |
| [DeFiLlama](https://defillama.com/chain/Solana) | TVL, stablecoins, DEX volume, fees |

## Methodology notes

- **TPS:** Recent RPC performance samples: total transactions divided by total sample seconds.
- **Slot time:** Recent RPC performance samples: total sample seconds divided by sampled slots.
- **Anomalies:** Current observation compared with the rolling median of up to 48 prior snapshots, plus explicit validator safety thresholds.
- **Health score:** Availability, slot performance, validator participation, and source coverage; diagnostic, not a protocol guarantee.

Machine-readable output: [`../data/latest.json`](../data/latest.json)
