---
title: Python SDK
description: Using the RocketFlag SDK in your Python applications.
---

The RocketFlag Python SDK is a stdlib-only client for evaluating flags from Python 3.9+ applications.

### Installation

```bash
pip install rocketflag
```

### Basic Usage

```python
from rocketflag import create_client

rocketflag = create_client()

flag = rocketflag.get_flag("ABC123def456")
if flag.enabled:
    print(f'Feature "{flag.name}" is enabled!')
```

You can also construct `Client` directly:

```python
from rocketflag import Client

client = Client()
flag = client.get_flag("ABC123def456")
```

### Advanced Usage

#### Working with Cohorts

Pass a cohort identifier to target specific users:

```python
flag = rocketflag.get_flag("ABC123def456", {"cohort": "user@example.com"})
```

#### Attributes and sticky rollouts

Add a `targetingKey` for sticky percentage rollouts, and any other keys as audience attributes:

```python
flag = rocketflag.get_flag(
    "ABC123def456",
    {"targetingKey": "user-42", "plan": "pro", "country": "AU"},
)
```

Percentage rollouts are sticky per key: the same `targetingKey` (or, without one, the same `cohort`) gets the same answer every time, so send a stable user identifier. Other keys are matched against the flag's [audience](/guides/audiences/) and are only read when the flag has one. Matching is exact and case-sensitive, and an attribute you do not send never matches. `cohort`, `env` and `targetingKey` are reserved and cannot be audience attributes. No SDK signature changed: this is the same context you already pass. See [Sticky rollouts](/guides/feature-flags/#sticky-rollouts). With caching on, each distinct `targetingKey` is a separate cache entry.

Context values must be `str`, `int`, `float`, or `bool`. `None` raises `ValueError`, so leave out an attribute you do not have. `UserContext` and `ContextValue` are exported from `rocketflag` for type annotations.

#### Working with Group Flags (Environments)

When using Group Flags, specify the environment (environment names may contain letters, numbers, hyphens, and underscores):

```python
flag = rocketflag.get_flag("ABC123def456", {"env": "production"})
```

### Custom Configuration

```python
rocketflag = create_client("v1", "https://your-custom-proxy.com", timeout_seconds=5.0)
```

HTTP requests default to a `10.0`-second timeout (`timeout_seconds`). You can set it on `Client(...)` / `create_client(...)` or override it per call on `get_flag(..., timeout_seconds=...)` and `get_flag_async(..., timeout_seconds=...)`.

### Caching Responses

Opt-in in-memory cache keyed by flag ID **and** user context:

```python
# Cache flag responses for 5 minutes.
rocketflag = create_client(ttl_seconds=300)

flag = rocketflag.get_flag("ABC123def456", {"cohort": "beta"})

# Force a fresh fetch.
flag = rocketflag.get_flag("ABC123def456", ttl_seconds=0)
```

Without a client default or per-call TTL, every call hits the API. Each distinct context is its own cache entry, so a `targetingKey` per user means an entry per user. The cache is thread-safe, holds at most 10,000 entries by default, and evicts the least recently used (LRU) entry when full. You can configure the limit with `max_entries`:

```python
rocketflag = create_client(ttl_seconds=300, max_entries=50_000)
```

### Local Evaluation (Teams+)

For in-memory evaluation with background `ETag` polling and automatic hit reporting, see the [Local Evaluation guide](/guides/local-evaluation/):

```python
from rocketflag import LocalConfig, create_client

with create_client(
    local_eval=LocalConfig(
        token="rf_...",
        environment="prod",
        # report_hits=False,  # aggregated hit reporting is on by default
    )
) as rocketflag:
    rocketflag.wait_ready(timeout=5.0)
    flag = rocketflag.get_flag("ABC123def456", {"targetingKey": user.id, "plan": "pro"})
```

For `asyncio` / FastAPI services, use `await rocketflag.get_flag_async(...)`.

### Error Handling

```python
from rocketflag import APIError, InvalidResponseError, NetworkError, create_client

rocketflag = create_client()

try:
    flag = rocketflag.get_flag("ABC123def456")
except APIError as err:
    print(f"API Error: {err.status} {err.status_text}")
except InvalidResponseError as err:
    print(f"Invalid Response Error: {err}")
except NetworkError as err:
    print(f"Network Error: {err}")
```

- `APIError`: non-OK HTTP status (includes `status` / `status_text`). A `404` means the flag ID is unknown.
- `InvalidResponseError`: body is not JSON or not a flag object.
- `NetworkError`: connection failure.

All three inherit from `RocketFlagError` if you want to catch any SDK error with a single `except RocketFlagError:`.

### Source

- GitHub: [RocketFlag/python-sdk](https://github.com/RocketFlag/python-sdk)
- PyPI: [rocketflag](https://pypi.org/project/rocketflag/)
