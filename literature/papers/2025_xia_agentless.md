# Agentless: Demystifying LLM-based Software Engineering Agents

**Authors:** Chunqiu Steven Xia, Yinlin Deng, Soren Dunn, Lingming Zhang

**Venue:** FSE 2025 (ACM SIGSOFT Distinguished Paper)

**Link:** https://arxiv.org/abs/2407.01489

**Code:** https://github.com/OpenAutoCoder/Agentless

---

## Summary

Agentless challenges the prevailing assumption that complex autonomous agents are necessary for automated software engineering. The paper demonstrates that a simple, non-agentic three-phase approach—localization, repair, and patch validation—can achieve competitive or superior results compared to sophisticated agent-based systems, without allowing the LLM to dynamically decide actions or use complex tool chains.

The approach works hierarchically: first localizing faults to specific files, then to relevant classes/functions, and finally to fine-grained edit locations. Repair is performed by generating multiple candidate patches in a simple diff format. This simplicity is intentional—the authors argue that the "verbose and complex setup of agent-based approaches" may introduce unnecessary overhead and failure modes.

Critically, Agentless achieved the highest performance (32.00%, 96 correct fixes) at the lowest cost ($0.70) compared with all open-source software agents at the time of submission. This result has had significant industry impact: OpenAI adopted Agentless as their go-to approach for showcasing real-world coding performance of GPT-4o and o1 models, and the methodology has been adopted by Meta, DeepSeek, and others.

---

## Key Findings

- **Simplicity Wins:** Three-phase localization→repair→validation outperformed complex agent loops
- **Cost Efficiency:** $0.70 per run vs. significantly higher costs for agent-based systems
- **Industry Adoption:** Used by OpenAI, Meta, DeepSeek to evaluate and build custom agent scaffolds
- **Hierarchical Localization:** File → class/function → edit location narrowing is effective
- **Diff-Based Repair:** Simple diff format patches are sufficient for most repairs
- **Validation Matters:** Patch validation phase filters out incorrect candidates

---

## Relevance to Agentic Pipelines

Agentless is highly relevant to agentic pipeline research for several reasons:

1. **Baseline for Complexity:** Establishes what can be achieved without full agentic capabilities, serving as a lower-bound comparison for agent systems
2. **Failure Mode Reduction:** Simpler architectures have fewer points of failure (no action loops, no tool misuse)
3. **Cost-Performance Tradeoff:** Demonstrates that compute efficiency should be considered alongside raw performance
4. **Industry Standard:** Widely adopted methodology makes it essential for comparative evaluation
5. **Design Philosophy Challenge:** Questions whether agent autonomy is always beneficial or sometimes counterproductive

---

## Architectural Comparison

| Aspect | Agentless | Agent-Based Systems |
|--------|-----------|---------------------|
| Action Selection | Fixed pipeline | Dynamic LLM decisions |
| Tool Use | Minimal (file read, diff) | Complex tool chains |
| Feedback Loops | Single-pass | Iterative refinement |
| Cost | Low (~$0.70) | Higher (varies widely) |
| Complexity | Simple | Complex |
| Failure Modes | Fewer | More potential points |

---

## Implications for Coding Agent Design

1. **When to use agents:** Only when iterative refinement genuinely improves outcomes beyond single-pass approaches
2. **Localization is key:** Effective fault localization may matter more than sophisticated repair mechanisms
3. **Patch diversity:** Generating multiple candidate patches and selecting the best is effective
4. **Transparency:** Fixed pipelines are easier to debug and understand than dynamic agent decisions

---

## Citation

```bibtex
@inproceedings{xia2025agentless,
  title={Demystifying LLM-based Software Engineering Agents},
  author={Xia, Chunqiu Steven and Deng, Yinlin and Dunn, Soren and Zhang, Lingming},
  booktitle={Proceedings of the 33rd ACM SIGSOFT International Symposium on the Foundations of Software Engineering (FSE)},
  year={2025}
}
```
