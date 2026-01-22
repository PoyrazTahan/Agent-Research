# Shuyan Zhou

**Affiliation:** Carnegie Mellon University

**Research Focus:** Web Agents, Language Grounding, Human-AI Interaction

**ResearchGate:** https://www.researchgate.net/scientific-contributions/Shuyan-Zhou-...

---

## Overview

Shuyan Zhou is a researcher at Carnegie Mellon University who led the creation of WebArena, one of the most influential benchmarks for evaluating web agents. Her work focuses on building realistic evaluation environments that test agents on tasks humans actually perform on the web.

---

## Key Contributions to Agentic AI

### Web Agent Evaluation

1. **WebArena** (ICLR 2024)
   - First author
   - Realistic, self-hostable web environment for agent evaluation
   - 812 human-curated tasks across 4 website types
   - Revealed massive gap: GPT-4 agents ~14% vs. humans ~78%
   - Became standard benchmark for web agents
   - Link: https://arxiv.org/abs/2307.13854
   - Website: https://webarena.dev/
   - Code: https://github.com/web-arena-x/webarena

2. **VisualWebArena**
   - Extension to multimodal web tasks
   - Tests agents requiring visual understanding of web pages

3. **Beyond Browsing: API-Based Web Agents** (ACL 2025)
   - Co-author with Yueqi Song, Frank Xu, Graham Neubig
   - Explores hybrid agents using APIs and browsing

### Key Design Principles from WebArena

- **Functional Evaluation:** Success measured by task completion, not action similarity
- **Realistic Complexity:** Real websites with dynamic content and state
- **Self-Contained:** Fully reproducible environment for fair comparison
- **Long-Horizon Tasks:** Multi-step tasks requiring planning and state tracking

---

## Research Impact

WebArena has had significant influence on web agent development:

**Adoption:**
- ~20 different agent architectures evaluated in first year
- Used by academic and industry research teams
- Standard comparison point for web agent papers

**Key Finding:**
- The 5x gap between agents and humans highlighted fundamental limitations in LLM agents
- Showed that single-turn benchmarks dramatically overestimate agent capabilities

---

## Collaborators

- **Frank F. Xu** (CMU, WebArena co-author)
- **Hao Zhu** (CMU)
- **Graham Neubig** (CMU)
- **Yonatan Bisk** (CMU)
- **Daniel Fried** (CMU)
- **Uri Alon** (CMU)

---

## Research Themes

1. **Realistic Evaluation:** Building benchmarks that reflect real-world task complexity
2. **Web Automation:** Enabling agents to complete practical web tasks
3. **Long-Horizon Planning:** Testing agents on multi-step task sequences
4. **State Management:** Understanding how agents track state across interactions

---

## Selected Publications

| Year | Paper | Venue | Role |
|------|-------|-------|------|
| 2023 | WebArena | ICLR 2024 | First author |
| 2024 | VisualWebArena | - | Contributor |
| 2025 | Beyond Browsing | ACL 2025 | Co-author |

---

## Relevance to This Research

Zhou's work is essential for understanding:
- The gap between current agent capabilities and human performance
- How realistic evaluation differs from synthetic benchmarks
- Long-horizon planning challenges in web environments
- The importance of functional (outcome-based) evaluation
