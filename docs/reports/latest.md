# Solana State Observatory — Snapshot

Generated **2026-12-05T00:11:55Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 3.22K tx/s |
| Slot time (sampled) | 0.2129 s |
| Epoch progress | 48.72% |
| Active validators | 639 |
| Delinquent stake | 0.0660% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 56.52 USD | -17.92% |
| DeFi TVL | 4.12B USD | — |
| Stablecoin supply | 11.98B USD | — |
| DEX volume | 2.53B USD | 117.63% |
| Protocol fees | 10.72M USD | 49.86% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| CRITICAL | SOL price | 56.52USD | -20.94% |
| CRITICAL | DEX volume | 2.53BUSD | +71.70% |
| WARNING | TVL | 4.12BUSD | -11.08% |
| WARNING | Delinquent stake | 0.07% | +146.27% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `he1iusun…PauBtk` | 16.53M SOL | 0% |
| `CcaHc2L4…BzoTN1` | 15.96M SOL | 7% |
| `3N7s9zXM…eWiD5g` | 11.62M SOL | 0% |
| `8GbwASqd…GJF8iD` | 10.15M SOL | 0% |
| `51JBzSTU…zgUNAm` | 9.96M SOL | 10% |
| `26pV97Ce…c53dJx` | 9.12M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.88M SOL | 5% |
| `9QU2QSxh…aM29mF` | 8.08M SOL | 7% |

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
