# Teaching Workspace Notes

## User Preferences & Environment
- **Platform**: Linux (Ubuntu) / ZSH.
- **Hardware Profile**:
  - GPU: RTX 4060 Ti 16GB VRAM.
  - CPU: Ryzen 7 5700X3D.
  - System RAM: 32GB.
- **Target Applications**: Mobile, Web, API.
- **Remote Agents/Cli Tools**: Claude Code, Antigravity CLI, Codex.
- **Local Models**: DeepSeek R1, Qwen3-Coder-Next (served via Ollama).
- **Core Methodology**: Spec-Driven Development (SDD) & Token Optimization.

## Lessons Queue
1. **Local Serving (DeepSeek R1 & Qwen-Coder)**: Serving models on the RTX 4060 Ti and querying them via REST.
2. **Understanding Spec-Driven Development (SDD)**: How agents parse and execute code from markdown specs.
3. **Hybrid Agent Architectures**: Building a CLI router that offloads planning to local DeepSeek R1 and delegates execution to remote agents.
4. **Token Cost Estimator and Optimizer**: Building a wrapper to estimate token usage before hitting remote APIs.
5. **Self-Correcting API Build**: Using local validation loops to auto-correct syntax before remote execution.
