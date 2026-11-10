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

## Migrating to 14.2.0

Use `purchase("stars", username, amount)`, `purchase("premium", username, months=3)`, and `purchase("ton", username, amount)`. Batch remains available through `purchase([...])`. Separate purchase methods and function-style operation adapters are removed.

External payments return `ExternalPaymentResult` containing `ExternalInvoice`. The old EVM class names/modules and error aliases have been removed. For USDT TRON select `usdt_tron`; the SDK returns an unpaid external invoice and does not broadcast TRC-20 transfers. Use canonical `ton` / `usdt_ton` method names, not `gram` aliases. Use `get_sessions`, not `list_sessions`.

## Migrating to 14.1.1

- Remove `shared_auth_seed` and `wallet_auth` constructor arguments.
- Remove reads of `wallet_auth` / `nokyc_mode`; there is no shared mode.
- Replace `NoKycBatchResult` with `BatchResult`.
- Supply cookies for every Fragment HTTP operation. Explicit login and cookie refresh use only your wallet seed.
- The built-in public seed, shared-mode allowlist, module and example are deleted.

## Migrating to 14.1.0

| Previous API | Version 14.1.0 |
|:--|:--|
| `/my/profile` | `get_profile()` reads the full main-page header |
| `ProfileInfo.identity_verified`, `wallet_verified` | Removed; the current page does not expose these fields |
| Profile username | Empty string because the current header does not expose it |
| Dedicated `VerificationError` | Import alias of `FragmentAPIError`; catch ordinary API errors |
| Stars giveaway search with package fields | Only `query` is sent; package and winner validation remains local |
| Tonviewer-only wallet parsing | Current `gram.org/address/` links and legacy Tonviewer links are supported |

## Migrating to 14.0.0

| Version 13 behavior | Version 14 behavior |
|:--|:--|
| Separate invoice broadcasts in a batch | Prepare all invoices, then submit one wallet message |
| Continue after some item preparation errors | Raise before sending if batch preparation fails |
| Arbitrarily large batches | Reject capacity overflow without automatically splitting |
| Shared auth wallet can be a fallback sender | Require an explicit sender account or payer seed |
| Generic page completion can confirm a purchase | Require completion correlated with the invoice id |
| Payment recovery is application-owned | Durable signed-intent journal and recovery APIs |
| A client-instance lock coordinates sends | OS payer lock across local processes; shared adapters for multiple hosts |
| Historical native service fee | 1.5% of explicit native principal, separate from network fees |

Preserve `~/.fragment-api` or configure persistent payment storage, keep the original Fragment session for invoice confirmation, and use `BatchResult.transaction` for a single external signature. Do not also broadcast the component invoices. See [Payment Batches and Recovery](Payment-Batches-and-Recovery).

## Migrating to 13.0.0

| Previous behavior or assumption | Version 13 |
|:--|:--|
| MarketApp fallback | Removed; restricted wallet-proof authentication replaces it |
| `marketapp_token` | Removed from the constructor |
| `MarketAppAPIError` | Removed |
| “No KYC” as a guarantee | Not provided |
| Batch means one transaction | Version 13 processed invoices separately; version 14 restores one combined wallet submission |
| Sent means delivered | Check fulfillment fields |
| Confirmation from seqno or balance changes | Not used as proof of this invoice |
| Highload version `HIGHLOAD_V3` | Use `HighloadV3R1` |
| Sender can always be changed after preparation | Preserve the requested sender identity |
| All USDT lookup failures mean zero balance | An unavailable balance can be `None` |
| Float and boolean quantities are accepted | Integer inputs are strict |
| Shared session can manage an account | Account operations are blocked |

Supported compatibility names include `ConfigError`, `purchase("ton", ...)`, `purchase("ton", ...)`, `gram` payment aliases, `ton_price`, `ton_rate`.

## Release 14.1.1

Shared authentication is removed entirely. Missing cookies fail locally, explicit login uses the caller's wallet, and all batches return `BatchResult`.

## Release 14.1.0

- Remove KYC-specific error classification and obsolete verification fields.
- Read account details from the full page header after removal of `/my/profile`.
- Update Stars giveaway recipient search to the current frontend payload.
- Restore owner and history wallet parsing for Gram explorer links.
- Validate five native invoice preparation flows without signing or paying.

Live checks on November 2, 2026 returned request IDs and unsigned transactions for Stars, Premium, both giveaway types, and Ads top-ups without a KYC challenge in the tested session. The account's earlier verification status is unknown. Withdrawals and asset mutations were not exercised. These observations do not establish site-wide policy.

## Release 14.0.0

- Batches validate and prepare all invoices before a single wallet submission; capacity/preparation failures send nothing.
- Native fees use `FEE_BASIS_POINTS / 100` percent (`150` means 1.5%), independently of network fees.
- A signed BOC and invoice contexts are journaled before automatic broadcast.
- `get_payment`, `list_payments`, `reconcile_payment`, and evidence-based `resolve_payment` support recovery without automatic repayment.
- TON preparation requires a real payer seed or complete `sender_account`; the shared auth wallet is never a payer.
- Fulfillment requires a completion response matching the invoice id; uncorrelated page state stays unconfirmed.

See [Payment Batches and Recovery](Payment-Batches-and-Recovery) for the execution contract and deployment requirements.

## Security and operational boundaries

- Do not print mnemonics, cookies, OAuth tokens, login codes, or signed BOCs.
- Session storage is not an encrypted secret vault.
- Reconcile uncertain broadcasts instead of creating replacement payments.
- OS wallet locks coordinate local clients/processes sharing the same home and journal. Multiple hosts need shared storage and a distributed lock factory.
- Server behavior and HTML can change without an SDK release.

This is an unofficial project, not an official Fragment or Telegram API.

---

[Repository](https://github.com/S1qwy/fragment-api-py) · [Examples](Examples) · [Issues](https://github.com/S1qwy/fragment-api-py/issues)
