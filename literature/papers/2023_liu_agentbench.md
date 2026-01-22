# AgentBench: Evaluating LLMs as Agents

**Authors:** Xiao Liu, Hao Yu, Hanchen Zhang, Yifan Xu, Xuanyu Lei, Hanyu Lai, Yu Gu, Hangliang Ding, Kaiwen Men, Kejuan Yang, Shudan Zhang, Xiang Deng, Aohan Zeng, Zhengxiao Du, Chenhui Zhang, Sheng Shen, Tianjun Zhang, Yu Su, Huan Sun, Minlie Huang, Yuxiao Dong, Jie Tang

**Venue:** ICLR 2024 (arXiv: August 2023)

**Link:** https://arxiv.org/abs/2308.03688

**Code:** https://github.com/THUDM/AgentBench

---

## Summary

AgentBench is the first comprehensive benchmark designed to evaluate Large Language Models as autonomous agents across diverse, real-world scenarios. Unlike traditional NLP benchmarks that focus on single-turn question answering or text generation, AgentBench assesses LLMs' abilities to reason, plan, and execute multi-step actions in interactive environments. This represents a paradigm shift in LLM evaluation, recognizing that modern AI applications increasingly require agents that can operate autonomously over extended interactions.

The benchmark consists of eight distinct environments spanning different domains: Operating System (OS), Database (DB), Knowledge Graph (KG), Digital Card Game (DCG), Lateral Thinking Puzzles (LTP), House-holding (HH), Web Shopping (WS), and Web Browsing (WB). Each environment presents unique challenges requiring different combinations of reasoning, planning, and execution capabilities. The authors tested 29 LLMs (both API-based commercial models and open-source alternatives) and found significant performance gaps between top commercial LLMs and open-source models.

A key contribution of this work is the systematic identification of failure modes. The authors discovered that poor long-term reasoning, weak decision-making capabilities, and inadequate instruction-following abilities are the primary obstacles preventing LLMs from becoming effective agents. They also found that training on code data has ambivalent effects on agent performance (contrary to common assumptions), and that improving instruction-following and multi-round alignment data quality could enhance agent capabilities.

---

## Key Findings

- **Performance Gap:** Top commercial LLMs (GPT-4) significantly outperform open-source models (even those up to 70B parameters) across all environments
- **Primary Failure Modes:** Long-term reasoning deficits, poor decision-making, and weak instruction-following are main obstacles
- **Code Training Ambivalence:** Training on code does not uniformly improve agent performance across all tasks
- **Multi-round Alignment:** High-quality multi-round alignment data improves agent capabilities
- **Environment Diversity:** Different environments expose different weaknesses; no single model excels at all tasks
- **Open-source Gap:** Open-weight models show a "significant disparity" compared to commercial APIs

---

## Relevance to Agentic Pipelines

AgentBench is foundational for understanding agentic pipeline limitations because it:

1. **Establishes Baseline Metrics:** Provides standardized evaluation across 8 real-world domains, enabling systematic comparison of agent architectures
2. **Identifies Core Bottlenecks:** The failure mode analysis (long-term reasoning, decision-making, instruction-following) directly informs where agentic pipeline improvements should focus
3. **Multi-Step Focus:** Unlike single-turn benchmarks, AgentBench tests the kind of extended reasoning chains that production agent systems require
4. **Diverse Domain Coverage:** Tests generalization across web, database, OS, and reasoning domains that mirror real deployment scenarios
5. **Open Infrastructure:** Provides reproducible evaluation infrastructure that other researchers can use to test new agent architectures

---

## Citation

```bibtex
@inproceedings{liu2024agentbench,
  title={AgentBench: Evaluating LLMs as Agents},
  author={Liu, Xiao and Yu, Hao and Zhang, Hanchen and Xu, Yifan and Lei, Xuanyu and Lai, Hanyu and Gu, Yu and Ding, Hangliang and Men, Kaiwen and Yang, Kejuan and others},
  booktitle={ICLR},
  year={2024}
}
```
