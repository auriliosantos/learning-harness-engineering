# Established initial workspace and hardware constraints

We initialized the teaching workspace for LLM Harness Engineering, capturing the user's hardware constraints (RTX 4060 Ti 16GB, R7 5700X3D CPU, 32GB RAM) and core goals (CLI apps, local/remote routing, token optimization). This baseline tells us we have substantial local VRAM to run local models up to ~14B parameters efficiently, directing our initial tasks toward local setup.

## Implications
- Focus initial lessons on getting local inference serving running (via Ollama or similar).
- Design CLI architectures that assume the ability to offload routine reasoning/classification to a fast local model, reserving expensive remote models for complex tasks.
