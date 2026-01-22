# Beyond Accuracy: A Multi-Dimensional Framework for Evaluating Enterprise Agentic AI Systems

**Authors:** Sushant Mehta

**Venue:** arXiv preprint (November 2025)

**Link:** https://arxiv.org/abs/2511.14136

---

## Summary

This paper addresses a critical gap in agentic AI evaluation: current benchmarks predominantly measure task completion accuracy while overlooking enterprise requirements like cost-efficiency, reliability, and operational stability. Through analysis of 12 major benchmarks and testing of 6 leading agents across 300 enterprise tasks, the paper identifies three fundamental limitations: absence of cost-controlled evaluation (yielding 50x cost variations), inadequate reliability assessment, and missing multidimensional metrics.

The paper proposes CLEAR, a holistic evaluation framework with five dimensions: **C**ost (managing expense variations), **L**atency (response time performance), **E**fficacy (task completion success), **A**ssurance (security and policy compliance), and **R**eliability (consistency across multiple runs). Expert evaluation (N=15) demonstrated CLEAR's superior predictive power for production success (correlation ρ=0.83) compared to accuracy-only metrics (ρ=0.41).

A key finding is the dramatic reliability gap: agent performance drops from 60% single-run accuracy to just 25% when measured across 8 consecutive runs. This reveals that accuracy-focused benchmarks dramatically overestimate real-world agent reliability.

---

## Key Findings

- **Cost Inefficiency:** Optimizing for accuracy alone yields agents 4.4-10.8x more expensive than cost-aware alternatives with comparable performance
- **Reliability Gap:** 60% single-run accuracy collapses to 25% across 8 runs—a critical production readiness issue
- **Benchmark Limitations:** 12 major benchmarks lack cost-controlled evaluation, reliability metrics, and security/latency/compliance measurements
- **Prediction Gap:** Accuracy alone correlates poorly with production success (ρ=0.41) vs CLEAR's ρ=0.83
- **Enterprise Mismatch:** Academic benchmarks fail to capture real-world applicability; even top models struggle on simple workplace tasks
- **Degradation Pattern:** Performance typically worsens in multi-turn interactions

---

## Relevance to Agentic Pipelines

The CLEAR framework directly addresses evaluation challenges for production agentic systems:

1. **Holistic Evaluation:** Moves beyond accuracy to cost, latency, security, and reliability—all critical for enterprise deployment
2. **Reliability Measurement:** The 8-run consistency test exposes the gap between demo performance and production reliability
3. **Cost Awareness:** 4-10x cost variations between agents highlight the need for efficiency-aware evaluation
4. **Production Prediction:** High correlation with production success (ρ=0.83) makes CLEAR actionable for deployment decisions
5. **Multi-Turn Assessment:** Captures the degradation that occurs during extended agentic sessions
6. **Security & Compliance:** Includes assurance metrics critical for enterprise environments handling sensitive operations

The paper's core insight—that benchmark performance dramatically overstates real-world reliability—is essential for teams deploying agentic pipelines in production.

---

## Citation

```bibtex
@article{mehta2025beyond,
  title={Beyond Accuracy: A Multi-Dimensional Framework for Evaluating Enterprise Agentic AI Systems},
  author={Mehta, Sushant},
  journal={arXiv preprint arXiv:2511.14136},
  year={2025}
}
```
