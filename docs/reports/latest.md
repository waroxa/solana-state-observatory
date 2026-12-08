# Solana State Observatory — Snapshot

Generated **2026-12-08T03:10:57Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.58K tx/s |
| Slot time (sampled) | 0.2134 s |
| Epoch progress | 41.46% |
| Active validators | 637 |
| Delinquent stake | 0.0406% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 59.16 USD | -3.85% |
| DeFi TVL | 4.13B USD | — |
| Stablecoin supply | 12.91B USD | — |
| DEX volume | 1.38B USD | 14.57% |
| Protocol fees | 6.29M USD | 9.92% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| CRITICAL | SOL price | 59.16USD | -15.88% |
| WARNING | TVL | 4.13BUSD | -10.07% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `he1iusun…PauBtk` | 16.27M SOL | 0% |
| `CcaHc2L4…BzoTN1` | 16.18M SOL | 7% |
| `3N7s9zXM…eWiD5g` | 11.05M SOL | 0% |
| `8GbwASqd…GJF8iD` | 10.15M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.08M SOL | 10% |
| `26pV97Ce…c53dJx` | 9.03M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.86M SOL | 5% |
| `9QU2QSxh…aM29mF` | 7.93M SOL | 7% |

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
