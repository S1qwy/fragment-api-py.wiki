# Purchases and Giveaways

**13.0.0 / Payments**

[Client and Authentication](Client-and-Authentication) / Purchases and Giveaways / [Marketplace](Marketplace-and-Search)

---

## The payment lifecycle

| Result | Meaning | Next step |
|:--|:--|:--|
| `PreparedTransaction` | Unsigned TON messages | Review, sign, and broadcast externally |
| `EvmPaymentResult` | External EVM invoice | Pay using a separately implemented EVM workflow |
| Purchase or giveaway receipt, `confirmed=False` | Broadcast returned, fulfillment not established | Reconcile the original request |
| Receipt, `confirmed=True` | Purchase polling observed Fragment completion | Record the service receipt |
| `BroadcastUncertainError` | Broadcast outcome unknown | Stop; do not create a replacement payment automatically |

The current purchase poller recognizes completion when the state response reports `mode="done"` and `need_update=False`.

This is a service-level signal, not independent proof of every on-chain action.

`transaction_id` and `tx_hash` identify the external message returned by the wallet integration. They are not necessarily the eventual on-chain transaction hash.

## Wallet inspection

`get_wallet() → WalletInfo`

Requires a payer seed and provider key. It does not require full Fragment account cookies merely to read the payer's blockchain balance.

The shared authentication wallet is not selected by this method.

`balance_nanoton` is the exact native integer balance. `usdt_balance=None` means the token balance could not be obtained, not that it is zero.

## Single purchases

| Method | Parameters | Result |
|:--|:--|:--|
| `purchase_stars` | `username`, `amount`, `show_sender=True`, `payment_method="gram"` | Purchase receipt, prepared transaction, or EVM invoice |
| `purchase_premium` | `username`, `months`, `show_sender=True`, `payment_method="gram"` | Purchase receipt, prepared transaction, or EVM invoice |
| `topup_gram` | `username`, `amount`, `show_sender=True` | Native TON receipt or preparation |
| `topup_ton` | Same as `topup_gram` | Compatibility alias |

`purchase` dispatches a type string, dictionary, `PurchaseItem`, or list of items.

Accepted purchase types are `stars`, `premium`, `gram`, and `ton`. The latter two select Ads top-up.

For dictionary and model inputs, select the payment method through the method argument. `PurchaseItem` does not contain a per-item payment-method field.

### Validation

- Stars: 50 through 10,000,000.
- Premium: 3, 6, or 12 months.
- Ads top-up: 1 through 1,000,000,000 whole TON.
- Boolean values, numeric strings, and floats are not accepted as integer quantities.
- Recipient inputs support usernames, leading `@`, and public `t.me` links.

## Preparation and external signing

Without both payer credentials, supported TON invoice flows return `PreparedTransaction`.

Preparation still needs a sender account:

1. Explicit `sender_account`, when supplied.
2. An account derived from the configured payer seed.
3. In restricted mode only, the shared authentication account as a fallback.

For a real external signer, use option 1 or 2. Do not assume an invoice prepared for the fallback account can be paid by another wallet.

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

Native TON payments include a separate library fee message of **0.5% of the explicit native principal**, rounded upward to integer nanotons.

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

- Items are processed in order.
- Each invoice has its own preparation or broadcast.
- An invoice's message list is not split to fit wallet limits.
- The SDK does not promise cross-invoice atomicity.
- Highload wallets do not change this per-invoice behavior.
- An unresolved broadcast stops the remaining batch.
- Other caught item errors are recorded and processing continues.

### Counters

| Field | Meaning |
|:--|:--|
| `total` | Input item count |
| `succeeded` | Items marked `ok`, including prepared items |
| `failed` | Items not marked `ok`, including unattempted remainder items |
| `chunks_sent` | Broadcasts whose calls returned successfully |
| `prepared_transactions` | Unsigned invoice results |
| `items` | Per-item status and result |

Do not interpret `succeeded` as “fulfilled purchases”.

Possible item statuses are `prepared`, `broadcast`, `confirmed`, `failed`, and `unknown`.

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
| `recharge_ads(account_id, amount)` | Recharge a specified Ads account |
| `get_gateway_price(account_id, credits)` | Quote Gateway credits |
| `recharge_gateway(account_id, credits)` | Recharge Gateway credits |

These payment flows use native TON and may return prepared transactions when automatic payment is not enabled.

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

The wallet lock is per client instance. Applications using the same payer across several clients or workers must provide their own coordination.

Network failure after a send attempt can leave the outcome unknown. Cancellation and process termination also require application-level reconciliation.

Do not wrap payment methods in generic retry loops.

---

**Examples:** [Stars](https://github.com/S1qwy/fragment-api-py/blob/main/examples/purchase_stars.py) · [Batches](https://github.com/S1qwy/fragment-api-py/blob/main/examples/batch_purchase.py) · [External signing](https://github.com/S1qwy/fragment-api-py/blob/main/examples/external_signing.py) · [Giveaways](https://github.com/S1qwy/fragment-api-py/blob/main/examples/giveaways.py)