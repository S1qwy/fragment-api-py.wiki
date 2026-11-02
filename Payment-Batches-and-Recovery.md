# Payment Batches and Recovery

> [!NOTE]
> This page describes version 14.1.0, retaining the payment contract introduced in 14.0.0. Integrators upgrading from version 13
> should read the [migration notes](Home#migrating-to-1400).

[Home](Home) / [Purchases and Giveaways](Purchases-and-Giveaways) / Payment Batches and Recovery

`batch_purchase(items)` and `purchase(items)` prepare every invoice, combine
their messages, and broadcast **one signed wallet message**. The SDK does not
silently split a batch into several transactions. This is one wallet submission;
downstream contract execution and Fragment fulfillment are not an all-or-nothing
database transaction. Some invoices can complete while others remain pending.

## Before broadcasting

All inputs are validated before requesting invoices. Every invoice must use the
same payer and payment method. The combined transaction uses the earliest invoice
expiration, sums exact USDT units when applicable, and checks the wallet's message
capacity including the service fee. A preparation error, expired invoice, low
balance, or capacity error sends nothing. Use a smaller batch or an appropriate
highload wallet when capacity is exceeded.

The native service fee is `FEE_BASIS_POINTS / 100` percent of each invoice's
principal, rounded upward to integer nanotons. The version 14 default is `150`, which charges **1.5%**. This fee is separate from network fees and goes to
`FEE_ADDRESS` in `FragmentAPI/types/constants.py`. It is not an optional donation.
USDT and external EVM payments do not receive this native percentage fee.
The batch preserves the sum of per-invoice fees and sends it as one fee message.
The gas reserve is counted once for the combined wallet submission; it is a
configured reserve, not an exact network fee estimate for every wallet/batch.

Without automatic payment credentials, `BatchResult.transaction` is the combined
unsigned transaction to review and sign. `prepared_transactions` retains the
individual invoices for inspection: do not sign both those and the combined
transaction. A real payer seed or complete `sender_account` is required even in
restricted wallet-auth mode. The shared authentication wallet is never a payer.

## Understanding the result

- `chunks_sent` is 0 or 1. An uncertain send has 0 known accepted broadcasts;
  its item status is `unknown` and it must not be retried automatically.
- All broadcast items share the same wallet message identifier and operation id.
- `succeeded` counts accepted broadcasts (or prepared items in preparation mode),
  not fulfilled purchases. Inspect each item's `status` and `confirmed` field.
- `confirmed=True` requires completion correlated with that invoice's request id.
  A generic page `done` response or an accepted `confirmReq` is insufficient.
  If Fragment omits the request id, the result deliberately remains `broadcast`
  with a confirmation explanation. Live endpoint behavior may vary.
- `transaction_id`/`tx_hash` is the normalized external wallet-message identifier;
  it is not necessarily the final on-chain transaction hash.

The client serializes invoice workflows because Fragment maintains session state.
This does not prevent one batch from containing many invoice messages. Do not
share one mutable Fragment cookie session between independent concurrent workers.

## Durable recovery

Automatic sends use `SQLitePaymentStorage` by default at
`~/.fragment-api/payments.sqlite3`. The SDK signs locally and commits the original
invoice contexts, message hash and signed BOC **before** calling the provider.
No mnemonic, provider API key, or session cookies are stored in this journal.
Treat signed BOCs as sensitive; the journal creates its directory/file with
private POSIX modes, and Windows uses the account's directory ACLs. Configure
your deployment's persistent volume and backups; ephemeral home directories
cannot provide restart recovery. Records are not automatically pruned.

```python
from FragmentAPI import FragmentClient, SQLitePaymentStorage

async with FragmentClient(
    cookies=original_cookies,
    payment_storage=SQLitePaymentStorage("/persistent/fragment/payments.sqlite3"),
) as client:
    records = await client.list_payments()
    record = await client.get_payment(operation_id)
    record = await client.reconcile_payment(operation_id)
```

`reconcile_payment` reports the recorded BOC using the original Fragment session
and resumes invoice confirmation. It never sends another blockchain payment.
Use `BroadcastUncertainError.operation_id`, `BatchResult.operation_id`, or list
the journal after a cancelled task. Cancellation still propagates as
`asyncio.CancelledError`; cancellation during a send leaves recoverable state.
An abrupt process exit can leave `sending`, which is also treated as uncertain.

An unresolved operation blocks further sends from that payer, and recorded
invoice ids cannot be paid again through a differently composed batch. For
ordinary wallets, a seqno change coordinates the next send; it never proves
Fragment fulfillment. A seqno polling timeout also blocks further sends until
reconciled or explicitly resolved.

If invoice-scoped evidence is unavailable, inspect the recorded message on-chain.
Only after independently verifying the result may an operator call:

```python
await client.resolve_payment(
    operation_id,
    outcome="settled",  # wallet message processed; not a fulfillment assertion
    evidence="Verified on-chain transaction: <transaction hash / explorer reference>",
)
```

`outcome="not_broadcast"` means it cannot still execute: verify absence on-chain
AND expiration, not merely a temporary missing lookup. This operator API records
your evidence; it does not verify it. Neither outcome resends the original
operation or claims a purchase was fulfilled.

## Multiple clients and hosts

By default an OS file lock keyed by canonical payer address coordinates clients
and processes on one host, including different working directories. Locks live
under `~/.fragment-api/wallet-locks`; do not delete their files while running.
They are released by the OS on process exit. All workers must use the same
journal and OS-user home directory for the local guarantees to apply.

For multiple hosts inject both a shared `PaymentStorage` implementation and
`wallet_lock_factory(address)`, returning an async context manager for a shared
distributed lock. The lock must cover signing, durable intent, send and wallet
sequence observation; it must remain exclusive for the entire operation. A
local SQLite database plus local file locks cannot coordinate different hosts.


---

[Client and Authentication](Client-and-Authentication) · [Data Models](Data-Models) · [Exceptions and Limits](Exceptions-and-Limits)
