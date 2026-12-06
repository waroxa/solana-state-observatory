# Solana State Observatory — Snapshot

Generated **2026-12-06T13:28:10Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.35K tx/s |
| Slot time (sampled) | 0.2136 s |
| Epoch progress | 94.09% |
| Active validators | 639 |
| Delinquent stake | 0.0594% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 61.07 USD | 12.45% |
| DeFi TVL | 4.12B USD | — |
| Stablecoin supply | 11.77B USD | — |
| DEX volume | 2.23B USD | -5.40% |
| Protocol fees | 6.79M USD | -21.18% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| WARNING | SOL price | 61.07USD | -13.41% |
| WARNING | TVL | 4.12BUSD | -10.66% |
| WARNING | DEX volume | 2.23BUSD | +47.61% |
| WARNING | Delinquent stake | 0.06% | +87.68% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `he1iusun…PauBtk` | 16.35M SOL | 0% |
| `CcaHc2L4…BzoTN1` | 16.11M SOL | 7% |
| `3N7s9zXM…eWiD5g` | 11.31M SOL | 0% |
| `8GbwASqd…GJF8iD` | 10.15M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.00M SOL | 10% |
| `26pV97Ce…c53dJx` | 9.02M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.86M SOL | 5% |
| `9QU2QSxh…aM29mF` | 7.92M SOL | 7% |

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
