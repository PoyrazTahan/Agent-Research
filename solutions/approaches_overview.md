# Solution Approaches for Agentic Pipeline Problems

Last Updated: 2026-01-22

---

## Overview

This document categorizes methodological approaches for addressing failure modes in LLM-based agentic systems. Solutions are organized by approach type: architectural patterns, prompting strategies, training-based methods, and tool integration. A problem-solution mapping ties specific approaches to failure modes documented in `problems/taxonomy.md`.

**Key Finding:** 79% of multi-agent failures stem from specification and coordination issues, not LLM limitations—suggesting architectural and design solutions may be more effective than improving individual model capabilities [Cemri 2025].

---

## 1. Architectural Approaches

Structural patterns for organizing agent systems.

### 1.1 ReAct: Reasoning + Acting Interleaving

**Pattern:** Thought → Action → Observation → Loop

```
Observation: Current state/feedback
Thought: Analyze situation, plan next step
Action: Execute tool/environment interaction
Observation: Receive result
(repeat)
```

**Problems Addressed:**
- Hallucination (grounds reasoning in observations)
- Planning errors (iterative correction)
- Tool misuse (feedback enables adjustment)

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Interpretable reasoning trace | Can loop endlessly |
| Iterative refinement | Higher compute cost |
| Error recovery | May compound errors without safeguards |

**Source:** [Yao 2022] ReAct paper - foundational pattern for most agent frameworks

---

### 1.2 Agentless: Simple Pipeline

**Pattern:** Localization → Repair → Validation

```
1. Hierarchical Localization: File → Class/Function → Edit location
2. Repair: Generate multiple candidate patches (diff format)
3. Validation: Test and filter incorrect candidates
```

**Problems Addressed:**
- Complex agent overhead (eliminates it)
- Failure mode reduction (fewer components)
- Cost efficiency ($0.70 vs multi-dollar agent runs)

**When to Use:**
- Bug fixing tasks with clear specifications
- When cost matters more than flexibility
- Baseline comparison for agent complexity justification

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Low cost, simple | No iterative refinement |
| Fewer failure modes | Limited to localized fixes |
| Reproducible | Can't handle exploration tasks |

**Source:** [Xia 2025] Agentless - FSE Distinguished Paper

---

### 1.3 Architect/Editor (Two-Stage)

**Pattern:** Architect (plan) → Editor (execute)

```
Architect Model:
- Analyzes repository structure
- Creates high-level change plan
- Identifies affected files

Editor Model:
- Implements specific changes
- Follows architect's guidance
- Handles low-level syntax
```

**Problems Addressed:**
- Strategy-execution mismatch (separation of concerns)
- Context overflow (architect can use larger context)
- Planning quality (dedicated planning phase)

**Used By:** Aider (SOTA pair programmer)

**Source:** [Aider architecture documentation]

---

### 1.4 Subagent Delegation

**Pattern:** Main Agent → Specialized Subagents

```
Main Agent:
- Task decomposition
- Subagent coordination
- Result synthesis

Specialized Subagents:
- Code search specialist
- File editing specialist
- Testing specialist
- etc.
```

**Problems Addressed:**
- Context overflow (distribute across specialists)
- Tool expertise (focused training per domain)
- Scalability (add specialists as needed)

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Focused expertise | Context switching costs |
| Modular scaling | Coordination overhead |
| Parallel execution | Handoff information loss |

**Used By:** Claude Code

---

### 1.5 Multi-Agent Coordination Patterns

From [Cemri 2025] intervention studies:

**Explicit Contracts Between Agents:**
- Define input/output schemas
- Specify preconditions and postconditions
- Validate at handoff boundaries

**Structured Communication Protocols:**
```
Instead of: unstructured text messages
Use: JSON/schema-constrained messages with required fields
```

**Circuit Breakers:**
- Timeout mechanisms for deadlock prevention
- Fallback behaviors when agents fail
- Maximum retry limits

**Verification Steps at Handoffs:**
- Output validation before passing to next agent
- Consistency checks across agent outputs
- Human checkpoints for critical decisions

**Problems Addressed:**
- Inter-agent misalignment (79% of MAS failures)
- Coordination deadlocks
- Information loss during handoffs
- Hallucination propagation

---

## 2. Prompting-Based Approaches

Strategies for structuring LLM inputs without architectural changes.

### 2.1 Chain-of-Thought (CoT)

**Pattern:** "Let's think step by step..."

**Problems Addressed:**
- Reasoning errors (explicit reasoning trace)
- Complex task decomposition

**Limitations:**
- Doesn't prevent hallucination
- No external grounding
- Adds tokens/cost

---

### 2.2 Self-Consistency

**Pattern:** Generate multiple reasoning paths, vote on answer

```
1. Generate N independent solutions
2. Extract final answers from each
3. Return majority answer
```

**Problems Addressed:**
- Single-run unreliability (multiple attempts)
- Reasoning variance

**Evidence:** Significantly improves over single CoT, but expensive

---

### 2.3 Reflexion / Self-Refine

**Pattern:** Generate → Critique → Refine

```
1. Generate initial output
2. Self-critique: identify issues
3. Generate improved version
4. Repeat until satisfactory
```

**Problems Addressed:**
- Planning errors (iterative correction)
- Thought loops (explicit reflection breaks patterns)
- Self-verification gap (external critique step)

**Critical Insight:** Reflection is "indispensable" for planning [Huang 2024]

---

### 2.4 Role Specification

**Pattern:** Detailed agent role definitions

```
You are a [specific role] agent responsible for [specific tasks].
You should NOT do [out-of-scope tasks].
You MUST [critical constraints].
Your outputs will be used by [downstream agents/humans].
```

**Problems Addressed:**
- Poor role specification (direct solution)
- Task overlap in multi-agent systems
- Role confusion

**Evidence:** Up to 15.6% improvement from role specification alone [Cemri 2025]

---

### 2.5 Structured Output Formats

**Pattern:** Enforce schema-constrained outputs

```
Output your response in this exact format:
{
  "analysis": "...",
  "confidence": 0.0-1.0,
  "next_action": "...",
  "dependencies": [...]
}
```

**Problems Addressed:**
- Communication ambiguity between agents
- Parsing errors
- Output validation

---

## 3. Planning-Specific Approaches

From [Huang 2024] Planning Survey.

### 3.1 Task Decomposition Methods

| Method | Description | Use Case |
|--------|-------------|----------|
| Goal decomposition | Break high-level goal into subgoals | Complex tasks |
| Hierarchical Task Networks | Nested task structure | Structured domains |
| Progressive refinement | Start coarse, add detail | Uncertain scope |

---

### 3.2 Plan Selection Methods

| Method | Description | Tradeoff |
|--------|-------------|----------|
| Multi-plan generation | Generate N plans, score and select | Higher cost, better quality |
| Tree-of-Thought | Explore plan tree with backtracking | Good for branching decisions |
| Monte Carlo Tree Search | MCTS integration for planning | Strong for games/simulations |

---

### 3.3 External Module Integration

**Symbolic Planner Integration (PDDL):**
- Use formal planners for action sequencing
- LLM provides semantic grounding
- Hybrid approach balances rigor and flexibility

**Knowledge Base Grounding:**
- Retrieve factual constraints
- Validate plans against known facts
- Reduce hallucinated constraints

**Tool Use for State Verification:**
- Query actual world state before action
- Validate assumptions
- Reduce environment misalignment

---

### 3.4 Memory Systems for Planning

| Memory Type | Purpose | Implementation |
|-------------|---------|----------------|
| Episodic | Store past attempts | Vector DB of experiences |
| Working | Current task context | Context window management |
| Long-term | Cross-session knowledge | External storage + retrieval |

**Problems Addressed:**
- Context overflow
- State drift
- Learning from failures

---

## 4. Tool Integration Approaches

From [Tool Learning Survey 2025].

### 4.1 Tool Retrieval Methods

**Training-Based:**
- Fine-tuned tool retrievers
- Embedding-based tool matching
- Learned tool relevance scoring

**Non-Training-Based:**
- In-context tool descriptions
- Tool documentation prompting
- Example-based tool selection

---

### 4.2 Tool Planning Methods

**Inherent Reasoning:**
- LLM directly reasons about tool sequences
- No external components
- Simple but limited

**External Reasoning Tools:**
- Dedicated planning module
- Graph-based tool chaining
- Constraint satisfaction planners

---

### 4.3 Validation and Sandboxing

**Code Execution Sandboxing:**
- Docker containers for safe execution
- Permission-limited environments
- Timeout and resource limits

**Output Validation:**
- Type checking
- Schema validation
- Test execution

**Problems Addressed:**
- Tool misuse (validation catches errors)
- Environment issues (sandboxing isolates failures)
- Security (limited permissions)

---

## 5. Coding Agent-Specific Solutions

### 5.1 Fault Localization Strategies

| Strategy | Description | Effectiveness |
|----------|-------------|---------------|
| Hierarchical search | File → Class → Function → Line | Strong at file level |
| BM25 retrieval | Keyword-based code search | Fast, reasonable accuracy |
| Embedding similarity | Semantic code matching | Better for concept search |
| AST-based | Structural code analysis | Precise for refactoring |

**Gap:** Symbol-level (function/class) localization significantly weaker than file-level

---

### 5.2 Edit Strategies

| Strategy | Use Case | Tradeoff |
|----------|----------|----------|
| Diff-based patches | Bug fixes, small changes | Precise, low risk |
| Full file rewrite | Major changes, new files | More flexible, higher risk |
| AST manipulation | Refactoring | Structurally correct, limited flexibility |
| Search-and-replace | Simple transformations | Fast, limited scope |

---

### 5.3 Test-Driven Agent Loops

```
1. Understand task requirements
2. Run existing tests (establish baseline)
3. Generate code change
4. Run tests
5. If failure: analyze, revise, retry
6. If success: verify and commit
```

**Problems Addressed:**
- Silent failures (tests catch them)
- Logic bugs (test feedback)
- Incomplete implementations (test coverage)

**Evidence:** Agents excel with test-driven feedback loops [Coding Overview]

---

### 5.4 Human-in-the-Loop Patterns

| Pattern | Description | When to Use |
|---------|-------------|-------------|
| Approval gates | Human confirms before execution | High-risk changes |
| Granular diffs | Small, reviewable change chunks | Pair programming |
| Confidence thresholds | Auto-proceed above threshold | Routine changes |
| Checkpoint saves | Git commits at stable points | Long tasks |

**Best Practice:** Clear problem descriptions improve success by 1.95x [Meng 2024]

---

## 6. Problem-Solution Mapping

| Problem Category | Primary Solutions | Effectiveness |
|------------------|-------------------|---------------|
| **Planning Failures** | Reflexion, External planners, Multi-plan selection | Moderate-High |
| **Thought Loops** | Explicit reflection, Circuit breakers, Max iterations | High |
| **Execution/Tool Misuse** | Tool validation, Sandboxing, Structured outputs | High |
| **Memory/Context Overflow** | External memory, Hierarchical summaries, Subagents | Moderate |
| **Hallucination** | External grounding, ReAct, Knowledge base validation | Moderate |
| **Multi-Agent Coordination** | Contracts, Structured protocols, Verification gates | High (15.6% improvement) |
| **Code Understanding** | Hierarchical localization, Embedding search, AST analysis | File-level: High; Symbol-level: Weak |
| **Code Generation** | Test-driven loops, Multiple candidates, Diff format | Moderate-High |
| **Silent Failures** | Comprehensive testing, Human review, Output validation | Requires human involvement |
| **Reliability** | Self-consistency, Multi-run evaluation, Ensemble methods | Compute-expensive |

---

## 7. Under-Explored Solution Directions

### 7.1 Research Gaps

| Direction | Current State | Opportunity |
|-----------|---------------|-------------|
| **Symbol-Level Localization** | File-level strong, function-level weak | Better AST/semantic methods |
| **Ensemble Agents** | Different agents solve different problems | Combination approaches |
| **Asynchronous Coordination** | Only 22 papers address | Distributed systems techniques |
| **Multi-Language Support** | Python-dominated | Transfer learning, polyglot benchmarks |
| **Long-Horizon Reliability** | Performance degrades over time | Memory systems, context compression |
| **Frontend/UI Generation** | Less systematic evaluation | Dedicated benchmarks, visual feedback |
| **Recovery from Intermediate Failures** | Limited graceful degradation | Checkpoint and restore, partial credit |

### 7.2 Promising Hybrid Approaches

1. **Symbolic + Neural Planning:** Formal planners for structure, LLMs for semantics
2. **Static Analysis + LLM:** Type checkers, linters as feedback to LLM
3. **Human-AI Teaming:** Optimize human involvement rather than eliminate it
4. **Curriculum Learning for Agents:** Progressive task difficulty during deployment
5. **Multi-Agent Ensembles:** Different architectures voting on solutions

### 7.3 Organizational Theory Applications

Given that 79% of MAS failures mirror human organizational dysfunction:
- **Conway's Law for Agents:** Agent structure should match task decomposition
- **Microservice Patterns:** Independent agents with defined interfaces
- **SLA Contracts:** Define performance expectations between agents
- **Observability:** Logging, tracing, monitoring for agent systems

---

## 8. Solution Selection Guide

### For Single-Agent Tasks

| Task Type | Recommended Approach | Rationale |
|-----------|---------------------|-----------|
| Simple bug fix | Agentless pipeline | Low cost, sufficient capability |
| Exploratory coding | ReAct with reflection | Needs iterative refinement |
| Large refactoring | Architect/Editor | Separation of concerns |
| Multi-file changes | Subagent delegation | Distribute context load |

### For Multi-Agent Tasks

| Challenge | Solution Pattern |
|-----------|-----------------|
| Coordination failures | Explicit contracts, structured protocols |
| Information loss | Handoff verification, schema validation |
| Deadlocks | Circuit breakers, timeouts |
| Role confusion | Detailed role specification (15.6% improvement) |

### Cost-Performance Tradeoffs

| Approach | Cost | Reliability | When to Use |
|----------|------|-------------|-------------|
| Single-pass generation | Low | Low | Rapid prototyping |
| Agentless pipeline | Low | Moderate | Bug fixes, clear specs |
| ReAct single-run | Moderate | Moderate | Standard agentic tasks |
| Self-consistency (N runs) | High | Higher | Production reliability |
| Human-in-the-loop | Variable | Highest | Critical systems |

---

## Citations

- [Yao 2022] - ReAct: Synergizing Reasoning and Acting, ICLR 2023
- [Xia 2025] - Agentless: Demystifying LLM-based Software Engineering Agents, FSE 2025
- [Huang 2024] - Planning Survey, arXiv:2402.02716
- [Cemri 2025] - Multi-Agent Failure Taxonomy, arXiv:2503.13657
- [Tool Survey 2025] - LLM-Based Agents for Tool Learning, Springer
- [Meng 2024] - Bug Fixing Agents Study, ByteDance
- [Coding Overview] - literature/coding_agents/overview.md
