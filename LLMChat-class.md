## Enforcing rate limits
By default, LLMChat follows the standard wait-then-retry logic when encountering rate limits from the API provider. 
We also provide the functionality to enforce rate limits from the client side by leveraging `asyncio` locks and condition variables, which can significantly increase the token throughput during inference. To enable this functionality, set `enforce_rate_limits=True` when initializing the LLMChat object and pass the appropriate usage tier using the `--inf_usage_tier` CLI argument. 

> [!TIP]
> To determine your usage tier, you can check on the console page of your specifc LLM provider. See README.md for links.

Additional considerations:
1. API usage is computed at the organization level for LLM providers that support organizations (i.e., Anthropic and OpenAI). We currently do not support the ability to enforce collective rate limits across multiple clients.