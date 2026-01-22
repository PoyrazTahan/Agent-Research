# Coding Agent Solution Approaches

Last Updated: 2026-01-22

---

## Overview

This document details solution approaches specifically for LLM-based coding agents, complementing the general `approaches_overview.md`. It covers retrieval strategies, code understanding techniques, editing patterns, IDE integration, sandboxing, and human collaboration.

**Key Insight:** Coding agents that combine multiple approaches outperform single-technique systems. The best performers (79%+ SWE-bench Verified) typically integrate:
- Structured code retrieval (RAG + AST)
- Iterative test-driven loops
- Safe execution environments
- Appropriate human checkpoints

---

## 1. Retrieval-Augmented Generation (RAG) for Code

Coding agents cannot fit entire repositories in context. RAG provides relevant code snippets without memorizing codebases.

### 1.1 Code Embedding Approaches

| Model | Training Data | Strengths |
|-------|--------------|-----------|
| **CodeBERT** (Microsoft) | CodeSearchNet | Bidirectional code-NL understanding |
| **UniXcoder** | Code + NL | Cross-language transfer |
| **GraphCodeBERT** | Code + data flow graphs | Structure-aware embeddings |
| **text-embedding-3-small** (OpenAI) | General + code | Strong all-purpose |
| **Cohere embed-code** | Code-focused training | Code retrieval optimized |

**Best Practice:** Combine code-specific embeddings with general-purpose models. CodeBERT for semantic similarity + BM25 for exact term matching.

### 1.2 Dense vs Sparse Retrieval

| Aspect | Dense Retrieval | Sparse (BM25) |
|--------|-----------------|---------------|
| **Captures** | Semantic similarity ("aboutness") | Exact term matching ("contains") |
| **Strength** | Finds similar code with different terminology | Fast, no training, interpretable |
| **Weakness** | Requires training, compute overhead | Misses semantic relationships |
| **Use Case** | "Find similar functions" | "Find exact API usages" |

**Hybrid Formula:**
```
hybrid_score = α × dense_score + (1-α) × sparse_score
```
- α typically 0.5-0.7
- Balances semantic understanding vs exact matching

### 1.3 Graph-Based Retrieval (SpIDER)

Emerging approach: **Spatially Informed Dense Embedding Retrieval**
- Incorporates LLM reasoning over graph-based codebase exploration
- Uses dependency graphs to inform retrieval
- Better handles cross-file relationships

### 1.4 Index-Free RAG (Claude Code Approach)

Claude Code uses basic string matching (grep/ripgrep) rather than traditional embeddings:
- Simpler implementation
- No embedding infrastructure
- Effective for exact symbol lookup
- Limited semantic search capabilities

**Tradeoff:** Simplicity vs semantic understanding. Works well for navigation, less for "find similar" queries.

### 1.5 Chunking Strategies

| Strategy | Description | Best For |
|----------|-------------|----------|
| **Fixed-size** | Split at token/character boundaries | Simple, fast |
| **Line-based** | Split at line boundaries | Preserves logical units |
| **AST-aware (cAST)** | Split at syntax boundaries | Maintains syntactic integrity |
| **Function-level** | One chunk per function | Semantic completeness |

**cAST (AST-Based Chunking):** Outperforms fixed-size by maintaining syntactic integrity and high information density.

---

## 2. AST/Tree-sitter Code Understanding

Structural code analysis enables symbol-level precision beyond text matching.

### 2.1 What Tree-sitter Provides

[Tree-sitter](https://tree-sitter.github.io/tree-sitter/) is an incremental parser that:
- Builds concrete syntax trees in real-time
- Updates efficiently as code changes
- Tolerates syntax errors gracefully
- Supports 40+ languages

### 2.2 Problems Solved

| Problem | How Tree-sitter Helps |
|---------|----------------------|
| Symbol extraction | Identifies functions, classes, variables |
| Cross-file navigation | Maps definitions to references |
| Refactoring safety | Structural understanding of scope |
| Real-time editing | Incremental updates without re-parsing |
| Error tolerance | Partial trees for incomplete code |

### 2.3 Implementation Patterns

**Aider's Repo-Map Approach:**
1. Tree-sitter parses all files → extract definitions/references
2. Build dependency graph (files as nodes, references as edges)
3. Apply PageRank to identify high-relevance files
4. Achieves 4.3-6.5% context utilization while preserving architecture

**Cline's Three-Tier System:**
1. Regex search (ripgrep) for content
2. Fuzzy file/folder search (fzf)
3. AST-based definition extraction (Tree-sitter)

### 2.4 AST vs Tree-sitter: When to Use Each

| AST | Tree-sitter |
|-----|-------------|
| Distilled view of code semantics | Full fidelity to source |
| Ignores formatting, punctuation | Links to exact source locations |
| Best for indexing/understanding | Best for retrieval/editing |

**Best Practice:** Use both together—ASTs for indexing, Tree-sitter for retrieval.

### 2.5 Symbol-Level Localization Gap

**Research Finding:** File-level localization is strong (~75%+ accuracy), but function/class-level is weak.

Mitigation approaches:
- Embedding-based function matching
- Type signature comparison
- Call graph analysis
- Combining BM25 + semantic search at symbol level

---

## 3. Test-Driven Agent Loops

Test feedback provides the most reliable signal for code correctness.

### 3.1 Basic Loop Structure

```
1. Understand task requirements
2. Run existing tests (establish baseline)
3. Generate code change
4. Run tests
5. If failure: analyze error, revise, retry
6. If success: verify coverage and commit
```

### 3.2 Implementation Patterns

**Baseline-First Pattern:**
```
baseline_tests = run_all_tests()
# Know what was passing before changes
```

**Targeted Test Selection:**
- Run only tests affected by changes
- Use coverage data to identify relevant tests
- Fall back to full suite for critical changes

**Iterative Refinement:**
```
for attempt in range(max_retries):
    code = generate_change(context, previous_errors)
    result = run_tests()
    if result.passed:
        return code
    previous_errors = analyze_failures(result)
```

### 3.3 Test Feedback Analysis

| Error Type | Signal | Action |
|------------|--------|--------|
| Syntax error | Build failed | Fix obvious mistakes |
| Type error | Type mismatch | Check signatures |
| Assertion failure | Logic bug | Analyze expected vs actual |
| Runtime exception | API misuse | Check documentation |
| Timeout | Infinite loop | Review loop conditions |

### 3.4 Coverage Considerations

- **Minimum coverage:** Ensure new code has test coverage
- **Mutation testing:** Verify tests actually catch bugs
- **Edge case generation:** Property-based testing for invariants

### 3.5 When Tests Don't Exist

**Strategy:** Generate tests first
1. Understand expected behavior from docs/issue
2. Generate test cases
3. Verify tests fail as expected
4. Implement fix
5. Verify tests pass

**Evidence:** 29.2% improvement possible with iterative refinement [Dou 2024]

---

## 4. Edit Strategies: Diff vs Full-File Rewrite

No universal winner—approach depends on model capabilities and task type.

### 4.1 Approach Comparison

| Approach | Pros | Cons |
|----------|------|------|
| **Full File Rewrite** | Simple, reliable | Slow, costly, may clobber code |
| **Search/Replace Blocks** | Efficient, precise | Context matching errors |
| **Unified Diff** | Familiar format, efficient | Line number drift issues |
| **Semantic Apply** | Fast, accurate | Requires specialized model |

### 4.2 Agent Implementations

| Agent | Primary Approach | Notes |
|-------|------------------|-------|
| **Aider** | Search/Replace blocks | Configurable per model |
| **Cursor** | Diff format | Visual diff reviews |
| **Claude Code** | Full file + checkpoints | Reversible via git |
| **Cline** | Whole file outputs | Requests for diff support |
| **OpenHands** | Diff-based patches | Agent-computer interface |

### 4.3 Search/Replace Format (Aider)

```
file.py
<<<<<<< SEARCH
# Code to find (must match exactly)
=======
# Replacement code
>>>>>>> REPLACE
```

**Challenges:**
- "Cannot find matching context" errors
- Whitespace sensitivity
- Requires unique search patterns

### 4.4 Unified Diff Format

```diff
--- a/file.py
+++ b/file.py
@@ -10,6 +10,7 @@
 def function():
     existing_code()
+    new_code()
     more_existing()
```

**Reduced "lazy coding":** Models less likely to elide code with comments like `# ... original code here ...`

### 4.5 Semantic Apply (Morph)

Third-generation approach:
- Takes original code + AI suggestions
- Purpose-built model merges them
- **10,500 tokens/second** throughput
- **8x fewer errors** than patch-based

**Technical approach:**
- Pruned vocabulary for code
- Hierarchical positional encodings for AST structure
- Custom speculative decoding
- Fused CUDA kernels

### 4.6 Selection Guide

| Task Type | Recommended Approach |
|-----------|---------------------|
| Small bug fix | Search/Replace |
| Major rewrite | Full file |
| Multi-file refactor | Unified diff |
| High-volume edits | Semantic apply |
| Unreliable model | Full file (safer) |

---

## 5. Multi-File Coordination Strategies

Most real tasks require changes across multiple files.

### 5.1 Atomic Transaction Model

```
1. Plan all changes before execution
2. Apply changes in correct dependency order
3. Validate all changes together
4. Commit atomically or rollback entirely
```

**Problems Prevented:**
- Incomplete updates
- Broken intermediate states
- Interface mismatches

### 5.2 Dependency-Aware Ordering

| Change Type | Order |
|-------------|-------|
| Interface definition | First |
| Implementation | Second |
| Callers/consumers | Third |
| Tests | Last |

**Example:** Renaming a function
1. Update function definition
2. Update all callers (discovered via LSP references)
3. Update tests
4. Update documentation

### 5.3 Pre-Flight Validation

Before applying multi-file changes:
```
1. Dry-run type checking across all files
2. Verify import graph consistency
3. Check for circular dependencies
4. Validate test file alignment
```

### 5.4 Rollback Strategies

| Strategy | Implementation | Recovery Speed |
|----------|---------------|----------------|
| Git commits | Checkpoint before changes | Fast |
| File backups | Copy originals | Fast |
| Journal log | Record all mutations | Medium |
| Shadow copy | Maintain parallel state | Fast |

### 5.5 Handling Failure Mid-Transaction

```
try:
    apply_change(file1)
    apply_change(file2)
    apply_change(file3)
except:
    rollback_all()
    report_failure_point()
```

**Best Practice:** Always maintain recoverable state.

---

## 6. IDE Integration Patterns (LSP)

The Language Server Protocol provides semantic code intelligence.

### 6.1 LSP Capabilities for Agents

| Capability | Description | Agent Use |
|------------|-------------|-----------|
| **goToDefinition** | Jump to symbol source | Navigation |
| **findReferences** | Locate all usages | Refactoring |
| **documentSymbol** | File structure outline | Context building |
| **hover** | Type info and docs | Understanding |
| **getDiagnostics** | Errors and warnings | Validation |
| **rename** | Safe symbol renaming | Refactoring |
| **codeActions** | Available refactorings | Suggestions |

### 6.2 Performance Impact

**Without LSP:** Text search (grep) - ~45 seconds, high false positives
**With LSP:** Semantic navigation - ~50ms, precise

### 6.3 Supported Languages (Claude Code LSP)

Python, TypeScript, Go, Rust, Java, C/C++, C#, PHP, Kotlin, Ruby, HTML/CSS

### 6.4 Integration Patterns

**Real-Time Diagnostics:**
```
1. Make edit
2. LSP returns diagnostics
3. If errors: feed back to LLM
4. Generate fix
5. Repeat until clean
```

**Reference-Aware Refactoring:**
```
1. Find all references to symbol
2. Plan changes for each location
3. Apply changes atomically
4. Validate via diagnostics
```

### 6.5 Agent Client Protocol (ACP)

Emerging standard: "LSP for AI Coding Agents"
- Launched August 2025 by Zed Editor
- Google Gemini CLI first implementation
- Goal: Switch agents without switching editor
- Apache License

### 6.6 When LSP Isn't Available

Fallback strategies:
- Tree-sitter for syntax analysis
- ctags/gtags for symbol indexing
- Regex-based search
- File extension heuristics

---

## 7. Sandboxing and Safe Execution

Executing AI-generated code requires isolation.

### 7.1 Why Sandboxing Matters

**Risks of direct execution:**
- Secret exposure
- Resource exhaustion
- Container escapes
- Malicious code injection
- System corruption

**Scale context:** Cursor generates ~1 billion lines of accepted code daily.

### 7.2 Sandboxing Solutions Comparison

| Solution | Isolation | Boot Time | Best For |
|----------|-----------|-----------|----------|
| **E2B** | Firecracker microVM | ~150ms | Security-critical |
| **Modal** | gVisor container | Sub-second | Serverless scale |
| **Docker** | Container | ~1s | General purpose |
| **Self-hosted K8s** | Variable | Variable | Full control |

### 7.3 E2B Architecture

Uses **Firecracker microVMs** (same technology as AWS Lambda):

| Metric | Value |
|--------|-------|
| Boot time | ~150ms |
| Memory overhead | <5MB per VM |
| Max session | 24 hours |

**Why Firecracker over containers:**
- Each VM has its own kernel
- True hardware-level isolation
- Cannot escape to host

**Template system:** Pre-warmed VM snapshots enable sub-200ms fully provisioned sandboxes.

### 7.4 Modal Architecture

Uses **gVisor** container runtime:
- Application kernel intercepts syscalls
- Serverless scaling to millions of executions
- Sub-second starts
- Built-in networking tunnels
- Per-sandbox egress policies

### 7.5 Integration Example

```python
# HuggingFace smolagents
executor_type="e2b"      # Firecracker VMs
executor_type="modal"    # gVisor containers
executor_type="docker"   # Standard containers
```

### 7.6 Security Best Practices

1. **Network isolation:** No egress by default
2. **Resource limits:** CPU, memory, time caps
3. **Read-only mounts:** Prevent file system writes
4. **Capability dropping:** Remove unnecessary permissions
5. **Seccomp profiles:** Restrict syscalls
6. **Audit logging:** Track all executions

### 7.7 When to Use Each

| Use Case | Recommended |
|----------|-------------|
| Production agent execution | E2B (microVM) |
| Rapid iteration/dev | Docker |
| Serverless scale | Modal |
| Maximum security | E2B + network isolation |
| Local development | Docker Compose |

---

## 8. Human Feedback Integration

Optimal human involvement improves both safety and success rates.

### 8.1 Feedback Patterns

| Pattern | Description | Best For |
|---------|-------------|----------|
| **Approval gates** | Human confirms before execution | High-risk changes |
| **Granular diffs** | Small, reviewable chunks | Pair programming |
| **Confidence thresholds** | Auto-proceed above threshold | Routine changes |
| **Checkpoint saves** | Git commits at stable points | Long tasks |
| **Uncertainty signaling** | Agent expresses doubt | User attention routing |

### 8.2 Issue Quality Impact

**Finding:** Clear problem descriptions improve agent success by **1.95x** [Meng 2024]

**Good issue characteristics:**
- Specific problem statement
- Reproduction steps
- Expected vs actual behavior
- Proposed solution direction (optional)

### 8.3 Edit Granularity Optimization

| Granularity | User Experience | Oversight Quality |
|-------------|-----------------|-------------------|
| Too fine | Confirmation fatigue | High but tedious |
| Too coarse | Loss of control | Low, may miss errors |
| Optimal | Meaningful checkpoints | Balanced attention |

**Optimal approach:** Group related changes, separate unrelated ones.

### 8.4 Session Context Persistence

**Problem:** Context loss between sessions forces repeated explanations.

**Solutions:**
- Persistent conversation history
- Checkpoint files with context summaries
- Git commit messages as context anchors
- Memory systems (episodic, long-term)

### 8.5 Trust Calibration

| Issue | Description | Mitigation |
|-------|-------------|------------|
| **Over-trust** | Accepting without review | Mandatory diff review |
| **Under-trust** | Rejecting valid suggestions | Track success rate |
| **Automation complacency** | Reduced vigilance | Rotate review intensity |

### 8.6 Feedback Loop Design

```
1. Agent proposes change with explanation
2. Show diff with syntax highlighting
3. Highlight risk areas (new dependencies, removed tests)
4. Offer: Accept / Reject / Edit / Ask question
5. If rejected: feed rejection reason back to agent
6. Agent incorporates feedback for next attempt
```

### 8.7 When to Require Human Approval

**Always require for:**
- Changes to authentication/authorization
- Database schema modifications
- Deletion of production data
- Changes to deployment configs
- Removal of test coverage
- Security-sensitive code

**Can auto-proceed for:**
- Formatting/style fixes
- Documentation updates
- Test additions (not removals)
- Dependency version bumps (minor)

---

## 9. Solution Selection Matrix

### 9.1 By Task Type

| Task | RAG | AST | Tests | Edit | Sandbox | Human |
|------|-----|-----|-------|------|---------|-------|
| Bug fix | High | Med | High | Diff | Opt | Approve |
| New feature | High | Med | High | Full | Yes | Plan+Approve |
| Refactor | Med | High | High | Diff | Opt | Approve |
| Migration | High | High | High | Atomic | Yes | Plan+Approve |
| UI change | Low | Low | Med | Full | Opt | Visual review |

### 9.2 By Repository Size

| Size | RAG | Context Strategy |
|------|-----|------------------|
| <1k files | Opt | Full tree possible |
| 1k-10k files | Yes | Selective retrieval |
| >10k files | Required | Aggressive pruning |
| Monorepo | Required | Service boundaries |

### 9.3 Cost-Performance Tradeoffs

| Approach | Cost | Reliability | Speed |
|----------|------|-------------|-------|
| Single-pass | $ | Low | Fast |
| RAG + single | $$ | Medium | Medium |
| RAG + test loop | $$$ | High | Slow |
| RAG + test + human | $$$$ | Highest | Slowest |

---

## 10. Emerging Approaches

### 10.1 Ensemble Agents

Different agents solve different problems. Combination approaches:
- Route by task type
- Vote on solutions
- Cascade from cheap to expensive

### 10.2 Static Analysis Integration

- Type checkers as feedback (mypy, tsc)
- Linters for style/security (eslint, ruff)
- Complexity metrics for code quality
- Coverage tools for test adequacy

### 10.3 Symbolic + Neural Hybrids

- Formal planners for action sequencing
- LLMs for semantic understanding
- SMT solvers for constraint verification
- Property-based testing for specification

---

## Citations

- [Dou 2024] - What's Wrong with Your Code, arXiv:2407.06153
- [Meng 2024] - Bug Fixing Agents, arXiv:2411.10213
- [Tree-sitter] - tree-sitter.github.io
- [LSP] - microsoft.github.io/language-server-protocol
- [E2B] - e2b.dev/docs
- [Modal] - modal.com/docs
- [Aider] - aider.chat/docs
- [Morph] - morphllm.com
- [SpIDER] - arXiv:2512.16956
- [cAST] - arXiv:2506.15655
- [RAGFlow Review] - ragflow.io/blog/rag-review-2025
- [COIR Benchmark] - ACL 2025
