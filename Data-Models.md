All models are Pydantic V2 models imported from `FragmentAPI.types.models` or `FragmentAPI.types.results`.

### Common Results
*   **`PurchaseResult` / `GiveawayStarsResult`**: Contains `transaction_id`, `amount`, `payment_method`.
*   **`BatchResult`**: Contains `total`, `succeeded`, `failed`, `chunks_sent`, and list of `items` (`BatchItemResult`).
*   **`TransactionResult`**: Contains `tx_hash`, `boc`, `seqno_before/after`, `balance_before/after`, `confirmed`.

### EVM Models
*   **`EvmPaymentResult`**: Contains `item_kind`, `target`, `amount`, `payment_method`, and `invoice` (`EvmInvoice`).
*   **`EvmInvoice`**: Contains EVM chain details (`invoice_chain_name`, `invoice_address`), `token_symbol`, `invoice_amount`, `expires_at`, and `page_url`.

### Marketplace Models
*   **`UsernameInfo` / `NumberInfo` / `GiftInfo`**: Contains status, prices (`gram_rate`), auction info, history lists (`bid_history`, `owner_history`), and specific traits (like `attributes` for gifts).

### Assets & Bids
*   **`MyAsset`**: Information about an owned asset (`item_type`, `slug`, `name`, `assigned_to`).
*   **`MyBid`**: Status of a bid placed (`status`, `bid`, `date`).