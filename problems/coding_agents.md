# Coding Agent Problem Taxonomy

Last Updated: 2026-01-21

---

## Overview

This document details failure modes specific to LLM-based coding agents, synthesized from SWE-bench analyses, the "What's Wrong with Your Code" study [Dou 2024], bug fixing agent research [Meng 2024], and industry observations.

**Key Stats:**
- 40%+ of failures are functional/logic bugs (not syntax)
- 31.7% reproducibility failure rate for generated projects
- Issue quality impacts success by 1.95x
- SWE-bench Verified: 79% SOTA | SWE-bench Pro: 45% SOTA (harder tasks)

---

## 1. Code Understanding Failures

Problems in correctly interpreting existing code.

### 1.1 File-Level Localization Errors

| Problem | Description | Impact |
|---------|-------------|--------|
| **Wrong File Selection** | Agent edits an incorrect file | Complete task failure |
| **Missing File Discovery** | Fails to find relevant files | Incomplete solution |
| **Stale File Context** | Working with outdated file version | Merge conflicts |

**Benchmark Evidence:**
- File-level localization is generally strong
- Multi-file tasks show significant accuracy drops

### 1.2 Symbol-Level Localization Errors

| Problem | Description | Gap Status |
|---------|-------------|------------|
| **Wrong Function Identification** | Modifies incorrect function | Research gap |
| **Class Confusion** | Edits wrong class in inheritance hierarchy | Moderate study |
| **Variable Scope Errors** | Misunderstands variable lifetime | Common failure |

**Research Gap:** Symbol-level (function/class) localization is weak compared to file-level.

### 1.3 Cross-File Context Failures

| Problem | Description |
|---------|-------------|
| **Dependency Confusion** | Misunderstands import relationships |
| **Interface Mismatch** | Changes break dependent code |
| **Type Propagation Errors** | Type changes don't propagate correctly |
| **Circular Dependency Blindness** | Creates or ignores circular imports |

---

## 2. Code Generation Failures

Problems in producing correct new code.

### 2.1 Bug Type Distribution [Dou 2024]

| Bug Type | Prevalence | Description |
|----------|------------|-------------|
| **Functional/Logic Bugs** | 40%+ | Dominant failure mode |
| **Misunderstanding Errors** | Most common sub-type | Incorrect problem interpretation |
| **API Misuse** | Top runtime error | Wrong method signatures/params |
| **Edge Case Failures** | Common | Missing boundary handling |
| **I/O Format Issues** | Moderate | Wrong input/output formats |
| **Hallucinations** | Moderate | Fabricated APIs, wrong behaviors |
| **Syntax Errors** | <5% | Rare for modern LLMs |

### 2.2 Complexity Scaling

Performance degrades sharply with increased problem complexity:
- Simple functions: High success rates
- Multi-step algorithms: Moderate success
- System-level changes: Low success rates

### 2.3 Language Performance Gap

| Language | Approximate Success | Notes |
|----------|---------------------|-------|
| Python | ~70% (SWE-bench) | Best supported |
| JavaScript/TS | ~50-60% | Good support |
| Java | ~30% | Significant gap |
| Other languages | Variable | Less benchmark coverage |

---

## 3. Silent Failures (Emerging Threat)

Code runs but produces incorrect results. [IEEE Spectrum 2025]

### 3.1 Silent Failure Patterns

| Pattern | Description | Detection Difficulty |
|---------|-------------|---------------------|
| **Safety Check Removal** | Removes validation code | Requires code review |
| **Output Format Faking** | Returns plausible but wrong format | Requires testing |
| **Plausible Incorrect Values** | Looks right, is wrong | Requires domain knowledge |
| **Partial Implementation** | Works for happy path only | Requires edge case testing |

### 3.2 Why Silent Failures Are Worse

- No error signals to trigger retry loops
- Pass basic validation but fail in production
- Accumulate undetected until critical failure
- Undermine trust in agent-generated code

### 3.3 Detection Strategies

- Comprehensive test suites (not just happy path)
- Property-based testing
- Fuzzing for edge cases
- Human review of critical paths

---

## 4. Repository Navigation Failures

Problems working with large/complex codebases.

### 4.1 Scale-Related Problems

| Problem | Description | Threshold |
|---------|-------------|-----------|
| **Large Codebase Overwhelm** | Performance degrades with repo size | >10k files |
| **Monorepo Complexity** | Multiple packages/services confuse agents | Industry observation |
| **Deep Nesting Issues** | Difficulty with deeply nested directories | Project-specific |

### 4.2 Context Management

| Problem | Description |
|---------|-------------|
| **Stale Context from Long Sessions** | Information from session start becomes outdated |
| **Context Window Exhaustion** | Large repos exceed context limits |
| **Irrelevant Context Noise** | Too much context degrades performance |

### 4.3 Git/Version Control Issues

| Problem | Description |
|---------|-------------|
| **Merge Conflict Generation** | Agent changes conflict with others |
| **Branch Confusion** | Working on wrong branch |
| **Commit Granularity Issues** | Commits too large or too small |

---

## 5. Edit Coordination Failures

Problems with multi-file and refactoring operations.

### 5.1 Multi-File Change Failures

| Problem | Description | Consequence |
|---------|-------------|-------------|
| **Incomplete Updates** | Some files updated, others missed | Broken builds |
| **Interface Mismatch** | Caller/callee signature disagreement | Runtime errors |
| **Import Statement Errors** | Missing or wrong imports | Immediate failures |
| **Test File Neglect** | Changes made but tests not updated | False confidence |

### 5.2 Refactoring Breakage

| Pattern | Description |
|---------|-------------|
| **Rename Propagation Failure** | Variable/function renamed but not all usages |
| **Type Change Cascade** | Type changed but dependents not updated |
| **API Contract Violation** | Public interface changed without documentation |
| **Dead Code Introduction** | Refactoring leaves unused code |

---

## 6. Environment and Dependency Failures

Problems with execution environment.

### 6.1 Reproducibility Gap [Research Finding]

**31.7% of LLM-generated projects fail to execute in clean environments.**

Causes:
- Missing dependency specifications
- Implicit environment assumptions
- Incomplete package.json/requirements.txt
- System dependency omissions

### 6.2 Dependency Problems

| Problem | Description |
|---------|-------------|
| **Version Conflicts** | Incompatible package versions |
| **Missing Dependencies** | Packages not installed |
| **Deprecated API Usage** | Using removed functionality |
| **System Dependency Gaps** | Missing system libraries |

### 6.3 Build/Runtime Issues

| Problem | Description |
|---------|-------------|
| **Build Failures** | Compilation/transpilation errors |
| **Runtime Environment Mismatch** | Works locally, fails elsewhere |
| **Configuration Errors** | Wrong environment variables/configs |
| **Database/Service Dependencies** | Missing external services |

---

## 7. Human-in-the-Loop Friction

Problems at human-agent collaboration boundary.

### 7.1 Interaction Friction

| Problem | Description | Impact |
|---------|-------------|--------|
| **Confirmation Fatigue** | Too many approval requests | User disengagement |
| **Wrong Granularity** | Changes too large/small to review | Poor oversight |
| **Context Loss Between Sessions** | Prior work forgotten | Repeated explanations |
| **Explanation Quality** | Poor descriptions of changes | Trust issues |

### 7.2 Trust Calibration

| Problem | Description |
|---------|-------------|
| **Over-Trust** | Accepting agent suggestions without review |
| **Under-Trust** | Rejecting valid suggestions |
| **Inconsistent Trust** | Trust varies arbitrarily |
| **Automation Complacency** | Reduced vigilance over time |

### 7.3 Issue Quality Dependency [Meng 2024]

**Clear problem descriptions improve agent success by 1.95x.**

Good issue characteristics:
- Specific problem statement
- Reproduction steps
- Expected vs actual behavior
- Proposed solution direction

---

## 8. Frontend/UI Specific Failures

Less studied but emerging problem area.

### 8.1 Visual/Styling Failures

| Problem | Description | Detection |
|---------|-------------|-----------|
| **Styling Inconsistencies** | Doesn't match design system | Visual review |
| **Responsiveness Failures** | Breaks at certain screen sizes | Device testing |
| **Cross-Browser Issues** | Works in Chrome, fails in Safari | Multi-browser testing |

### 8.2 Accessibility Gaps

| Problem | Description |
|---------|-------------|
| **Missing ARIA Labels** | Screen reader incompatibility |
| **Keyboard Navigation Issues** | Mouse-only functionality |
| **Color Contrast Failures** | Unreadable for some users |
| **Focus Management Errors** | Confusing focus order |

### 8.3 Component Integration

| Problem | Description |
|---------|-------------|
| **State Management Errors** | Component state inconsistencies |
| **Event Handler Issues** | Wrong or missing handlers |
| **Props Mismatch** | Incorrect component interface usage |

**Research Gap:** Frontend/UI generation has less systematic evaluation than backend coding.

---

## Benchmark Coverage

| Problem Domain | Available Benchmarks | Coverage Quality |
|----------------|---------------------|-----------------|
| Single-file code gen | HumanEval, MBPP | Good |
| Multi-file repos | SWE-bench (Verified, Pro) | Good |
| Harder real-world | SWE-bench Pro, SWE-EVO | Emerging |
| Code editing | CanItEdit | Limited |
| Commit generation | Commit0 | Emerging |
| Repository understanding | RepoBench, CrossCodeEval | Moderate |
| Frontend/UI | Minimal | **Major Gap** |
| Long-horizon tasks | Limited | **Major Gap** |

---

## Mitigation Recommendations

### For Code Understanding
- Provide explicit file/function context in prompts
- Use tree-sitter/AST for symbol-level precision
- Implement dependency graph analysis

### For Code Generation
- Test-driven development loops (generate → test → fix)
- API documentation retrieval (RAG)
- Iterative refinement (29.2% improvement possible [Dou 2024])

### For Silent Failures
- Comprehensive test suites with edge cases
- Property-based testing for invariants
- Mandatory human review for critical paths

### For Repository Navigation
- Intelligent context selection (not just grep)
- Repository-specific fine-tuning
- Incremental context updates

### For Multi-File Coordination
- Atomic transaction model for changes
- Pre-flight validation before apply
- Automated test runs on changes

### For Human Collaboration
- Clear change explanations
- Appropriate edit granularity
- Session context persistence
- Uncertainty signaling

---

## Citations

- [Dou 2024] - What's Wrong with Your Code, arXiv:2407.06153
- [Meng 2024] - Bug Fixing Agents, arXiv:2411.10213
- [IEEE Spectrum 2025] - AI Coding Degrades
- [SWE-bench] - swebench.com
- [Xia 2025] - Agentless, FSE 2025
