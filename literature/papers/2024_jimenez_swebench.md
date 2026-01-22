# SWE-bench: Can Language Models Resolve Real-world GitHub Issues?

**Authors:** Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press, Karthik Narasimhan

**Venue:** ICLR 2024 (Oral Presentation)

**Link:** https://arxiv.org/abs/2310.06770

**Code:** https://github.com/SWE-bench/SWE-bench

**Leaderboard:** https://www.swebench.com/

---

## Summary

SWE-bench evaluates language models on their ability to resolve real-world GitHub issues—a task that goes far beyond simple code generation to require understanding codebases, localizing bugs, reasoning about software architecture, and producing patches that pass existing test suites. The benchmark collects issues from popular open-source Python repositories, providing models with the repository state at the time of the issue and evaluating whether generated patches resolve the problem as verified by unit tests.

The benchmark design addresses a critical gap in LLM evaluation: most code benchmarks test isolated function generation (like HumanEval), but real software engineering involves understanding large codebases, navigating complex dependencies, and making changes that integrate properly with existing code. SWE-bench tasks require models to: (1) understand the issue description, (2) explore the codebase to localize relevant code, (3) reason about the bug or feature request, (4) generate a correct patch, and (5) ensure the patch doesn't break existing functionality. This end-to-end evaluation mirrors actual software engineering work.

The benchmark has become the de facto standard for evaluating coding agents, with multiple variants addressing different concerns: SWE-bench Verified (500 human-validated solvable problems), SWE-bench Multilingual (extending beyond Python), and SWE-bench Pro (addressing benchmark limitations). Current top agents achieve around 60%+ on SWE-bench Verified, though there are ongoing debates about data contamination and whether models are genuinely reasoning or pattern-matching from training data.

---

## Key Findings

- **Realistic Complexity:** Real GitHub issues require multi-file understanding, not just single-function generation
- **End-to-End Evaluation:** Patches must pass test suites, ensuring functional correctness not just syntactic plausibility
- **Scale Challenge:** Models must reason about large codebases, not just local context
- **Localization is Hard:** Finding where to make changes is often harder than making the change itself
- **Test Suite Validation:** Using existing repository tests provides ground truth without manual annotation
- **Performance Trajectory:** Top agents have improved from ~5% (early 2024) to ~60% (late 2024) on Verified subset

---

## Relevance to Agentic Pipelines

SWE-bench is essential for agentic pipeline research because:

1. **Real-World Grounding:** Unlike synthetic tasks, these are actual problems developers face, ensuring relevance
2. **Agentic Workflow Required:** Solving issues requires exploration, planning, and iterative refinement—not single-shot generation
3. **Multi-Step Reasoning:** Agents must navigate codebases, understand context, and reason about changes
4. **Tool Use:** Successful agents use file search, code navigation, and test execution tools
5. **Error Feedback:** Test suite failures provide learning signals for iterative improvement
6. **Industry Standard:** Most commercial coding agents (Cursor, Devin, etc.) are evaluated against SWE-bench

---

## Variants

| Variant | Description | Size |
|---------|-------------|------|
| SWE-bench (Full) | Original benchmark | 2,294 issues |
| SWE-bench Lite | Filtered subset | 300 issues |
| SWE-bench Verified | Human-validated solvable | 500 issues |
| SWE-bench Multilingual | Multiple languages | Varies |
| SWE-bench Pro | Addressing limitations | Varies |

---

## Known Issues

- **Data Contamination Concerns:** Training data may include benchmark repositories, leading to memorization
- **Static Benchmark Problem:** As models are trained on more data, benchmark validity decreases over time
- **Python-Centric:** Original benchmark only covers Python (addressed by Multilingual variant)

---

## Citation

```bibtex
@inproceedings{jimenez2024swebench,
  title={SWE-bench: Can Language Models Resolve Real-World GitHub Issues?},
  author={Jimenez, Carlos E and Yang, John and Wettig, Alexander and Yao, Shunyu and Pei, Kexin and Press, Ofir and Narasimhan, Karthik},
  booktitle={ICLR},
  year={2024}
}
```
