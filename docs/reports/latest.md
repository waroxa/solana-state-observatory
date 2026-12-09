# Solana State Observatory — Snapshot

Generated **2026-12-09T12:45:08Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.48K tx/s |
| Slot time (sampled) | 0.2142 s |
| Epoch progress | 72.50% |
| Active validators | 636 |
| Delinquent stake | 0.0542% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 61.79 USD | 2.83% |
| DeFi TVL | 4.20B USD | — |
| Stablecoin supply | 12.90B USD | — |
| DEX volume | 1.04B USD | -27.83% |
| Protocol fees | 5.84M USD | -7.87% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| WARNING | SOL price | 61.79USD | -12.00% |
| WARNING | TVL | 4.20BUSD | -8.28% |
| WARNING | DEX volume | 1.04BUSD | -27.04% |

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
