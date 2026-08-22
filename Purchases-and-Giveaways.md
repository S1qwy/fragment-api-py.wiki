## Wallet
`get_wallet() -> WalletInfo`
Returns address, state, GRAM balance, and USDT balance of the configured wallet. (Requires full auth).

## Single Purchases & Top-ups

Unified method `purchase()`:
```python
result = await client.purchase("stars", username="durov", amount=100)

```

*Also available via specific wrappers:*

* `purchase_stars(username, amount, show_sender=True, payment_method="gram")`
* `purchase_premium(username, months, show_sender=True, payment_method="gram")`
* `topup_gram(username, amount, show_sender=True)` — Ads balance top-up.

## Batch Purchases

Execute multiple purchases as batched on-chain TON transactions.

```python
batch = await client.batch_purchase([
    {"type": "stars", "username": "durov", "amount": 100},
    {"type": "premium", "username": "telegram", "months": 3},
])

```

## Giveaways

* `giveaway_stars(channel, winners, amount, payment_method="gram")`
* `giveaway_premium(channel, winners, months=3, payment_method="gram")`