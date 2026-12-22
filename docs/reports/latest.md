# Solana State Observatory — Snapshot

Generated **2026-12-22T07:02:42Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.49K tx/s |
| Slot time (sampled) | 0.2180 s |
| Epoch progress | 55.01% |
| Active validators | 641 |
| Delinquent stake | 0.0368% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 56.64 USD | -4.33% |
| DeFi TVL | 3.96B USD | — |
| Stablecoin supply | 12.39B USD | — |
| DEX volume | 919.17M USD | 6.82% |
| Protocol fees | 5.50M USD | 5.39% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| — | No anomaly detected | — | — |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `CcaHc2L4…BzoTN1` | 16.71M SOL | 7% |
| `he1iusun…PauBtk` | 16.29M SOL | 0% |
| `3N7s9zXM…eWiD5g` | 11.07M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.43M SOL | 10% |
| `8GbwASqd…GJF8iD` | 9.99M SOL | 0% |
| `26pV97Ce…c53dJx` | 9.24M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.93M SOL | 5% |
| `9QU2QSxh…aM29mF` | 8.10M SOL | 7% |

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
