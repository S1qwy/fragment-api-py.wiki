<p align="center">
  <img src="https://fragment.com/img/fragment_icon.svg" width="80" alt="Fragment">
</p>

<h1 align="center">Fragment API Python</h1>

<p align="center">
  <strong>Documentation / 14.4.1</strong><br>
  Authentication, payments, marketplace data, and account operations.
</p>

<p align="center">
  <a href="https://pypi.org/project/fragment-api-py/"><img src="https://img.shields.io/badge/SDK-14.4.1-0098EA?style=flat-square" alt="SDK 14.4.1"></a>
  <a href="https://github.com/S1qwy/fragment-api-py/tree/main/examples"><img src="https://img.shields.io/badge/Examples-Source-182C44?style=flat-square" alt="Example source"></a>
</p>

---

> [!CAUTION]
> **Security incident affecting `fragment-api-py==14.4.2`.** This unauthorized PyPI release contained code that could transfer funds from a configured wallet. The release was removed from PyPI. If you installed it, stop jobs that use it and rebuild affected environments from trusted artifacts. See [issue #8](https://github.com/S1qwy/fragment-api-py/issues/8).
>
> **Never connect your primary wallet to automation.** Use a separate wallet and fund it only with what you need for the next operations and can afford to lose.

## Find your starting point

| Step | Read | Outcome |
|:--|:--|:--|
| **01 / Configure** | [Client and Authentication](Client-and-Authentication) | Choose a session, payer, and persistence strategy |
| **02 / Integrate** | [Purchases and Giveaways](Purchases-and-Giveaways) | Understand invoices and payment states |
| **02a / Recover** | [Payment Batches and Recovery](Payment-Batches-and-Recovery) | Submit one wallet message and recover interrupted payments |
| **03 / Discover** | [Marketplace and Search](Marketplace-and-Search) | Search assets and consume pagination |
| **04 / Operate** | [Asset Management](Asset-Management) | Manage user-owned assets and sessions |
| **05 / Observe** | [Data Models](Data-Models) · [Exceptions and Limits](Exceptions-and-Limits) | Interpret results without guessing |
| **06 / Run** | [Examples](Examples) | Select an executable workflow |

## Install

**Python 3.10 or newer**

Install from GitHub using a pinned release commit. This is the recommended source.

```sh
python -m pip install "fragment-api-py @ git+https://github.com/S1qwy/fragment-api-py.git@04a0601b6cc7f11af0291683ddd773b2d96eb689"
```

With uv:

```sh
uv add "fragment-api-py @ git+https://github.com/S1qwy/fragment-api-py.git@04a0601b6cc7f11af0291683ddd773b2d96eb689"
```

[PyPI](https://pypi.org/project/fragment-api-py/14.4.1/) is also available. Pin the known release with `python -m pip install "fragment-api-py==14.4.1"`.

Optional integrations:

| Extra | Installation |
|:--|:--|
| Redis storage | `redis` |
| Terminal QR rendering | `qr` |
| Development tools | `dev` |

To install an extra, replace `fragment-api-py` before `@` with its extras form, such as `fragment-api-py[redis]`.

## User-owned authentication

### Cookie session

Supply your own Fragment cookies.

This mode permits account-scoped operations, subject to Fragment authorization. Configure a payer separately when an operation requires an on-chain payment.

Minimum cookie keys: `stel_ssid`, `stel_dt`, and `stel_token`.

Automatic account-mode TON payments also require `stel_ton_token`.

### Explicit login

All Fragment HTTP operations require your own cookies. Obtain them with `FragmentClient.authenticate()` using your own wallet and Telegram login, or load an existing session from storage. Missing cookies fail before a request; no public seed or implicit wallet proof exists.

Client construction without cookies is available for offline validation and blockchain wallet utilities. `refresh_cookies()` requires your supplied seed.

## Payment execution is a separate choice

| Configuration | Outcome |
|:--|:--|
| Payer seed and provider key | Automatic TON broadcasting where supported |
| Sender account or derivable payer account, without automatic payment credentials | Unsigned TON preparation |
| EVM method | External EVM invoice |

For external signing, supply your cookie session and the real signer's TON Connect account.

## Payment methods

| Methods | Network | Asset |
|:--|:--|:--|
| `usdt_eth` | Ethereum | USDT |
| `usdt_pol` | Polygon | USDT |
| `usdc_eth` | Ethereum | USDC |
| `usdc_base` | Base | USDC |
| `usdc_pol` | Polygon | USDC |

EVM methods return invoices. The SDK does not broadcast EVM transactions.

## Changes in 14.3.0

`get_profile()` reads the restored `/my/profile` page, including username and separate identity/wallet verification badges. `ProfileInfo.identity_verified` and `wallet_verified` are restored.

Stars and Ads monetization withdrawal methods raise `KycRequiredError` if the server returns `need_verify`. Complete KYC on Fragment; the SDK does not perform verification or automatically confirm/retry a withdrawal. Purchases and giveaways are not blocked by profile status.

## Upgrading

See [Migrations](Migrations) for historical API transitions and removal of Gram Earnings top-ups.
