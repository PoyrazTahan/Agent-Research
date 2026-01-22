# Xingyao Wang

**Affiliation:** University of Illinois Urbana-Champaign / All-Hands-AI

**Research Focus:** AI Software Developers, Agent Platforms, Code Generation

**GitHub:** All-Hands-AI

---

## Overview

Xingyao Wang is the lead author of OpenHands (formerly OpenDevin), one of the most widely-used open-source platforms for building AI software development agents. OpenHands has become a foundational piece of infrastructure for agent research, with state-of-the-art performance on major benchmarks and contributions from over 188 developers.

---

## Key Contributions to Agentic AI

### OpenHands Platform

1. **OpenHands** (ICLR 2025)
   - First author
   - Open platform for AI software developers as generalist agents
   - MIT-licensed with 2.1K+ contributions from 188+ contributors
   - State-of-the-art: 72% on SWE-bench Verified (Claude Sonnet 4.5)
   - State-of-the-art: 67.9% on GAIA benchmark
   - State-of-the-art: 45.8% on SWE-bench Pro
   - Link: https://arxiv.org/abs/2407.16741
   - Code: https://github.com/All-Hands-AI/OpenHands

### Platform Architecture

The OpenHands architecture includes several key innovations:

**Core Components:**
- **Event-Sourced State Model:** Deterministic replay for debugging
- **Immutable Configuration:** Reproducible agent behavior
- **Typed Tool System:** MCP protocol integration
- **Workspace Abstraction:** Local or containerized execution

**Agent Hub:**
- 10+ implemented agents including CodeAct-based generalist
- Web browsing and code editing specialists
- Modular architecture for extending capabilities

**Skills Library:**
- File editing (from SWE-Agent, Aider approaches)
- Document parsing
- Web interaction utilities

---

## Research Contributions

### Evolution Timeline Documented

The OpenHands paper traces the evolution of coding agents:
- 2021: GitHub Copilot (assistive)
- 2024: Devin AI (13.86% SWE-bench)
- 2024-2025: Agent proliferation (SWE-agent, AutoCodeRover)
- 2025: Top agents reach 70%+ on SWE-bench Verified

### Design Principles

1. **Human-Like Interaction:** Agents use same tools as developers
2. **Sandboxed Execution:** Safe containerized environments
3. **Deterministic Replay:** Full conversation replay for debugging
4. **Modular Architecture:** Separate agents for different capabilities
5. **Community-Driven:** Open development with broad contributor base

---

## Impact on the Field

1. **Open Infrastructure:** Provides accessible platform for agent research
2. **Benchmark Performance:** SOTA results demonstrate platform effectiveness
3. **Community Building:** Large contributor base across academia and industry
4. **Reproducibility:** Event-sourced architecture enables debugging and analysis

---

## Collaborators

- **Boxuan Li** (All-Hands-AI, TheAgentCompany)
- **Yufan Song** (TheAgentCompany)
- **Frank F. Xu** (CMU, OpenHands web agent lead)
- Large open-source contributor community

---

## Selected Publications

| Year | Paper | Venue | Role |
|------|-------|-------|------|
| 2024 | OpenHands | ICLR 2025 | First author |

---

## Relevance to This Research

Wang's work is essential for understanding:
- How to build practical agent development platforms
- Architecture patterns for reliable and reproducible agents
- The current state-of-the-art in coding agent capabilities
- Community-driven approaches to agent development
