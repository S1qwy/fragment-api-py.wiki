# Purchases and Giveaways

**14.3.2 / Payments**

[Client and Authentication](Client-and-Authentication) / Purchases and Giveaways / [Marketplace](Marketplace-and-Search)

---

## The payment lifecycle

| Result | Meaning | Next step |
|:--|:--|:--|
| `PreparedTransaction` | Unsigned TON messages | Review, sign, and broadcast externally |
| `ExternalPaymentResult` | External EVM invoice | Pay using a separately implemented EVM workflow |
| Purchase or giveaway receipt, `confirmed=False` | Broadcast returned, fulfillment not established | Reconcile the original request |
| Receipt, `confirmed=True` | Purchase polling observed Fragment completion | Record the service receipt |
| `BroadcastUncertainError` | Broadcast outcome unknown | Stop; do not create a replacement payment automatically |

The purchase poller requires `mode="done"`, `need_update=False`, and a returned `req_id` or `id` matching the invoice. A generic page completion or accepted `confirmReq` does not establish fulfillment. Missing correlation leaves `confirmed=False` with an explanation.

This is a service-level signal, not independent proof of every on-chain action.

`transaction_id` and `tx_hash` identify the external message returned by the wallet integration. They are not necessarily the eventual on-chain transaction hash.

## Wallet inspection

`get_wallet() → WalletInfo`

Requires a payer seed and provider key. It does not require full Fragment account cookies merely to read the payer's blockchain balance.

This method uses only your configured wallet seed and provider key.

`balance_nanoton` is the exact native integer balance. `usdt_balance=None` means the token balance could not be obtained, not that it is zero.

## Single purchases

| Method | Parameters | Result |
|:--|:--|:--|
| `purchase("stars", ...)` | `username`, `amount`, `show_sender=True`, `payment_method="gram"` | Purchase receipt, prepared transaction, or EVM invoice |
| `purchase("premium", ...)` | `username`, `months`, `show_sender=True`, `payment_method="gram"` | Purchase receipt, prepared transaction, or EVM invoice |

`purchase` dispatches a type string, dictionary, `PurchaseItem`, or list of items.

Accepted purchase types are `stars` and `premium`. Gram Earnings top-ups have been removed. See [Migrations](Migrations).

For dictionary and model inputs, select the payment method through the method argument. `PurchaseItem` does not contain a per-item payment-method field.

### Validation

- Stars: 50 through 10,000,000.
- Premium: 3, 6, or 12 months.
- Boolean values, numeric strings, and floats are not accepted as integer quantities.
- Recipient inputs support usernames, leading `@`, and public `t.me` links.

## Preparation and external signing

Without both payer credentials, supported TON invoice flows return `PreparedTransaction`.

Preparation still needs a sender account:

1. Explicit `sender_account`, when supplied.
2. An account derived from the configured payer seed.

There is no shared-auth-account fallback. Without either real payer identity, TON preparation raises `ConfigurationError` before initializing the invoice.

Preserve:

- Every message and its integer nanoton amount.
- Binary payloads and `stateInit`.
- The requested sender.
- Expiration.
- Request identifier.
- Confirmation referer.
- The original Fragment session.

The `raw` response is diagnostic source data. Use the final `messages` list when constructing the external transaction.

`confirm_request(req_id, boc, referer="stars/buy")` reports an externally signed transaction. It does not establish fulfillment on its own.

## Native payment accounting

Native TON payments include a separate library fee message based on `FEE_BASIS_POINTS / 100` percent of the explicit native principal, rounded upward to integer nanotons. The version 14 default is `150`, or **1.5%**. Check the constant when using a modified revision. The fee is sent to `FEE_ADDRESS`; it is separate from network fees and voluntary project support.

The fee is not calculated from attached gas or arbitrary service messages.

- USDT-TON invoices do not receive this native percentage fee.
- EVM invoices do not receive a library TON fee message.
- Zero-principal administrative operations do not receive a percentage fee.
- Invoice preparation fails when an exact required native principal is unavailable.
- All messages count toward the wallet message limit.
- Balance preflight includes outgoing messages plus the configured gas reserve.

Inspect the complete prepared message list before external signing.

## Batch purchases

`batch_purchase(items, payment_method="gram") → BatchResult`

Supported payment methods are native TON and USDT-TON, including their aliases.

### Execution contract

- Validate every input before requesting invoices, then prepare all invoices in order.
- Combine their complete invoice messages into one signed external wallet message.
- Sum per-invoice native fees into one fee message; count the configured gas reserve once.
- Sum exact USDT units and check the combined token/native balance requirements.
- Use the earliest invoice expiration and reject duplicate request ids or mixed senders/methods.
- Reject preparation errors, expired invoices, and capacity overflow before sending; never silently split a batch.
- One wallet submission does not guarantee atomic downstream execution or fulfillment. Confirm each invoice separately.

Highload wallets increase the available message capacity while retaining the same single-submission contract.

### Counters and payloads

| Field | Meaning |
|:--|:--|
| `total` | Input item count |
| `succeeded` | Prepared items or items in an accepted wallet submission; not fulfillment |
| `failed` | Items not marked `ok` |
| `chunks_sent` | 0 or 1 known accepted wallet submissions; uncertain sends have 0 |
| `transaction` | Combined unsigned payload for external signing |
| `prepared_transactions` | Component invoices retained for inspection in preparation mode |
| `receipt` | Combined wallet receipt, when available |
| `operation_id` | Durable journal identifier for automatic sends |
| `items` | Per-invoice status and typed result; every `chunk_index` is 0 |

Sign the combined `transaction` once. Do not also send its component `prepared_transactions`.

Validation/preparation errors raise before any send. A blocked preflight raises `BroadcastUncertainError` with `attempted=False` and references the earlier operation. An attempted uncertain batch returns `unknown` item outcomes; inspect its `operation_id` and recorded BOC instead of repeating payment.

Possible item statuses are `prepared`, `broadcast`, `confirmed`, `failed`, and `unknown`.

See [Payment Batches and Recovery](Payment-Batches-and-Recovery) for journal persistence, recovery APIs, and operator resolution.

## Current invoice preparation

Version 14.1.0 uses ordinary Fragment API errors without a dedicated KYC classifier. Live native-TON checks created unpaid requests and obtained unsigned transactions for Stars, Premium, both giveaway types, and Ads top-ups. No transaction was signed or broadcast. Other payment methods, withdrawal links, and asset mutations were not covered by those checks.

## Giveaways

| Method | Parameters |
|:--|:--|
| `giveaway_stars` | `channel`, `winners`, `amount`, `payment_method="gram"` |
| `giveaway_premium` | `channel`, `winners`, `months=3`, `payment_method="gram"` |

### Stars

`amount` is the total package, not the amount per winner.

Allowed packages:

500 · 1,000 · 1,500 · 2,500 · 5,000 · 10,000 · 25,000 · 35,000 · 50,000 · 100,000 · 150,000 · 500,000 · 1,000,000

The maximum winner count is `min(amount // 100, 10_000)`.

There is no global five-winner restriction. For example, 1,000 Stars permits up to 10 winners under local validation.

The SDK does not accept a `duration_days` argument for these methods.

### Premium

- Winners: 1 through 24,000.
- Duration: 3, 6, or 12 months.
- The result's `amount` field contains the duration in months.

## Ads and Gateway

| Method | Purpose |
|:--|:--|
| `recharge_ads(account_id, amount, payment_method="ton")` | Recharge a specified Ads account |
| `get_gateway_price(account_id, credits)` | Quote Gateway credits |
| `recharge_gateway(account_id, credits)` | Recharge Gateway credits |

Ads recharges support GRAM, USDT, and USDC on the payment networks shown above. The `amount` is the requested recharge in GRAM. TON payments may return a prepared transaction. EVM and TRON payments return `ExternalPaymentResult` with an invoice. Gateway recharges use native TON.

Call `get_external_invoice_status(result.invoice)` to read Fragment's latest status for an external invoice. Its `paid` property is true when Fragment reports `confirmed` or `done`. The original `status` field also exposes states such as `underpaid` and `expired`.

Supply the account identifier expected by Fragment. The client does not generally parse arbitrary account URLs into identifiers.

## EVM invoices

The SDK returns invoice data and does not sign EVM transactions.

Before paying externally, verify:

- Actual RPC chain ID.
- Invoice chain ID.
- Token contract.
- Destination.
- Exact raw amount.
- Token decimals.
- Expiration.

Use `invoice_amount_raw` for payment arithmetic. `invoice_amount` is a display float.

A successful EVM transaction receipt is not itself a Fragment fulfillment receipt.

## Reliability boundaries

OS wallet locks coordinate local clients/processes keyed by canonical payer address. All workers must share the same journal and home directory. Multi-host deployments must inject both shared `PaymentStorage` and a distributed `wallet_lock_factory`.

Automatic sends save the signed BOC and invoice contexts before the provider call. A network failure, cancellation, or process exit can leave `unknown`/`sending` state. Resume through `reconcile_payment(operation_id)` with the original Fragment session; it does not rebroadcast.

Do not wrap payment methods in generic retry loops.

---

**Examples:** [Stars](https://github.com/S1qwy/fragment-api-py/blob/main/examples/purchase_stars.py) · [Batches](https://github.com/S1qwy/fragment-api-py/blob/main/examples/batch_purchase.py) · [External signing](https://github.com/S1qwy/fragment-api-py/blob/main/examples/external_signing.py) · [Giveaways](https://github.com/S1qwy/fragment-api-py/blob/main/examples/giveaways.py)

## Review before signing

Pass `on_transfer_prepared` when creating a client that broadcasts TON payments. The async callback receives a deep copy of the unsigned `PreparedTransaction`, including message amounts, destinations, and the request ID. Return to allow signing or raise an exception to stop the payment. The SDK checks expiration again after the callback.

```python
from FragmentAPI import FragmentClient, PreparedTransaction

async def review(payment: PreparedTransaction) -> None:
    if payment.required_nanoton > 10_000_000_000:
        raise ValueError("Payment exceeds the spending limit.")

client = FragmentClient(
    cookies=cookies,
    seed=seed,
    api_key=api_key,
    on_transfer_prepared=review,
)
```

The callback runs while the wallet is locked. Avoid making another payment from the same client or wallet inside it. The SDK calls it only when it is about to execute a prepared TON transaction automatically.
