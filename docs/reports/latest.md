# Solana State Observatory — Snapshot

Generated **2026-12-01T12:12:55Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.20K tx/s |
| Slot time (sampled) | 0.2132 s |
| Epoch progress | 22.52% |
| Active validators | 649 |
| Delinquent stake | 0.0608% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 73.66 USD | 3.82% |
| DeFi TVL | 4.72B USD | — |
| Stablecoin supply | 12.40B USD | — |
| DEX volume | 1.18B USD | 24.03% |
| Protocol fees | 6.97M USD | 20.13% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| WARNING | TPS | 1.20Ktx/s | -25.46% |
| WARNING | Delinquent stake | 0.06% | +126.87% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `he1iusun…PauBtk` | 16.82M SOL | 0% |
| `CcaHc2L4…BzoTN1` | 16.02M SOL | 7% |
| `3N7s9zXM…eWiD5g` | 11.72M SOL | 0% |
| `8GbwASqd…GJF8iD` | 10.14M SOL | 0% |
| `51JBzSTU…zgUNAm` | 9.95M SOL | 10% |
| `CatzoSMU…gZDiqb` | 9.63M SOL | 5% |
| `26pV97Ce…c53dJx` | 9.17M SOL | 7% |
| `9QU2QSxh…aM29mF` | 8.05M SOL | 7% |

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
