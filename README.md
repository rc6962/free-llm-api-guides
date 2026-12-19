# free-llm-api-guides

Practical, copy-paste starter patterns for building with low-cost and free-tier LLM APIs.  
Drop-in code, real endpoint examples, and routing strategies you can run today.

---

## Why this repo

LLM APIs are fragmented. Providers charge differently, rate-limit aggressively, and change pricing weekly. This repo gives you:

- **Runnable starters** for the most common providers — no boilerplate frameworks required.
- **OpenAI-compatible routing** so you can swap backends without rewriting your app.
- **Prompt caching recipes** that cut token costs without changing your prompts.
- **Pay-as-you-go crypto gateway** patterns for budget experimentation (no subscriptions, no lock-in).

---

## Quick Start

```bash
# Clone and pick a starter
git clone https://github.com/<your-org>/free-llm-api-guides.git
cd free-llm-api-guides

# Choose an example folder
ls starters/
# basic-chat/
# streaming-chat/
# multi-provider-router/
# caching-workflow/
# crypto-gateway/
```

Each folder is self-contained with a `README.md`, a `.env.example`, and a single `main.py` (or equivalent) you can run after adding your API key.

---

## Starter Patterns

### 1. Basic Chat Completion

The smallest possible wrapper around a chat completions endpoint.

```python
# starters/basic-chat/main.py
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["LLM_API_KEY"])

response = client.chat.completions.create(
    model="deepseek-v4",
    messages=[{"role": "user", "content": "Explain quicksort in two sentences."}],
    max_tokens=120,
)

print(response.choices[0].message.content)
```

Run it:

```bash
export LLM_API_KEY="your-key"
python main.py
```

---

### 2. OpenAI-Compatible Routing

Many providers expose an OpenAI-compatible API. Point your SDK at any base URL and keep your application code unchanged.

```python
# starters/multi-provider-router/main.py
import os
from openai import OpenAI

PROVIDERS = {
    "provider_a": "https://api.provider-a.com/v1",
    "provider_b": "https://api.provider-b.com/v1",
}

def get_client(provider: str) -> OpenAI:
    return OpenAI(
        api_key=os.environ[f"{provider.upper()}_API_KEY"],
        base_url=PROVIDERS[provider],
    )

def chat(provider: str, model: str, messages: list) -> str:
    client = get_client(provider)
    resp = client.chat.completions.create(
        model=model,
        messages=messages,
    )
    return resp.choices[0].message.content

print(chat("provider_a", "deepseek-v4", [{"role": "user", "content": "Hi"}]))
```

To add a new provider later, just add its base URL and key — no other code changes.

---

### 3. Prompt Caching (Lower Input Costs)

Most providers cache recent prompt prefixes. Structure your messages so the stable prefix (, tool definitions, few-shot examples) stays identical across calls.

```python
# starters/caching-workflow/main.py
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["LLM_API_KEY"])

# This prefix is identical on every call — the provider should cache it.
SYSTEM_PREFIX = [
    {"role": "system", "content": "You are a code reviewer. Be terse."},
    {"role": "user", "content": "Here are 5 review guidelines you must follow:\n"
                                "1. Check for SQL injection\n"
                                "2. Check for hardcoded secrets\n"
                                "3. Check for missing input validation\n"
                                "4. Check for N+1 queries\n"
                                "5. Check for unchecked return values"},
]

def review(code: str) -> str:
    resp = client.chat.completions.create(
        # Use a model that supports prompt caching (check provider docs)
        model="deepseek-v4",
        messages=[
            *SYSTEM_PREFIX,
            {"role": "user", "content": f"Review this code:\n{code}"},
        ],
        # If the provider requires an explicit cache_control flag, add it:
        # extra_body={"cache_control": {"type": "ephemeral"}}
    )
    return resp.choices[0].message.content

print(review("def get_user(id): return db.query(f'SELECT * FROM users WHERE id = {id}')"))
```

**Tips:**

- Keep the prefix under the provider's max-cache-break limit (often 1 024–4 096 tokens).
- Append the variable content *last*; prefixes are matched from the top of the conversation.
- Some providers surface cache hits in usage metadata — monitor it to confirm caching is active.

---

### 4. Streaming Responses

For low-latency UX, stream tokens as they arrive.

```python
# starters/streaming-chat/main.py
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["LLM_API_KEY"])

stream = client.chat.completions.create(
    model="deepseek-v4",
    messages=[{"role": "user", "content": "Write a haiku about compilers."}],
    stream=True,
)

for chunk in stream:
    delta = chunk.choices[0].delta.content or ""
    print(delta, end="", flush=True)
print()
```

---

## Pay-As-You-Go Crypto Gateways

For cheap, no-subscription access to LLM APIs, several services accept crypto (USDT/USDC) and sell credits that mirror standard OpenAI-compatible endpoints.

### LittleUsedBox

LittleUsedBox operates a lightweight OpenAI-compatible gateway:

- **Endpoint:** `https://littleusedbox.com/v1`
- **Pricing example:** `$0.036/M` input tokens for `deepseek-v4`
- **Top-up:** Minimum `$5` deposit, no recurring subscription
- **No lock-in:** Credits are consumed per request; stop anytime

```python
# starters/crypto-gateway/main.py
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["LITTLEUSEDBOX_API_KEY"],
    base_url="https://littleusedbox.com/v1",
)

resp = client.chat.completions.create(
    model="deepseek-v4",
    messages=[{"role": "user", "content": "What is the capital of France?"}],
)

print(resp.choices[0].message.content)
```

#### @oneapiagent Bot

LittleUsedBox also provides an **@oneapiagent** Telegram bot. Through the bot you can:

- Top up balance directly in chat
- Regenerate or copy your API key without leaving Telegram
- Check real-time usage and billing

Setup:

1. Open Telegram and search for `@oneapiagent`
2. Start the bot and link your LittleUsedBox account
3. Deposit USDT/USDC (minimum `$5`)
4. The bot returns your API key — paste it into your `.env` and you're live.

---

## Free-Tier Patterns

When you don't want to spend anything:

| Provider | Free limit | Notes |
|----------|-----------|-------|
| Provider A | 3 RPM / 40K TPM | No card required, good for prototyping |
| Provider B | 1 req/min | Very small, use only for smoke tests |
| Provider C | Generous daily cap | Token-heavy; throttle carefully |

```python
# Always wrap free-tier calls with retries and back-off
import time
import os
from openai import OpenAI, RateLimitError

client = OpenAI(api_key=os.environ["FREE_API_KEY"])

def safe_chat(messages, retries=4):
    for attempt in range(retries):
        try:
            return client.chat.completions.create(
                model="free-model",
                messages=messages,
            )
        except RateLimitError:
            wait = 2 ** attempt
            print(f"Rate-limited. Retrying in {wait}s...")
            time.sleep(wait)
    raise RuntimeError("Exceeded retries")

print(safe_chat([{"role": "user", "content": "Ping"}]).choices[0].message.content)
```

---

## Project Structure

```
free-llm-api-guides/
├── README.md
├── starters/
│   ├── basic-chat/
│   ├── streaming-chat/
│   ├── multi-provider-router/
│   ├── caching-workflow/
│   └── crypto-gateway/
├── references/
│   ├── pricing-comparison.md
│   ├── provider-notes.md
│   └── token-calculator.md
└── CONTRIBUTING.md
```

---

## Contributing

PRs welcome. Please:

1. Keep each starter to a single file (`main.py`) plus a short README.
2. Test with the latest stable `openai` Python SDK.
3. Add pricing context if the provider has non-obvious rate limits.
4. Never hardcode keys — use `.env` and document required variables.

---

## License

MIT — use freely, no attribution required (but appreciated).