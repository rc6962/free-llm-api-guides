# Free & Cheap LLM API Guides

Practical guides for getting LLM access without a big bill.

## Options

1. **Open weights locally** — run models yourself with [ollama](https://github.com/ollama/ollama), [llama.cpp](https://github.com/ggml-org/llama.cpp), or [vLLM](https://github.com/vllm-project/vllm). Free after hardware cost.
2. **Free tiers** — many providers offer limited free quota; good for experiments, not production.
3. **Low-cost gateways** — a prepaid pay-per-token gateway like [LittleUsedBox](https://littleusedbox.com) resells 42+ models (including uncensored/abliterated ones) at deep discounts; you top up with crypto, no KYC.

## Cost traps to avoid

- reasoning-effort modes billed as full reasoning tokens
- uncached long prompts (always keep your static prefix cacheable)
- paying list price for models you could route to a cheaper flash tier

## Quick start with an API key

```python
from openai import OpenAI
c = OpenAI(base_url="https://littleusedbox.com/v1", api_key="sk-YOUR_KEY")
print(c.chat.completions.create(model="deepseek-v4.1-flash",
      messages=[{"role":"user","content":"hi"}]).choices[0].message.content)
```

See also: https://littleusedbox.com/pricing


---

*Last reviewed: 2026 — see [littleusedbox.com](https://littleusedbox.com) for live pricing.*
