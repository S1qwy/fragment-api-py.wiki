## My Assets & Bids
*   `get_my_assets(item_type="usernames")`
*   `get_my_bids(item_type="usernames", sort="desc")`

## Assignment
*   `get_assign_accounts(item_type, slug)`
*   `assign_to_telegram(item_type, slug, assign_to=None, wait_for_bot_payment=True)`

## Auction, Selling & Offers
*   `place_bid(item_type, slug, bid)`
*   `start_auction(item_type, slug, min_amount, max_amount=0)`
*   `sell_asset(item_type, slug, price)`
*   `cancel_auction(item_type, slug)`
*   `make_offer(item_type, slug, amount)`
*   `subscribe_to_item(item_type, slug)` / `unsubscribe_from_item(item_type, slug)`

## Telegram Gateway
*   `get_gateway_price(account_id, credits)`
*   `recharge_gateway(account_id, credits)`

## NFT & Withdrawals
*   **Transfer:** `search_nft_transfer_recipient(query)`, `init_nft_transfer(slug, recipient)`, `transfer_nft(req_id, show_sender=True)`
*   **Withdraw NFT:** `init_nft_withdrawal(transaction, keep_gift=False)`, `confirm_nft_withdrawal(...)`
*   **Withdraw Stars:** `init_stars_withdrawal(...)`, `confirm_stars_withdrawal(...)`
*   **Withdraw Ads:** `init_ads_withdrawal(...)`, `confirm_ads_withdrawal(...)`

## Anonymous Numbers (+888)
*   `get_login_code(number)`
*   `toggle_login_codes(number, can_receive)`
*   `terminate_sessions(number)`

## Sessions Control
*   `get_sessions()`
*   `terminate_session(session_id)`
*   `refresh_cookies()`