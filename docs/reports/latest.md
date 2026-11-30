# Solana State Observatory — Snapshot

Generated **2026-11-30T01:19:38Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.72K tx/s |
| Slot time (sampled) | 0.2152 s |
| Epoch progress | 86.68% |
| Active validators | 652 |
| Delinquent stake | 0.0317% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 71.79 USD | 2.09% |
| DeFi TVL | 4.60B USD | — |
| Stablecoin supply | 12.54B USD | — |
| DEX volume | 883.49M USD | 9.53% |
| Protocol fees | 5.48M USD | 0.14% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| WARNING | DEX volume | 883.49MUSD | -41.52% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `he1iusun…PauBtk` | 16.82M SOL | 0% |
| `CcaHc2L4…BzoTN1` | 15.95M SOL | 7% |
| `3N7s9zXM…eWiD5g` | 12.44M SOL | 0% |
| `8GbwASqd…GJF8iD` | 10.24M SOL | 0% |
| `51JBzSTU…zgUNAm` | 9.93M SOL | 10% |
| `CatzoSMU…gZDiqb` | 9.63M SOL | 5% |
| `26pV97Ce…c53dJx` | 9.31M SOL | 7% |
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
