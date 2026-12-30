# Solana State Observatory — Snapshot

Generated **2026-12-30T11:16:11Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.71K tx/s |
| Slot time (sampled) | 0.2160 s |
| Epoch progress | 10.71% |
| Active validators | 638 |
| Delinquent stake | 0.0327% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 60.28 USD | 1.52% |
| DeFi TVL | 4.11B USD | — |
| Stablecoin supply | 12.22B USD | — |
| DEX volume | 1.12B USD | -7.66% |
| Protocol fees | 6.25M USD | 4.71% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| — | No anomaly detected | — | — |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `CcaHc2L4…BzoTN1` | 17.26M SOL | 7% |
| `he1iusun…PauBtk` | 16.30M SOL | 0% |
| `3N7s9zXM…eWiD5g` | 11.62M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.51M SOL | 10% |
| `8GbwASqd…GJF8iD` | 9.89M SOL | 0% |
| `26pV97Ce…c53dJx` | 9.18M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.91M SOL | 5% |
| `9QU2QSxh…aM29mF` | 8.17M SOL | 7% |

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
