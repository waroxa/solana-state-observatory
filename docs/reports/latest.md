# Solana State Observatory — Snapshot

Generated **2026-11-30T10:36:42Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.18K tx/s |
| Slot time (sampled) | 0.2144 s |
| Epoch progress | 22.85% |
| Active validators | 651 |
| Delinquent stake | 0.0768% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 71.47 USD | 3.10% |
| DeFi TVL | 4.62B USD | — |
| Stablecoin supply | 12.49B USD | — |
| DEX volume | 862.24M USD | 6.90% |
| Protocol fees | 5.64M USD | 3.09% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| CRITICAL | Delinquent stake | 0.08% | +186.57% |
| WARNING | TPS | 1.18Ktx/s | -27.15% |
| WARNING | DEX volume | 862.24MUSD | -42.90% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `he1iusun…PauBtk` | 17.11M SOL | 0% |
| `CcaHc2L4…BzoTN1` | 15.97M SOL | 7% |
| `3N7s9zXM…eWiD5g` | 12.44M SOL | 0% |
| `8GbwASqd…GJF8iD` | 10.24M SOL | 0% |
| `51JBzSTU…zgUNAm` | 9.94M SOL | 10% |
| `CatzoSMU…gZDiqb` | 9.67M SOL | 5% |
| `26pV97Ce…c53dJx` | 9.23M SOL | 7% |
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
