# Solana State Observatory — Snapshot

Generated **2026-12-15T07:58:21Z** · mainnet-beta · health score **100/100 (healthy)**

> This is an automatically generated diagnostic report, not financial advice. A missing source is shown as unavailable rather than silently replaced with stale data.

## Executive signal

| Network | Current |
|---|---:|
| RPC health | ok |
| Throughput (sampled) | 1.27K tx/s |
| Slot time (sampled) | 0.2177 s |
| Epoch progress | 12.21% |
| Active validators | 635 |
| Delinquent stake | 0.2517% |

## Economic pulse

| Metric | Current | 24h change |
|---|---:|---:|
| SOL price | 55.08 USD | -4.56% |
| DeFi TVL | 3.90B USD | — |
| Stablecoin supply | 12.67B USD | — |
| DEX volume | 822.91M USD | 23.95% |
| Protocol fees | 5.77M USD | 15.27% |

## Anomaly register

| Severity | Metric | Observation | vs rolling baseline |
|---|---|---:|---:|
| CRITICAL | SOL price | 55.08USD | -17.90% |
| CRITICAL | Delinquent stake | 0.25% | +372.68% |
| WARNING | TVL | 3.90BUSD | -12.55% |
| WARNING | DEX volume | 822.91MUSD | -32.34% |

## Validator concentration lens

| Vote account | Activated stake | Commission |
|---|---:|---:|
| `CcaHc2L4…BzoTN1` | 16.50M SOL | 7% |
| `he1iusun…PauBtk` | 16.38M SOL | 0% |
| `3N7s9zXM…eWiD5g` | 11.16M SOL | 0% |
| `51JBzSTU…zgUNAm` | 10.34M SOL | 10% |
| `8GbwASqd…GJF8iD` | 9.97M SOL | 0% |
| `26pV97Ce…c53dJx` | 9.15M SOL | 7% |
| `CatzoSMU…gZDiqb` | 8.88M SOL | 5% |
| `9QU2QSxh…aM29mF` | 8.07M SOL | 7% |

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
