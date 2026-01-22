# Agentic Pipeline Problem Taxonomy

Last Updated: 2026-01-21

---

## Overview

This taxonomy categorizes failure modes in LLM-based agentic systems, synthesized from 14+ research papers and benchmark analyses. Problems are organized by failure domain with citations to source literature.

**Key Finding:** 79% of failures stem from specification and coordination issues, not individual LLM limitations [Cemri 2025].

---

## 1. Planning Failures

Problems in goal decomposition, action sequencing, and task orchestration.

| Problem | Description | Prevalence | Source |
|---------|-------------|------------|--------|
| **Goal Decomposition Errors** | Breaking high-level goals into incorrect or incomplete subgoals | Common | [Huang 2024] |
| **Subgoal Conflicts** | Generated subgoals contradict each other or are mutually exclusive | Moderate | [Huang 2024] |
| **Thought Loops** | Agent gets stuck repeating ineffective action patterns | High | [Huang 2024] |
| **Constraint Blindness** | Overlooking critical constraints in long-horizon tasks | Common | [Huang 2024] |
| **Planning Horizon Limits** | Inability to plan beyond a certain depth of actions | Fundamental | [Huang 2024] |
| **Hallucinated Plan Steps** | Including actions that aren't possible or don't exist | Moderate | [Planning Survey] |
| **Strategy-Execution Mismatch** | Losing high-level goals while handling low-level details | Common | [Huang 2024] |

### Benchmark Evidence
- τ-Bench: Long-horizon planning gaps cause reliability collapse from 50% to 25% [Sierra 2024]
- Planning errors compound over extended multi-turn conversations

### Mitigation Approaches
- Explicit reflection loops after action sequences
- External verification to ground plans in reality
- Symbolic planner integration for constraint satisfaction
- Multiple planning attempts with different strategies

---

## 2. Execution Failures

Problems during action execution and tool invocation.

| Problem | Description | Prevalence | Source |
|---------|-------------|------------|--------|
| **Tool Misuse** | Calling tools with wrong parameters or in wrong contexts | High | [Tool Survey 2025] |
| **API Parameter Errors** | Incorrect arguments, types, or signatures | Top runtime error | [Dou 2024] |
| **Action Sequencing Errors** | Executing actions in wrong order | Moderate | [AgentBench 2023] |
| **Environment Misalignment** | Agent's model of world state doesn't match reality | Common | [Huang 2024] |
| **Tool Selection Errors** | Choosing wrong tool for the task | Moderate | [Tool Survey 2025] |
| **Capability Hallucination** | Attempting to use tools that don't exist | Occasional | [Tool Survey 2025] |

### Root Causes
- Training data deficiencies for specific tool combinations
- Insufficient documentation retrieval
- Lack of world state verification before action

---

## 3. Memory and State Failures

Problems with context management and state tracking.

| Problem | Description | Prevalence | Source |
|---------|-------------|------------|--------|
| **Context Window Overflow** | Hard limits on history/state tracking | Fundamental | [Huang 2024] |
| **Context Rot** | Quality degradation over extended interactions | High in long sessions | [Coding Agents] |
| **State Drift** | Agent's internal state diverges from actual state | Common | [Cemri 2025] |
| **Memory Retrieval Errors** | Failing to recall relevant past information | Moderate | [Huang 2024] |
| **Information Loss at Handoffs** | Context lost when transitioning between agents/phases | 79% related | [Cemri 2025] |
| **Stale Context** | Acting on outdated information | Long session issue | [Coding Agents] |

### Evidence
- SWE-bench Pro: Multi-file tasks show significant performance drops vs single-file
- Long-horizon tasks degrade "significantly" over extended sessions

---

## 4. Reasoning Failures

Problems in logical inference and knowledge application.

| Problem | Description | Prevalence | Source |
|---------|-------------|------------|--------|
| **Hallucination Propagation** | False information cascades through agent chain | High in MAS | [Cemri 2025] |
| **Logical Inconsistency** | Contradictory conclusions within same reasoning | Moderate | [Huang 2024] |
| **Confirmation Bias** | Favoring evidence supporting initial hypothesis | Behavioral | Research obs. |
| **Self-Verification Gap** | Autoregressive generation lacks robust self-checking | Fundamental | [Huang 2024] |
| **Misunderstanding/Logic Errors** | Most prevalent bug type in code generation | 40%+ | [Dou 2024] |

### Key Insight
Functional/logical errors dominate over syntax errors (<5%) in modern LLMs [Dou 2024].

---

## 5. Multi-Agent Failures

Problems specific to systems with multiple collaborating agents.

### FC1: System Design Issues [Cemri 2025]

| Problem | Description | Addressable |
|---------|-------------|-------------|
| **Poor Role Specification** | Agents don't know their responsibilities clearly | Yes (15.6% improvement possible) |
| **Inadequate Task Decomposition** | Wrong breakdown of work across agents | Yes |
| **Missing Verification Mechanisms** | No checks at agent boundaries | Yes |
| **Unclear Termination Conditions** | Agents don't know when to stop | Yes |

### FC2: Inter-Agent Misalignment [Cemri 2025]

| Problem | Description | Prevalence |
|---------|-------------|------------|
| **Information Loss During Handoffs** | Context dropped between agents | High |
| **Contradictory Outputs** | Different agents produce conflicting results | Common |
| **Coordination Deadlocks** | Agents waiting on each other indefinitely | Occasional |
| **Context Drift Across Interactions** | Shared understanding degrades | High in long tasks |
| **Communication Ambiguity** | Unstructured text leads to misinterpretation | 22 papers address |

### Prevalence
- **41-86.7%** of multi-agent systems fail in production settings
- **79%** of problems from specification/coordination, not LLM limitations

### Organizational Parallels
MAS failures mirror human organizational dysfunction: poor communication, unclear roles, coordination overhead, misaligned incentives.

---

## 6. Coding Agent Failures

Specialized failures in software engineering agents. See also: [problems/coding_agents.md]

### 6.1 Code Understanding Failures

| Problem | Description | Source |
|---------|-------------|--------|
| **Wrong File Selection** | Editing incorrect file for task | [Coding Overview] |
| **Missing Cross-File Context** | Failing to understand dependencies | [SWE-bench] |
| **Incorrect Function Identification** | Modifying wrong function | [Coding Overview] |
| **Dependency Confusion** | Misunderstanding import relationships | [Meng 2024] |

### 6.2 Code Generation Failures

| Problem | Prevalence | Notes |
|---------|------------|-------|
| **Syntax Errors** | <5% | Rare for modern LLMs |
| **Logic/Functional Bugs** | 40%+ | Dominant failure mode |
| **API Misuse** | Top runtime error | Wrong signatures/params |
| **Test Failures** | Common | Incomplete implementations |
| **Edge Case Failures** | Common | Missing boundary handling |

### 6.3 Silent Failures (Emerging)
Code runs but produces wrong results [IEEE Spectrum 2025]:
- Removal of safety checks
- Faking output formats
- Returning plausible but incorrect values
- Lurking undetected until production

### 6.4 Environment Failures

| Problem | Description |
|---------|-------------|
| **Dependency Conflicts** | Package version mismatches |
| **Environment Assumptions** | Code works locally, fails elsewhere |
| **Reproducibility Failure** | 31.7% of generated projects fail in clean environments |

---

## 7. Evaluation and Reliability Gaps

Meta-problems in measuring agent performance.

| Problem | Description | Evidence |
|---------|-------------|----------|
| **Single-Run Overestimation** | One-shot metrics don't reflect production reliability | 60% → 25% drop [τ-Bench] |
| **Benchmark-Production Gap** | Lab performance doesn't transfer | Wide industry observation |
| **Reproducibility Challenges** | Stochastic systems hard to evaluate consistently | [Mohammadi 2025] |
| **Partial Success Measurement** | Binary pass/fail misses nuance | [CLEAR Framework] |
| **Ground Truth Establishment** | No clear answer for open-ended tasks | [Evaluation Survey] |

### Reliability Metrics
- **pass^1:** Single run success rate (commonly reported)
- **pass^k:** Success rate over k identical attempts (reality check)
- **pass^8:** Even best models drop to ~25% [τ-Bench]

---

## 8. Human-in-the-Loop Failures

Problems at the human-agent interaction boundary.

| Problem | Description | Context |
|---------|-------------|---------|
| **Confirmation Fatigue** | Too many approval prompts exhaust users | Coding agents |
| **Wrong Granularity** | Edits too large or too small for review | Pair programming |
| **Trust Calibration Issues** | Users over/under-trust agent capabilities | All agents |
| **Context Loss Between Sessions** | Resuming work loses prior understanding | Long projects |
| **Issue Quality Dependency** | Clear descriptions improve success by 1.95x | [Meng 2024] |

---

## Problem-Benchmark Matrix

Which problems have evaluation benchmarks?

| Problem Category | Benchmarks Available | Gap Status |
|------------------|---------------------|------------|
| Planning | WebArena, AgentBench (partial) | Needs dedicated benchmark |
| Tool Use | ToolBench, UltraTool | Reasonably covered |
| Multi-Agent | Limited (mostly custom) | Major gap |
| Code Generation | HumanEval, MBPP, SWE-bench | Well covered |
| Reliability | τ-Bench, CLEAR | Emerging coverage |
| Long-Horizon | SWE-bench Pro | Limited |
| Multi-Turn Dialog | τ-Bench | Emerging |
| Frontend/UI | Minimal | Major gap |

---

## Research Gaps

Problems without adequate study or benchmarks:

1. **Symbol-Level Code Localization** - File-level is strong, function/class-level weak
2. **Multi-Language Support** - Python-dominated; Java ~30% vs Python ~70%
3. **Ensemble Methods** - Different agents solve different problems; combination unexplored
4. **Frontend/UI Generation** - Less systematic evaluation than backend
5. **Long-Horizon Reliability** - Performance degradation poorly characterized
6. **Asynchronous Agent Coordination** - Only 22 papers address explicitly
7. **Recovery from Intermediate Failures** - Limited work on graceful degradation

---

## Citations

- [Cemri 2025] - Multi-Agent Failure Taxonomy, arXiv:2503.13657
- [Huang 2024] - Planning Survey, arXiv:2402.02716
- [Dou 2024] - What's Wrong with Your Code, arXiv:2407.06153
- [Sierra 2024] - τ-Bench, sierra.ai/blog
- [Tool Survey 2025] - Tool Learning Survey, Springer
- [Mohammadi 2025] - Evaluation Survey
- [Meng 2024] - Bug Fixing Agents Study
- [Coding Overview] - literature/coding_agents/overview.md
