# Solana State Observatory — Snapshot

Generated **2026-12-12T02:51:55Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.47K tx/s |
| Slot time (sampled) | 0.2151 s |
| Epoch progress | 13.83% |
| Active validators | 635 |
| Delinquent stake | 0.2315% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 57.53 USD | -0.65% |
| DeFi TVL | 4.03B USD | — |
| Stablecoin supply | 12.84B USD | — |
| DEX volume | 1.10B USD | -0.53% |
| Protocol fees | 5.71M USD | -0.13% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| CRITICAL | SOL price | 57.53USD | -17.71% |
| CRITICAL | Delinquent stake | 0.23% | +439.63% |
| WARNING | TVL | 4.03BUSD | -11.89% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `he1iusun…PauBtk` | 16.35M SOL | 0% |
| `CcaHc2L4…BzoTN1` | 16.33M SOL | 7% |
| `3N7s9zXM…eWiD5g` | 11.40M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.24M SOL | 10% |
| `8GbwASqd…GJF8iD` | 9.97M SOL | 0% |
| `26pV97Ce…c53dJx` | 8.99M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.93M SOL | 5% |
| `9QU2QSxh…aM29mF` | 7.99M SOL | 7% |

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
