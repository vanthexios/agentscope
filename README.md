> **Upstream Attribution:** Vanthex English Edition of [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope), originally developed by its upstream authors and distributed under the **Apache-2.0** license. All original `LICENSE`, `NOTICE`, and copyright notices are preserved intact.

<p align="center">
  <a href="https://vanthex.io">
    <img src="./assets/vanthex-logo.png" alt="Vanthex Logo" width="220" />
  </a>
</p>

<h1 align="center">AgentScope — Vanthex English Edition</h1>

<p align="center">
  Multi-agent Python framework with ReAct reasoning, built-in toolkits, MCP integration, and an agent service runtime.<br />
  <strong>Maintained English Distribution by <a href="https://vanthex.io">Vanthex Labs, Inc.</a></strong>
</p>

<p align="center">
  <a href="https://vanthex.io"><img src="https://img.shields.io/badge/Website-vanthex.io-111111?style=flat-square" alt="Website" /></a>
  <a href="https://vanthex.io/docs/"><img src="https://img.shields.io/badge/Docs-vanthex.io%2Fdocs-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/vanthexios"><img src="https://img.shields.io/badge/GitHub-vanthexios-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://x.com/vanthex"><img src="https://img.shields.io/badge/X-@vanthex-000000?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://www.linkedin.com/company/vanthex/"><img src="https://img.shields.io/badge/LinkedIn-Vanthex-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2563EB?style=flat-square" alt="License" /></a>
</p>

---

## Overview

This repository provides a multi-agent runtime for building tool-calling and ReAct agents in Python. It ships with modular agent abstractions, local/remote tool execution, Model Context Protocol (MCP) support, console diagnostics, and an optional web service layer.

## Key Capabilities

- **ReAct & Tool Execution**: Built-in toolkits for shell, file search, code editing, and custom Python tools.
- **Multi-Agent Orchestration**: Coordinate specialized agents with message routing, shared state, and structured memory.
- **MCP Support**: Connect external Model Context Protocol servers directly into agent tool registries.
- **Agent Service & Console**: Launch interactive terminal sessions or deploy agents behind a backend API and web UI.

## Quick Start

### Clone Repository

```bash
git clone https://github.com/vanthexios/agentscope.git
cd agentscope
```

### Installation & Setup

```bash
# Install in editable mode from this repository
uv pip install -e .

# Or install the packaged distribution
uv pip install agentscope
```

### Basic Usage

```python
from agentscope.agent import Agent
from agentscope.tool import Toolkit, Bash, Grep, Glob, Read, Write, Edit
```

To run the bundled agent service example:

```bash
cd examples/agent_service
```

## License

Distributed under the **Apache-2.0** license. See [`LICENSE`](./LICENSE) for full legal terms and preserved original copyright notices.

---

## Vanthex Official Links & Support

| Channel | Link |
| --- | --- |
| Website | [https://vanthex.io](https://vanthex.io) |
| Documentation | [https://vanthex.io/docs/](https://vanthex.io/docs/) |
| GitHub | [https://github.com/vanthexios](https://github.com/vanthexios) |
| X (Twitter) | [https://x.com/vanthex](https://x.com/vanthex) |
| LinkedIn | [https://www.linkedin.com/company/vanthex/](https://www.linkedin.com/company/vanthex/) |
| Community | [https://vanthex.io/community/](https://vanthex.io/community/) |
| System Status | [https://status.vanthex.io/](https://status.vanthex.io/) |
| Contact | [founder@vanthex.io](mailto:founder@vanthex.io) · [support@vanthex.io](mailto:support@vanthex.io) |
