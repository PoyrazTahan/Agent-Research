# LLM-based Agents for Automated Bug Fixing: How Far Are We?

**Authors:** Xiangxin Meng, Zexiong Ma, Pengfei Gao, Chao Peng (ByteDance)

**Venue:** arXiv 2024

**Link:** https://arxiv.org/abs/2411.10213

---

## Summary

This paper provides the first systematic empirical study of LLM-based agent capabilities for automated bug fixing on the SWE-bench Verified benchmark. By analyzing six top-performing repair systems (W&B Programmer, RepoFixer, Learn-by-interact, and others), the authors dissect agent capabilities across fault localization, bug reproduction, and patch generation—revealing critical gaps between current performance and robust automated repair.

The study examines 500 issues from SWE-bench Verified and finds that while top agents resolve 57-65% of cases, 96 cases (19.2%) remain unsolved by any agent, suggesting fundamental capability limitations. The analysis reveals that fault localization at the file level is strong (89.6% for top agent), but code symbol-level localization remains underdeveloped across all systems.

---

## Key Findings

### Performance Statistics
- **Top Performance:** W&B Programmer resolves 323 cases (64.6%)
- **Common Ground:** 181 cases solvable by all six systems
- **Unsolvable Cases:** 96 cases (19.2%) unsolved by any agent
- **Collective Coverage:** 404 cases (80.8%) solvable by at least one system

### Fault Localization Results
- **File-Level Accuracy:** W&B Programmer achieves 89.6% (448/500)
- **Correlation:** File-level localization strongly correlates with bug-fixing success
- **Symbol-Level Gap:** Code symbol-level localization (function/class) remains weak across all systems
- **Paradox Finding:** Learn-by-interact has weakest localization (82.2% repair success when files identified) but achieves fourth-best overall results

### Bug Reproduction Analysis
- **Reproduction Success:** RepoFixer framework achieves 51% success rate (255 issues)
- **Script Quality:** 76.8% of reproduction scripts showed relevant behavior changes
- **Issue Quality Impact:** Script effectiveness ranges 64-80.4% depending on issue description quality

---

## Primary Agent Failure Modes

1. **Insufficient Root Cause Reasoning:** Agents locate symptoms but fail to understand underlying causes
2. **Multi-Location Confusion:** Difficulty understanding relationships between multiple suspicious code locations
3. **Patch Completeness:** Limited ability to verify patches work globally, not just locally
4. **Symbol-Level Weakness:** File-level localization is strong, but pinpointing exact code symbols is hard

---

## Relevance to Agentic Pipelines

1. **Benchmark for Agent Evaluation:** Provides methodology for systematic agent capability analysis
2. **Localization vs. Repair:** Suggests localization may be the harder problem to solve
3. **Issue Quality Dependency:** Agent success heavily depends on input quality (issue descriptions)
4. **Ensemble Potential:** Different agents solve different cases, suggesting ensemble approaches may help
5. **Capability Gap Identification:** Clearly identifies symbol-level localization as an under-developed area

---

## Critical Insight

The most impactful finding involves issue quality: "Quality of Resolve Solutions" scores in successfully-fixed cases were **1.95x higher** than unsolved cases. This suggests that clear problem descriptions with proposed solutions substantially improve agent performance across all systems—implying that human-agent collaboration (providing better context) may be more effective than purely autonomous operation.

---

## Citation

```bibtex
@article{meng2024bugfixing,
  title={LLM-based Agents for Automated Bug Fixing: How Far Are We?},
  author={Meng, Xiangxin and Ma, Zexiong and Gao, Pengfei and Peng, Chao},
  journal={arXiv preprint arXiv:2411.10213},
  year={2024}
}
```
