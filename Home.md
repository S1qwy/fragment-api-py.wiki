# Fragment API Python SDK

Complete reference for **fragment-api-py v11.0.0**.

## Installation & Requirements

```bash
pip install fragment-api-py

```

| Requirement | Details |
| --- | --- |
| Python | 3.10 or higher |
| TON wallet seed phrase | 12, 18, or 24 words |
| Fragment cookies | `stel_ssid`, `stel_dt`, `stel_token` (minimum); `stel_ton_token` (for wallet operations) |
| API key | Tonconsole or Toncenter key (required for wallet/transaction operations) |

Get a free Tonconsole API key at [tonconsole.com](https://tonconsole.com/).

## Operating Modes

The library supports three operating modes depending on which parameters you provide:

| Mode | Required Parameters | Available Operations |
| --- | --- | --- |
| **Full mode** | `cookies` (with `stel_ton_token`) + `seed` + `api_key` | All operations: purchases, giveaways, bids, wallet, NFT, withdrawals, gateway, offers |
| **EVM-only mode** | `cookies` (without `stel_ton_token`) | EVM payment methods, read-only search/info methods |
| **Read-only mode** | `cookies` only (no `seed`) | Search, item info, price queries |

## Payment Methods

| Method String | Chain | Token | Behavior |
| --- | --- | --- | --- |
| `"gram"` / `"ton"` | TON (Gram) | GRAM | Automatic on-chain transaction. |
| `"usdt_gram"` / `"usdt_ton"` | TON (Gram) | USDT | Automatic on-chain USDT transfer. |
| `"usdt_eth"` | Ethereum | USDT | Returns `EvmPaymentResult` with invoice details. |
| `"usdt_pol"` | Polygon | USDT | Returns `EvmPaymentResult` with invoice details. |
| `"usdc_eth"` | Ethereum | USDC | Returns `EvmPaymentResult` with invoice details. |
| `"usdc_base"` | BASE | USDC | Returns `EvmPaymentResult` with invoice details. |
| `"usdc_pol"` | Polygon | USDC | Returns `EvmPaymentResult` with invoice details. |

## Support & License

* **Reporting Issues:** Create an [Issue](https://github.com/s1qwy/fragment-api-py/issues) or message in the [Telegram chat](https://t.me/fragment_api_py).
* **Support the Project (TON):** `UQBsyxZvyQxDwAeOxoaWwO2HJoAmCKUoJlS_OpLzWHD9i2Xj`
* **License:** MIT — free for commercial and personal use.