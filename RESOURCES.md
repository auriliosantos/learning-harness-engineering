# LLM Harness Engineering Resources

## Knowledge

- [Docs: Ollama API & CLI](https://github.com/ollama/ollama/blob/main/docs/api.md)
  The primary tool for managing and serving open models locally on Windows. Use for: running Llama-3, Qwen-2.5, and other quantized models locally using the RTX 4060 Ti.
- [Docs: LiteLLM Gateway](https://docs.litellm.ai/)
  A unified proxy/translator for routing requests between remote APIs (Anthropic, OpenAI) and local APIs (Ollama). Use for: uniform model-agnostic request calling.
- [Docs: Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
  An open standard for connecting LLMs to data and tools. Use for: building standardized local tool integrations.
- [Guide: Anthropic Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
  Detailed guide on configuring system prompts and user messages to leverage Anthropic's prompt caching to save up to 90% of token costs on long inputs.
- [Guide: OpenAI Prompt Caching](https://platform.openai.com/docs/guides/prompt-caching)
  Documentation on how OpenAI automatically caches inputs and how to align text patterns to hit the cache.
- [Library: Zod / Pydantic](https://github.com/colinhacks/zod)
  Schema definition and validation libraries. Use for: building deterministic structured output harnesses that validate model responses.

## Wisdom (Communities)

- [Reddit: r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/)
  The leading forum for local LLM optimization, hardware discussion, model quant recommendations, and API integration.
- [GitHub: Anthropic MCP Discord / Community](https://github.com/modelcontextprotocol)
  Community discussing tool integrations, custom MCP server ideas, and best practices for harness design.
