# Xiao Liu

**Affiliation:** Tsinghua University, Knowledge Engineering Group (KEG)

**Research Focus:** LLM Agents, Agent Evaluation, Foundation Models

---

## Overview

Xiao Liu is a researcher at Tsinghua University's Knowledge Engineering Group (KEG) and the first author of AgentBench, the first comprehensive benchmark for evaluating LLMs as autonomous agents. His work established foundational methodology for agent evaluation that has been widely adopted by the research community.

---

## Key Contributions to Agentic AI

### Agent Evaluation

1. **AgentBench** (ICLR 2024)
   - First author
   - First comprehensive benchmark for LLM-as-Agent evaluation
   - 8 distinct environments: OS, Database, KG, Games, Web, etc.
   - Tested 29 LLMs (APIs and open-source)
   - Identified key failure modes: long-term reasoning, decision-making, instruction following
   - Link: https://arxiv.org/abs/2308.03688
   - Code: https://github.com/THUDM/AgentBench

### Key Findings from AgentBench

**Performance Gap:**
- Top commercial LLMs (GPT-4) significantly outperform open-source models
- Gap persists even with larger open-source models (70B parameters)
- No single model excels across all environments

**Failure Mode Analysis:**
- Poor long-term reasoning
- Weak decision-making capabilities
- Inadequate instruction-following

**Training Insights:**
- Code training has ambivalent effects on agent performance
- Multi-round alignment data improves agent capabilities

---

## AgentBench Architecture

The benchmark covers 8 diverse environments:

| Environment | Domain | Challenge |
|-------------|--------|-----------|
| Operating System | System admin | Shell commands, file management |
| Database | Data manipulation | SQL queries, schema understanding |
| Knowledge Graph | Information retrieval | Entity/relation navigation |
| Digital Card Game | Strategy | Multi-step planning |
| Lateral Thinking Puzzles | Reasoning | Creative problem solving |
| House-holding | Embodied | Physical world simulation |
| Web Shopping | E-commerce | Navigation, selection |
| Web Browsing | Information | Complex web tasks |

---

## Research Impact

AgentBench has influenced:
- How researchers evaluate agent capabilities
- Understanding of commercial vs. open-source gap
- Identification of key capability bottlenecks
- Development of targeted improvements

---

## Collaborators at KEG/Tsinghua

- **Jie Tang** (Senior author, KEG director)
- **Yuxiao Dong** (Graph learning)
- **Minlie Huang** (Dialogue systems)
- **Hao Yu** (Co-author)
- Large team of 20+ contributors

---

## Selected Publications

| Year | Paper | Venue | Role |
|------|-------|-------|------|
| 2023 | AgentBench | ICLR 2024 | First author |

---

## Relevance to This Research

Liu's work is essential for understanding:
- How to comprehensively evaluate agent capabilities across domains
- The gap between commercial and open-source agent performance
- Key bottlenecks preventing effective LLM agents
- The diversity of environments agents must handle
