# Solana State Observatory — Snapshot

Generated **2026-12-16T22:37:40Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.84K tx/s |
| Slot time (sampled) | 0.2145 s |
| Epoch progress | 60.44% |
| Active validators | 636 |
| Delinquent stake | 0.0370% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 54.42 USD | -1.97% |
| DeFi TVL | 3.82B USD | — |
| Stablecoin supply | 14.01B USD | — |
| DEX volume | 1.07B USD | 9.96% |
| Protocol fees | 5.86M USD | -0.53% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| WARNING | SOL price | 54.42USD | -13.40% |
| WARNING | TVL | 3.82BUSD | -12.11% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `CcaHc2L4…BzoTN1` | 16.50M SOL | 7% |
| `he1iusun…PauBtk` | 16.38M SOL | 0% |
| `3N7s9zXM…eWiD5g` | 11.06M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.35M SOL | 10% |
| `8GbwASqd…GJF8iD` | 9.98M SOL | 0% |
| `26pV97Ce…c53dJx` | 9.15M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.90M SOL | 5% |
| `9QU2QSxh…aM29mF` | 8.06M SOL | 7% |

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
