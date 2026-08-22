## Recipient Search
Resolve Telegram usernames to internal Fragment IDs:
*   `get_stars_recipient(username)`
*   `get_premium_recipient(username, months=3)`
*   `get_ads_topup_recipient(username)`
*   `get_giveaway_stars_recipient(channel, winners, amount)`
*   `get_giveaway_premium_recipient(channel, winners, months)`

## Marketplace Search
*   `search_usernames(query="", sort=None, filter=None, offset_id=None)`
*   `search_numbers(query="", sort=None, filter=None, offset_id=None)`
*   `search_gifts(query="", collection=None, sort=None, filter=None, view=None, attr=None, offset=None)`

## Asset Information
*   `get_username_info(username) -> UsernameInfo`
*   `get_number_info(number) -> NumberInfo`
*   `get_gift_info(slug) -> GiftInfo`

## Price Queries
*   `get_stars_prices() -> StarsPrices`
*   `get_stars_price(quantity) -> StarsPrice`
*   `get_premium_prices() -> PremiumPrices`

## Transaction History
*(Requires `stel_ton_token`)*
*   `get_stars_history(sort="desc")`
*   `get_premium_history(sort="desc")`
*   `get_topup_history(sort="asc")`
*   `get_orders_history(item_type, username, offset_id)`
*   `get_owners_history(item_type, username, offset_id)`
*   `get_offers_history(item_type, username, offset_id)`