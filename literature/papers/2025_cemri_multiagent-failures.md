# Why Do Multi-Agent LLM Systems Fail?

**Authors:** Mert Cemri, Melissa Z. Pan, Shuyi Yang, et al.

**Venue:** arXiv (March 2025)

**Link:** https://arxiv.org/abs/2503.13657

**Code:** https://github.com/multi-agent-systems-failure-taxonomy/MASFT

---

## Summary

This paper presents the first systematic investigation of failure modes in LLM-based Multi-Agent Systems (MAS). While multi-agent architectures have gained popularity for tackling complex tasks through agent collaboration, understanding why these systems fail has remained largely anecdotal. The authors analyzed 150+ execution traces across 7 different MAS frameworks and 200+ tasks, using Grounded Theory methodology with expert human annotators (achieving 0.88 Cohen's Kappa inter-annotator agreement) to develop a rigorous taxonomy of failure modes.

The research identified 14 fine-grained failure modes organized into three major categories: **FC1: System Design Issues** (failures stemming from architectural and design decisions), **FC2: Inter-Agent Misalignment** (failures from breakdowns in information flow and coordination during execution), and a third category related to individual agent limitations. A striking finding is that 41-86.7% of multi-agent systems fail in production settings, with nearly 79% of problems originating from specification and coordination issues rather than technical implementation bugs or individual LLM limitations.

The paper's most important insight is that many MAS failures mirror problems in human organizations—poor communication, unclear roles, coordination overhead, and misaligned incentives. This suggests that solutions may come from organizational theory and distributed systems design rather than solely from improving individual LLM capabilities. Intervention studies showed that applying MAS workflow and prompt changes could achieve improvements up to 15.6%, demonstrating that many failures are addressable through better system design.

---

## Key Findings

- **Failure Prevalence:** 41-86.7% of multi-agent systems fail in production environments
- **Root Cause Distribution:** ~79% of failures stem from specification and coordination issues, not individual LLM limitations
- **14 Failure Modes:** Taxonomy identifies specific, actionable failure categories across 3 major failure classes
- **Organizational Parallels:** Failures mirror human organizational dysfunction (communication breakdowns, role confusion, coordination overhead)
- **Addressable with Design:** Up to 15.6% improvement possible through workflow and prompt changes alone
- **Communication Ambiguity:** Unstructured text communication between agents leads to semantic ambiguities and misinterpretation
- **Asynchronicity Gap:** Only 22 works explicitly model asynchronous agent interactions, leaving a significant research gap

---

## Failure Taxonomy

### FC1: System Design Issues
- Poor agent role specification
- Inadequate task decomposition
- Missing verification mechanisms
- Unclear termination conditions

### FC2: Inter-Agent Misalignment
- Information loss during handoffs
- Contradictory outputs from different agents
- Coordination deadlocks
- Context drift across interactions

### FC3: Individual Agent Limitations
- Hallucination propagation
- Instruction following failures
- Long-horizon reasoning errors

---

## Relevance to Agentic Pipelines

This paper is essential for agentic pipeline design because:

1. **Empirical Foundation:** Provides data-driven taxonomy instead of anecdotal failure reports
2. **Actionable Insights:** The 14 failure modes give specific targets for system improvement
3. **Design Principles:** Shows that treating agents like distributed systems (contracts, monitoring, circuit breakers) is more effective than assuming emergent coordination
4. **Specification Importance:** Highlights that clear role and task specification prevents more failures than improving LLM capabilities
5. **Communication Design:** Emphasizes need for structured communication protocols between agents
6. **Verification Necessity:** Demonstrates that MAS require explicit verification mechanisms, not just agent chaining

---

## Recommended Mitigations

From the paper's intervention studies:
- Implement explicit contracts between agents
- Monitor information flow patterns
- Design for failure scenarios with circuit breakers
- Use structured (not unstructured) inter-agent communication
- Add verification steps at agent handoffs
- Clearly define termination conditions

---

## Citation

```bibtex
@article{cemri2025multiagent,
  title={Why Do Multi-Agent LLM Systems Fail?},
  author={Cemri, Mert and Pan, Melissa Z and Yang, Shuyi and others},
  journal={arXiv preprint arXiv:2503.13657},
  year={2025}
}
```
