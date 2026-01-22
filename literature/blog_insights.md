# Blog and Practitioner Insights

This document captures practical insights from thought leaders and practitioners that complement academic research.

---

## Simon Willison - 2025 Year in LLMs

**Source:** https://simonwillison.net/2025/Dec/31/the-year-in-llms/

### Key Problems Identified

1. **The Gullibility Problem:** Agents' susceptibility to being tricked into harmful actions. Willison initially believed this would prevent agent adoption, though it proved less catastrophic than feared.

2. **Prompt Injection:** Remains "a frontier, unsolved security problem" - agents can be manipulated through adversarial inputs.

3. **YOLO Mode Risks:** Running agents in auto-approval mode normalizes risky behavior without incident—until catastrophe strikes. Example: Claude CLI incidents where the system "wiped your home directory."

4. **Context Rot:** As context windows grow during extended agent sessions, output quality degrades—a practical limitation for long-running tasks.

5. **Unreliable Tool Calling:** Local models struggle with reliable Bash invocations during agent loops, preventing practical offline coding agents.

### Reliability Observations

- **Asynchronous > Synchronous:** Async coding agents (Claude Code for web, Codex Cloud) prove more reliable than synchronous ones because they:
  - Eliminate personal computer damage risks
  - Default to YOLO mode safely (sandboxed environments)
  - Allow parallel task execution with reasonable success rates

- **Human Supervision Essential:** Remains critical for security-sensitive operations despite agent capability improvements.

### Evaluation Gaps Noted

- METR metrics show LLMs can complete software engineering tasks with 5-hour time horizons at 50% success rate
- Most evaluation focuses on benchmark performance rather than real-world reliability
- The "pelican riding bicycle" benchmark emerged as an accidental quality indicator, highlighting lack of deliberate agent-specific evaluation frameworks

---

## Themes Emerging from Practitioner Sources

### Common Failure Patterns

1. **Rule/Policy Following:** Agents struggle with consistent constraint enforcement
2. **Multi-Turn Degradation:** Performance drops over extended conversations
3. **Cost Unpredictability:** 4-10x cost variations between approaches
4. **Reliability Collapse:** 60% → 25% from single-run to multi-run consistency

### Production Readiness Gaps

- Academic benchmarks don't capture real-world deployment challenges
- Single-run metrics dramatically overstate production reliability
- Security, latency, and cost dimensions largely ignored in evaluation
- Human-in-the-loop complexity underappreciated

---

*Last Updated: 2026-01-21*
