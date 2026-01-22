# Lingming Zhang

**Affiliation:** University of Illinois Urbana-Champaign (Associate Professor)

**Research Focus:** Software Engineering, Program Analysis, LLMs for Code

**Website:** https://lingming.cs.illinois.edu/

**Google Scholar:** https://scholar.google.com/citations?user=...

---

## Overview

Lingming Zhang is an Associate Professor in the Department of Computer Science at UIUC. His research lies at the intersection of software engineering, programming languages, and machine learning, with particular focus on LLMs for code and ML system reliability. His work has found 1000+ new bugs/vulnerabilities in real-world systems including deep learning compilers, C/C++ compilers, Java VMs, operating systems, and quantum computing systems.

Zhang's lab has become one of the most influential groups in LLM-based software engineering, particularly through their Agentless approach which challenged the assumption that complex agents are necessary for automated programming tasks.

---

## Key Contributions to Agentic AI

### Agentless Approach

1. **Agentless** (FSE 2025 Distinguished Paper)
   - Demystifying LLM-based Software Engineering Agents
   - Three-phase approach: localization → repair → validation
   - Achieved SOTA at lowest cost ($0.70 per run)
   - Adopted by OpenAI, Meta, DeepSeek for model evaluation
   - Link: https://arxiv.org/abs/2407.01489

### Reinforcement Learning for Code

2. **SWE-RL** (February 2025)
   - First RL approach for improving LLM reasoning on software engineering
   - Enables Llama-3.3-70B to solve 40%+ of real GitHub issues
   - Shows generalized reasoning improvements on out-of-domain tasks
   - Opens new direction: RL on SE data improves general reasoning

### Security and Bug Finding

3. **KNighter** (2025)
   - Multi-stage synthesis pipeline for Linux kernel bug detection
   - Found 70 new bugs/vulnerabilities in Linux kernel
   - 56 confirmed, 41 fixed, 11 assigned CVEs

### Code LLM Evaluation

4. **EvalPlus** - Enhanced code generation benchmarks
5. **RepoMaster** - Repository-level code understanding

---

## Lab Members

Key collaborators at UIUC:
- **Chunqiu Steven Xia** (PhD student, Agentless first author)
- **Yinlin Deng** (Agentless co-author)
- **Soren Dunn** (Agentless co-author)

---

## Awards and Recognition

- **ACM SIGSOFT Early Career Researcher Award**
- **NSF CAREER Award**
- **UIUC Dean's Award for Excellence in Research**
- **Multiple ACM SIGSOFT Distinguished Paper Awards**
- **Google Academic Research Award (2025)**
- Industry awards from: Alibaba, Amazon, Google, Kwai Inc., Meta, NVIDIA, Samsung

---

## Impact on the Field

1. **Simplicity vs. Complexity:** Agentless challenged the assumption that more autonomous agents are always better
2. **Cost-Effectiveness:** Demonstrated importance of evaluating cost alongside accuracy
3. **Industry Adoption:** Agentless methodology used by major AI labs for model evaluation
4. **Security Impact:** 1000+ real-world bugs found through research tools

---

## Research Philosophy

Zhang's work emphasizes:
- **Empirical Rigor:** Large-scale evaluation on real-world systems
- **Practical Impact:** Tools that find real bugs in production software
- **Simplicity:** Questioning whether complex architectures are necessary
- **Cost-Awareness:** Considering computational efficiency alongside accuracy

---

## Service

- **Program Co-Chair:** ASE 2025, LLM4Code 2024
- **Associate Chair:** OOPSLA 2024
- Active reviewer for major SE and AI venues

---

## Selected Publications

| Year | Paper | Venue | Impact |
|------|-------|-------|--------|
| 2024 | Agentless | FSE 2025 | Distinguished Paper, widely adopted |
| 2025 | SWE-RL | arXiv | First RL for SE reasoning |
| 2025 | KNighter | - | 70 Linux kernel bugs |

---

## Relevance to This Research

Zhang's work is critical for understanding:
- When agent complexity is justified vs. when simpler approaches suffice
- The importance of cost-performance tradeoffs in agent evaluation
- How to design effective non-agentic baselines for comparison
- The localization problem as key bottleneck in coding agents
