# Terminology & Definitions

## Core Concepts

### Agentic Pipeline
A system where an LLM operates autonomously across multiple steps to accomplish a task, typically involving:
- Goal interpretation
- Planning/decomposition
- Tool/action execution
- State management
- Self-correction

**Distinguishing feature:** Autonomy in decision-making beyond single-turn Q&A.

### Agent vs. Assistant
| Aspect | Agent | Assistant |
|--------|-------|-----------|
| Autonomy | High - makes decisions | Low - follows instructions |
| Loop | Multi-step, iterative | Single or few turns |
| Tools | Actively selects and uses | May use when told |
| Goals | Interprets and plans | Executes given tasks |

---

## Problem Categories

### Needle in the Haystack
- **Definition:** Ability to retrieve specific information from within a large context
- **Agent relevance:** Finding relevant prior actions/observations in long histories

### Context Rot (Context Degradation)
- **Definition:** Progressive loss of useful information as context fills with noise
- **Agent relevance:** Multi-step agents accumulate observations, diluting important state

### Memory Retrieval Problems
- **Definition:** Failures in accessing stored information when needed
- **Agent relevance:** Agents with external memory may fail to retrieve relevant past experiences

### Context Pair Matching
- **Definition:** Associating related pieces of information across the context
- **Agent relevance:** Connecting observations from step N with actions at step M

### Hallucination Propagation
- **Definition:** False information generated in one step affecting subsequent steps
- **Agent relevance:** Unlike single-turn, agents can act on hallucinations, causing cascading errors

### Goal Drift
- **Definition:** Gradual shift away from the original objective during multi-step execution
- **Agent relevance:** Long-horizon tasks see the agent optimize for intermediate goals instead of the final target

### Planning Horizon Problem
- **Definition:** Difficulty in creating plans that extend far into the future
- **Agent relevance:** Agents may fail to anticipate consequences of early actions

### Tool Misuse
- **Definition:** Incorrect selection or parameterization of tools
- **Agent relevance:** Agents with many tools may pick wrong ones or use them incorrectly

---

## Architecture Types

### Single-Agent Architectures
- **ReAct:** Reasoning + Acting interleaved
- **Chain-of-Thought + Tools:** Explicit reasoning before tool use
- **Reflexion:** Self-reflection after failures

### Multi-Agent Architectures
- **Debate:** Agents argue to reach consensus
- **Delegation:** Master agent assigns subtasks to specialists
- **Collaborative:** Peer agents work together
- **Adversarial:** Agents check each other's work

### Memory Architectures
- **In-context:** Everything in prompt (limited by context window)
- **Retrieval-augmented:** External vector store for long-term memory
- **Structured:** Database-backed explicit state management
- **Episodic:** Memory of specific past interactions

---

## Evaluation Terms

### Benchmark
A standardized test suite with defined tasks and metrics for measuring agent performance.

### Ground Truth
The correct answer/behavior against which agent outputs are measured.

### Partial Success
Metrics that capture degrees of task completion (not binary pass/fail).

### Reproducibility
Ability to replicate results given stochastic agent behavior.

### Task Complexity
Dimensions: number of steps, tool diversity, domain knowledge required, ambiguity.

---

## Key Metrics

| Metric | Measures | Challenge |
|--------|----------|-----------|
| Success Rate | Binary task completion | Doesn't capture partial progress |
| Steps to Completion | Efficiency | Optimal path often unknown |
| Error Recovery | Resilience | Hard to induce errors consistently |
| Tool Selection Accuracy | Tool use quality | Requires ground truth tool sequences |
| Plan Quality | Planning ability | Subjective without formal specification |

---

## Abbreviations

- **LLM:** Large Language Model
- **RAG:** Retrieval-Augmented Generation
- **CoT:** Chain of Thought
- **ReAct:** Reasoning and Acting
- **SWE:** Software Engineering
- **API:** Application Programming Interface
- **RLHF:** Reinforcement Learning from Human Feedback
