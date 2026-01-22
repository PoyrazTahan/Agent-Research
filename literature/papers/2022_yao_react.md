# ReAct: Synergizing Reasoning and Acting in Language Models

**Authors:** Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao

**Venue:** ICLR 2023 (arXiv: October 2022)

**Link:** https://arxiv.org/abs/2210.03629

**Project Page:** https://react-lm.github.io/

**Code:** https://github.com/ysymyth/ReAct

---

## Summary

ReAct introduces a paradigm for combining reasoning and acting in language models that has become foundational to modern agentic AI systems. Prior to this work, reasoning capabilities (e.g., chain-of-thought prompting) and action generation (e.g., tool use, environment interaction) were studied as separate problems. ReAct demonstrates that interleaving these two capabilities creates synergistic benefits: reasoning traces help the model plan, track progress, and handle exceptions, while actions allow the model to gather information from external sources and ground its reasoning in reality.

The framework operates through a simple but powerful cycle: **Thought** (the model analyzes the current situation), **Action** (the model interacts with an external tool or environment), and **Observation** (the model receives feedback from its action). This cycle repeats until task completion. The key insight is that making reasoning traces explicit and interleaving them with actions allows for more interpretable, controllable, and effective agent behavior compared to either pure reasoning or pure action generation.

ReAct was evaluated on four diverse benchmarks: HotPotQA (multi-hop question answering), Fever (fact verification), ALFWorld (text-based games), and WebShop (web navigation). On knowledge-intensive tasks like HotPotQA and Fever, ReAct overcomes hallucination and error propagation issues common in chain-of-thought reasoning by grounding the model's reasoning in retrieved information. On interactive decision-making tasks (ALFWorld and WebShop), ReAct outperformed imitation and reinforcement learning baselines by 34% and 10% absolute success rate respectively, using only one or two in-context examples.

---

## Key Findings

- **Synergy Between Reasoning and Acting:** Interleaved thought-action-observation cycles outperform pure reasoning or pure acting approaches
- **Hallucination Mitigation:** External tool use (e.g., Wikipedia API) grounds reasoning and reduces hallucination compared to pure chain-of-thought
- **Sample Efficiency:** ReAct achieves strong performance with minimal in-context examples (1-2 shots), unlike RL methods requiring extensive training
- **Interpretability:** Explicit reasoning traces make agent behavior more interpretable and debuggable
- **Error Recovery:** The iterative nature allows agents to recognize and recover from mistakes
- **Generalization:** The framework applies across diverse domains (QA, fact-checking, games, web navigation)

---

## Relevance to Agentic Pipelines

ReAct is arguably the foundational paper for modern agentic LLM systems:

1. **Architectural Blueprint:** The Thought-Action-Observation loop has become the standard pattern for agent frameworks (LangChain, AutoGPT, etc.)
2. **Tool Integration Pattern:** Establishes how LLMs should interact with external tools and APIs in a structured way
3. **Reasoning Transparency:** Shows the importance of explicit reasoning traces for debugging and improving agent behavior
4. **Grounding Mechanism:** Demonstrates how external actions can mitigate LLM hallucination—a critical concern for reliable agents
5. **Few-Shot Learning:** Proves agents can be effective with minimal examples, enabling rapid prototyping and deployment
6. **Failure Recovery:** The iterative loop naturally supports error detection and recovery, essential for robust pipelines

---

## Citation

```bibtex
@inproceedings{yao2023react,
  title={ReAct: Synergizing Reasoning and Acting in Language Models},
  author={Yao, Shunyu and Zhao, Jeffrey and Yu, Dian and Du, Nan and Shafran, Izhak and Narasimhan, Karthik and Cao, Yuan},
  booktitle={ICLR},
  year={2023}
}
```
