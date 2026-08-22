## Exception Hierarchy
```text
FragmentError (base)
├── ClientError (ConfigurationError, CookieError)
├── FragmentAPIError
│   ├── FragmentPageError / UserNotFoundError / AlreadySubscribedError
│   ├── AnonymousNumberError / ParseError / VerificationError
│   └── TransactionError (ConfirmationTimeout, SeqnoError)
└── OperationError (WalletError, SessionStorageError, RetryExhaustedError, UnexpectedError)

```

## Constants & Limits

| Constant | Value | Description |
| --- | --- | --- |
| `STARS_PURCHASE_MIN / MAX` | `50` / `10,000,000` | Limits for Stars purchase. |
| `GRAM_TOPUP_MIN / MAX` | `1` / `1,000,000,000` | Limits for Ads top-up. |
| `PREMIUM_MONTHS_VALID` | `{3, 6, 12}` | Allowed Premium durations. |
| `STARS_GIVEAWAY_MIN / MAX` | `500` / `1,000,000` | Stars per giveaway winner. |
| `PREMIUM_WINNERS_MIN / MAX` | `1` / `24,000` | Giveaway winners limit. |
| `MIN_GRAM_BALANCE` | `0.01` | Minimum GRAM reserved for gas. |
| `DEFAULT_TIMEOUT` | `30.0` | HTTP timeout in seconds. |
| `WALLET_MAX_MESSAGES["V5R1"]` | `255` | Max messages per TX for V5R1. |