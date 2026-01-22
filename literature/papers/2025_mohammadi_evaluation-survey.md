# Evaluation and Benchmarking of LLM Agents: A Survey

**Authors:** Mahmoud Mohammadi, et al.

**Venue:** ACM SIGKDD 2025, arXiv (July 2025)

**Link:** https://arxiv.org/abs/2507.21504

**ACM:** https://dl.acm.org/doi/10.1145/3711896.3736570

---

## Summary

This comprehensive survey provides an in-depth overview of the emerging field of LLM agent evaluation, introducing a two-dimensional taxonomy that organizes existing work along evaluation objectives (what to evaluate) and evaluation process (how to evaluate). As LLM-based agents proliferate across domains from coding assistants to autonomous web agents, the lack of standardized evaluation methodology has become a critical bottleneck for research progress and deployment decisions.

The survey identifies four primary evaluation objectives: **Agent Behavior** (what actions the agent takes), **Capabilities** (what the agent can accomplish), **Reliability** (consistency and robustness), and **Safety** (avoiding harmful outcomes). For evaluation process, the taxonomy covers interaction modes (single-turn vs. multi-turn), datasets and benchmarks, metric computation methods, and tooling infrastructure. This framework provides researchers with a structured way to think about what they're measuring and how.

A key contribution is the documentation of enterprise-specific evaluation challenges often overlooked in academic research: role-based access control, reliability guarantees for production systems, dynamic long-horizon interactions, and compliance requirements. The survey also catalogs the explosion of benchmarks in this space—from general agent evaluation (AgentBench, AgentBoard) to domain-specific benchmarks (SWE-bench for coding, WebArena for web tasks, GAIA for general assistance). This proliferation creates its own challenges around benchmark selection and cross-benchmark comparison.

---

## Key Findings

- **Evaluation Dimensions:** Two-axis taxonomy: objectives (what) × process (how)
- **Four Evaluation Objectives:** Behavior, Capabilities, Reliability, Safety
- **Enterprise Gaps:** Academic benchmarks miss enterprise concerns (access control, compliance, reliability SLAs)
- **Benchmark Proliferation:** Many benchmarks exist but lack standardization and comparability
- **Multi-Turn Importance:** Single-turn evaluation misses critical aspects of agent behavior
- **Open-Weight Gap:** Open-weight models notably lack multi-turn interaction capability compared to commercial APIs
- **Tooling Fragmentation:** Evaluation infrastructure varies widely across benchmarks

---

## Evaluation Taxonomy

### What to Evaluate (Objectives)
| Objective | Description | Example Metrics |
|-----------|-------------|-----------------|
| Behavior | Actions taken by the agent | Action accuracy, trajectory quality |
| Capabilities | What tasks can be completed | Task success rate, partial completion |
| Reliability | Consistency across runs | Variance, failure rate |
| Safety | Avoiding harmful outcomes | Harm rate, refusal appropriateness |

### How to Evaluate (Process)
- **Interaction Modes:** Single-turn, multi-turn, human-in-the-loop
- **Datasets/Benchmarks:** Synthetic vs. real-world, static vs. dynamic
- **Metrics:** Task completion, partial credit, behavioral alignment
- **Tooling:** Sandboxed environments, execution frameworks

---

## Notable Benchmarks Cataloged

### General Agent Evaluation
- AgentBench (8 environments)
- AgentBoard (multi-turn analytical evaluation)
- GAIA (general AI assistants)
- HAL (holistic agent leaderboard)

### Domain-Specific
- SWE-bench (software engineering)
- WebArena (web navigation)
- OSWorld (OS interaction)
- SPA-bench (smartphone agents)

### Safety-Focused
- AgentHarm (harmfulness measurement)
- ST-WebAgentBench (safety/trustworthiness)

---

## Relevance to Agentic Pipelines

This survey is essential for practitioners because:

1. **Evaluation Framework:** Provides structured approach to thinking about what and how to evaluate agents
2. **Benchmark Selection:** Catalogs available benchmarks with their strengths and limitations
3. **Enterprise Considerations:** Highlights evaluation aspects important for production deployment
4. **Reliability Focus:** Emphasizes reliability and safety, not just capability
5. **Methodology Guidance:** Documents best practices for multi-turn and long-horizon evaluation
6. **Gap Identification:** Reveals under-evaluated aspects (enterprise scenarios, reliability guarantees)

---

## Enterprise-Specific Challenges

Often overlooked in academic evaluation:
- Role-based access to data and tools
- Reliability guarantees and SLAs
- Dynamic, long-horizon interactions
- Compliance and audit requirements
- Integration with existing systems
- Cost and latency constraints

---

## Citation

```bibtex
@inproceedings{mohammadi2025evaluation,
  title={Evaluation and Benchmarking of LLM Agents: A Survey},
  author={Mohammadi, Mahmoud and others},
  booktitle={Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining},
  year={2025}
}
```
