# Solana State Observatory — Snapshot

Generated **2026-12-13T07:32:32Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.24K tx/s |
| Slot time (sampled) | 0.2142 s |
| Epoch progress | 25.27% |
| Active validators | 638 |
| Delinquent stake | 0.1370% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 58.08 USD | 0.40% |
| DeFi TVL | 4.06B USD | — |
| Stablecoin supply | 12.87B USD | — |
| DEX volume | 888.29M USD | -19.81% |
| Protocol fees | 7.92M USD | -13.51% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| CRITICAL | SOL price | 58.08USD | -16.40% |
| CRITICAL | Delinquent stake | 0.14% | +177.61% |
| WARNING | TVL | 4.06BUSD | -10.87% |
| WARNING | DEX volume | 888.29MUSD | -30.47% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `he1iusun…PauBtk` | 16.37M SOL | 0% |
| `CcaHc2L4…BzoTN1` | 16.34M SOL | 7% |
| `3N7s9zXM…eWiD5g` | 11.39M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.27M SOL | 10% |
| `8GbwASqd…GJF8iD` | 9.97M SOL | 0% |
| `26pV97Ce…c53dJx` | 8.98M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.93M SOL | 5% |
| `9QU2QSxh…aM29mF` | 7.97M SOL | 7% |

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
