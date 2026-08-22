## Full Mode — Purchase Stars
```python
import asyncio
from FragmentAPI import FragmentClient

async def main():
    async with FragmentClient(
        cookies={"stel_ssid": "...", "stel_dt": "-180", "stel_token": "...", "stel_ton_token": "..."},
        seed="word1 word2 ... word24",
        api_key="AF...",
        wallet_version="V5R1",
    ) as client:
        result = await client.purchase_stars("durov", 500)
        print(f"Sent 500 Stars! TX: {result.transaction_id}")

asyncio.run(main())

```

## Batch Purchase

```python
async def main():
    async with FragmentClient(cookies="...", seed="...", api_key="...") as client:
        batch = await client.batch_purchase([
            {"type": "stars", "username": "user1", "amount": 100},
            {"type": "premium", "username": "user3", "months": 3},
        ])
        print(f"Results: {batch.succeeded}/{batch.total} succeeded")

```

## EVM Payment Flow

```python
async def main():
    async with FragmentClient(cookies={"stel_ssid": "...", "stel_token": "..."}) as client:
        result = await client.purchase_stars("durov", 100, payment_method="usdc_base")
        inv = result.invoice
        print(f"Send: {inv.invoice_amount} {inv.token_symbol} to: {inv.invoice_address} on {inv.invoice_chain_name}")

```

## Anonymous Number Management

```python
async def main():
    async with FragmentClient(cookies=..., seed=..., api_key=...) as client:
        code_result = await client.get_login_code("+88812345678")
        if code_result.code:
            print(f"Login code: {code_result.code}")
```