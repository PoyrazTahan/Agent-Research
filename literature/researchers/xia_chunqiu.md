# Chunqiu Steven Xia

**Affiliation:** University of Illinois Urbana-Champaign (PhD Student)

**Research Focus:** Software Engineering, LLMs for Code, Program Repair

**Website:** https://steven.cs.illinois.edu/

---

## Overview

Chunqiu Steven Xia is a PhD student at UIUC working with Lingming Zhang on LLM-based software engineering. He is the first author of Agentless, which won the ACM SIGSOFT Distinguished Paper Award at FSE 2025 and challenged the prevailing assumption that complex autonomous agents are necessary for automated programming.

---

## Key Contributions to Agentic AI

### Agentless Approach

1. **Agentless** (FSE 2025 Distinguished Paper)
   - First author
   - "Demystifying LLM-based Software Engineering Agents"
   - Simple three-phase approach: localization → repair → validation
   - Achieved highest performance at lowest cost ($0.70)
   - Adopted by OpenAI, Meta, DeepSeek for model evaluation
   - Link: https://arxiv.org/abs/2407.01489
   - Code: https://github.com/OpenAutoCoder/Agentless

### Key Findings from Agentless

**Performance:**
- 32.00% accuracy (96 correct fixes) on SWE-bench Lite at submission
- Lowest cost among compared approaches (~$0.70 per run)
- Competitive or superior to complex agent systems

**Design Philosophy:**
- Fixed pipeline vs. dynamic agent decisions
- Minimal tool use (file read, diff generation)
- Single-pass with multiple candidate patches
- Hierarchical localization: file → class/function → edit location

**Industry Impact:**
- Used by OpenAI to showcase GPT-4o, o1 coding performance
- Adopted by DeepSeek for DeepSeek-V3, DeepSeek-R1 evaluation
- Became baseline for coding agent comparison

---

## Research Philosophy

Xia's work emphasizes:

1. **Simplicity Over Complexity:** Questioning whether agent autonomy always helps
2. **Cost-Effectiveness:** Evaluating efficiency alongside accuracy
3. **Reproducibility:** Fixed pipelines are easier to debug than dynamic agents
4. **Empirical Rigor:** Large-scale evaluation on real-world benchmarks

---

## Implications for Agent Design

From the Agentless paper:

| When to Use Agents | When Simpler Approaches Suffice |
|-------------------|--------------------------------|
| Iterative refinement genuinely improves outcomes | Single-pass localization is sufficient |
| Complex multi-step reasoning needed | Task can be decomposed hierarchically |
| Dynamic exploration required | Problem structure is well-understood |

---

## Collaborators

- **Lingming Zhang** (PhD advisor, UIUC)
- **Yinlin Deng** (UIUC)
- **Soren Dunn** (UIUC)

---

## Selected Publications

| Year | Paper | Venue | Role |
|------|-------|-------|------|
| 2024 | Agentless | FSE 2025 | First author, Distinguished Paper |

---

## Relevance to This Research

Xia's work is critical for understanding:
- When agent complexity is justified vs. counterproductive
- The importance of cost-performance tradeoffs
- How to design effective baselines for agent comparison
- The localization problem as a key bottleneck
