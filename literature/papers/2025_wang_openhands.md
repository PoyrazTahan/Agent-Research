# OpenHands: An Open Platform for AI Software Developers as Generalist Agents

**Authors:** Xingyao Wang, Boxuan Li, Yufan Song, Frank F. Xu, et al.

**Venue:** ICLR 2025

**Link:** https://arxiv.org/abs/2407.16741

**Code:** https://github.com/All-Hands-AI/OpenHands

---

## Summary

OpenHands (formerly OpenDevin) is an open-source platform for developing AI agents that interact with the world like human developers: writing code, using command lines, and browsing the web. Released under the MIT license, it has become a major community project with 2.1K+ contributions from 188+ contributors across academia and industry.

The platform provides a foundation for building software engineering agents with a robust architecture: event-sourced state model with deterministic replay, immutable configuration, typed tool system with MCP integration, and workspace abstraction enabling local or remote containerized execution. The accompanying SDK (renamed Claude Agent SDK) achieves state-of-the-art performance: 72% on SWE-Bench Verified with Claude Sonnet 4.5 extended thinking, and 67.9% on GAIA benchmark.

---

## Key Findings

### Performance Metrics
- **SWE-Bench Verified:** 72% resolution rate (Claude Sonnet 4.5 with extended thinking)
- **GAIA Benchmark:** 67.9% accuracy (multi-step reasoning and tool use)
- **SWE-Bench Pro (Live-SWE-agent):** 45.8% state-of-the-art (Claude Sonnet 4.5)

### Architectural Components
- **Agent Hub:** 10+ implemented agents including CodeAct-based generalist
- **AgentSkills Library:** File editing (from SWE-Agent, Aider), scrolling, multi-modal document parsing
- **CodeAct Architecture:** Strong generalist agent with web browsing and code editing specialists
- **Event-Sourced State:** Deterministic replay for debugging and reproducibility
- **MCP Integration:** Model Context Protocol for tool system extensibility

---

## Platform Architecture

| Component | Description |
|-----------|-------------|
| Runtime | Sandboxed execution environment (local or containerized) |
| State Model | Event-sourced with deterministic replay |
| Tool System | Typed tools with MCP protocol support |
| Agent Hub | Multiple agent implementations (CodeAct primary) |
| Skills Library | File editing, parsing, browsing utilities |
| Configuration | Immutable agent configs for reproducibility |

---

## Evolution of AI Coding Agents

The paper traces the evolution from assistive tools (GitHub Copilot 2021, Cursor 2024) to autonomous systems capable of hours-long async execution (Devin, Claude Code, OpenHands). Key milestones:

- **2024:** Devin AI releases first "AI software engineer" (13.86% SWE-bench)
- **2024-2025:** Proliferation of agent scaffolds (SWE-agent, AutoCodeRover, Trae Agent)
- **2025:** Top agents reach 70%+ on SWE-bench Verified

---

## Relevance to Agentic Pipelines

1. **Open-Source Foundation:** Provides accessible platform for agent research and development
2. **Reproducibility:** Event-sourced architecture enables debugging and analysis of agent behavior
3. **Composability:** SDK enables building specialized agents on top of proven foundation
4. **Multi-Modal:** Supports code, terminal, and web browsing in unified framework
5. **Industry Standard:** Widely used scaffold for evaluating frontier models

---

## Key Design Principles

1. **Human-Like Interaction:** Agents use same tools as developers (terminal, files, browser)
2. **Sandboxed Execution:** Safe execution in containerized environments
3. **Deterministic Replay:** Full conversation replay for debugging
4. **Modular Architecture:** Separate agents for different capabilities (editing, browsing, etc.)
5. **Community-Driven:** Open development with broad contributor base

---

## Citation

```bibtex
@inproceedings{wang2025openhands,
  title={OpenHands: An Open Platform for AI Software Developers as Generalist Agents},
  author={Wang, Xingyao and Li, Boxuan and Song, Yufan and Xu, Frank F. and others},
  booktitle={ICLR},
  year={2025}
}
```
