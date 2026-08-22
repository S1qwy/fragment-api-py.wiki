# Client Configuration & Authentication

## FragmentClient Constructor

```python
FragmentClient(
    cookies: dict | str,
    seed: str | None = None,
    api_key: str | None = None,
    api_provider: str = "tonapi",
    wallet_version: str = "V5R1",
    timeout: float = 30.0,
    proxy: str | None = None,
    session_storage: SessionStorage | None = None,
    session_id: str | None = None,
    auto_refresh_cookies: bool = False,
)

```

### Cookie Formats

The `cookies` parameter accepts dict, JSON string, or a semicolon-separated string:

```python
# Dict
cookies = {"stel_ssid": "abc123", "stel_dt": "-180", "stel_token": "xyz789"}

# String
cookies = "stel_ssid=abc123; stel_dt=-180; stel_token=xyz789; stel_ton_token=tok456"

```

### Session Storage

The library provides built-in session storage backends for persisting cookies.

**FileSessionStorage:**

```python
from FragmentAPI import FileSessionStorage
storage = FileSessionStorage(directory=".fragment_sessions")

```

**RedisSessionStorage:**

```python
from FragmentAPI import RedisSessionStorage
storage = RedisSessionStorage(redis_url="redis://localhost:6379/0")

```

## Authentication

### `FragmentClient.authenticate()` (static)

Performs full Fragment authentication using TON wallet proof and optionally Telegram OAuth. Returns session cookies.

```python
cookies = await FragmentClient.authenticate(
    seed="word1 word2 ... word24",
    wallet_version="V5R1",
    phone="+71234567890",
    print_qr=True,
    on_status=my_callback,
    timeout=30.0,
)

```