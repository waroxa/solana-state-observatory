# Solana State Observatory — Snapshot

Generated **2026-12-09T00:58:43Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 2.14K tx/s |
| Slot time (sampled) | 0.2141 s |
| Epoch progress | 26.51% |
| Active validators | 636 |
| Delinquent stake | 0.0452% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 59.89 USD | 1.55% |
| DeFi TVL | 4.18B USD | — |
| Stablecoin supply | 13.03B USD | — |
| DEX volume | 1.27B USD | -11.67% |
| Protocol fees | 6.10M USD | -2.23% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| WARNING | SOL price | 59.89USD | -14.70% |
| WARNING | TVL | 4.18BUSD | -8.81% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `he1iusun…PauBtk` | 16.26M SOL | 0% |
| `CcaHc2L4…BzoTN1` | 16.20M SOL | 7% |
| `3N7s9zXM…eWiD5g` | 11.35M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.22M SOL | 10% |
| `8GbwASqd…GJF8iD` | 10.16M SOL | 0% |
| `26pV97Ce…c53dJx` | 9.02M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.89M SOL | 5% |
| `9QU2QSxh…aM29mF` | 7.94M SOL | 7% |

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
