# Mission: LLM Harness Engineering for Spec-Driven Development

## Why
Build mobile, web, and API applications using Spec-Driven Development (SDD) orchestrated across remote agentic CLI tools (Claude Code, Antigravity CLI, Codex) and local models (DeepSeek R1, Qwen-Coder), optimizing token usage and latency.

## Success looks like
- Orchestrate a Spec-Driven Development flow where a markdown specification is parsed, plan-drafted by local models (DeepSeek R1 / Qwen-Coder), and executed by remote agentic tools (Claude Code / Antigravity).
- Build a routing harness that delegates complex reasoning tasks (e.g. initial planning/logic checks) to local models to minimize remote token costs.
- Develop a structured validation loop that checks generated mobile/web/API outputs against the spec automatically.
- Construct a CLI wrapper that integrates local Ollama-served models with remote agent tools to run code-generation suites.

## Constraints
- **Hardware**: RTX 4060 Ti 16GB VRAM, Ryzen 7 5700X3D CPU, 32GB RAM.
- **Local Models**: DeepSeek R1, Qwen-Coder.
- **Remote Models/Agents**: Claude Code, Antigravity CLI, Codex.
- **Target App Types**: Mobile, Web, API.

## Out of scope
- Training new foundational models from scratch.
