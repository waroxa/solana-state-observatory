# Solana State Observatory — Snapshot

Generated **2026-12-12T18:08:31Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 2.18K tx/s |
| Slot time (sampled) | 0.2146 s |
| Epoch progress | 73.24% |
| Active validators | 637 |
| Delinquent stake | 0.2018% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 57.73 USD | 1.27% |
| DeFi TVL | 4.04B USD | — |
| Stablecoin supply | 12.86B USD | — |
| DEX volume | 1.11B USD | 0.12% |
| Protocol fees | 9.16M USD | 52.91% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| CRITICAL | SOL price | 57.73USD | -16.90% |
| CRITICAL | Delinquent stake | 0.20% | +327.09% |
| WARNING | TVL | 4.04BUSD | -11.45% |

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
