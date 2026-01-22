# Research TODO Tracker

Last Updated: 2026-01-22 (Session 8)

---

## Phase 1: Setup & Planning
- [x] Create folder structure
- [x] Write research outline (`spec/research_outline.md`)
- [x] Write sources plan (`spec/sources_plan.md`)
- [x] Write terminology guide (`spec/terminology.md`)
- [x] Write agent guidance (`Agents.md`)
- [x] Write entrypoint (`entrypoint.md`)
- [x] Create this TODO tracker

---

## Phase 2: Literature Collection

### Academic Papers
- [x] Search Google Scholar: "LLM agent evaluation benchmark"
- [x] Search Google Scholar: "multi-agent LLM coordination"
- [x] Search Google Scholar: "tool use language models failures"
- [x] Search Google Scholar: "planning with large language models"
- [x] Search Google Scholar: "agentic AI reliability"
- [x] Collect initial batch of key papers (10 papers summarized)
- [x] Summarize foundational papers in `literature/papers/`
  - 2022_yao_react.md (ReAct - reasoning + acting)
  - 2023_liu_agentbench.md (AgentBench - 8 environment evaluation)
  - 2023_zhou_webarena.md (WebArena - web agent benchmark)
  - 2024_jimenez_swebench.md (SWE-bench - coding agents)
  - 2024_huang_planning-survey.md (Planning survey)
  - 2025_cemri_multiagent-failures.md (Multi-agent failure taxonomy)
  - 2025_mohammadi_evaluation-survey.md (Evaluation survey)
  - 2024_sierra_tau-bench.md (τ-Bench - real-world reliability benchmark)
  - 2025_mehta_clear-framework.md (CLEAR - enterprise evaluation framework)
  - 2025_tool-learning-survey.md (Tool learning survey)
- [ ] Continue collecting additional papers (target: 20 total)

### GitHub Sources
- [x] Review awesome-agent-papers (luo-junyu/Awesome-Agent-Papers)
- [ ] Review awesome-llm-agents
- [ ] Review awesome-ai-agents
- [ ] Document LangChain known issues
- [ ] Document AutoGPT known issues
- [ ] Document CrewAI known issues
- [x] Catalog agent benchmarks (AgentBench, WebArena, SWE-bench, τ-Bench) - documented in paper summaries

### Blogs & Thought Leaders
- [x] Review simonwillison.net for agent-related posts (documented in `literature/blog_insights.md`)
- [ ] Review aihero.dev content
- [ ] Find additional thought leaders via search
- [x] Document insights in `literature/blog_insights.md`

### Coding Agents - Research & Papers
- [x] Search: "AI pair programming evaluation" / "LLM code generation failures"
- [x] Search: "agentic coding assistants" / "autonomous software engineering"
- [x] Review SWE-bench leaderboard and top-performing approaches
- [x] Research: Devin, OpenDevin/OpenHands coding agent architectures
- [x] Research: Cursor, Windsurf, Cline - IDE-integrated coding agents
- [x] Research: Claude Code, GitHub Copilot Workspace architectures
- [x] Document coding agent failure modes (wrong file edits, test failures, context loss)
- [x] Summarize key coding agent papers in `literature/papers/`
  - 2025_xia_agentless.md (Agentless - FSE 2025 Distinguished Paper)
  - 2024_meng_bugfixing-agents.md (Bug fixing agent study - ByteDance)
  - 2024_dou_whats-wrong-code.md (LLM code generation failures taxonomy)
  - 2025_wang_openhands.md (OpenHands platform - ICLR 2025)
- [x] Create coding agents overview (`literature/coding_agents/overview.md`)

### Coding Agents - GitHub Libraries & Frameworks
- [x] Review Aider (paul-gauthier/aider) - terminal pair programming (documented in overview)
- [x] Review OpenHands/OpenDevin (All-Hands-AI/OpenHands) - autonomous coding (paper + overview)
- [x] Review SWE-agent (princeton-nlp/SWE-agent) - GitHub issue resolution (documented in overview)
- [ ] Review Mentat (AbanteAI/mentat) - code editing agent
- [ ] Review Continue (continuedev/continue) - IDE coding assistant
- [ ] Review GPT-Engineer (gpt-engineer-org/gpt-engineer) - code generation
- [ ] Review Sweep (sweepai/sweep) - PR agent
- [ ] Review Cline/Claude Dev (saoudrizwan/claude-dev) - VS Code agent
- [ ] Document architecture patterns across coding agent frameworks
- [ ] Catalog common issues from GitHub issue trackers

### Coding Agents - Benchmarks & Evaluation
- [ ] Deep-dive: SWE-bench (full, lite, verified variants)
- [ ] Research: HumanEval, MBPP for code generation
- [ ] Research: CodeContests, APPS for competitive programming
- [ ] Research: DevBench, RepoBench for repository-level tasks
- [ ] Research: CrossCodeEval for cross-file understanding
- [ ] Research: CanItEdit benchmark for code editing
- [ ] Research: Commit0 benchmark for commit generation
- [ ] Compare coding benchmarks: single-file vs repo-level vs multi-turn

### Coding Agents - Frontend & UI Specific
- [ ] Research: v0.dev, Bolt, Lovable - UI generation agents
- [ ] Research: Screenshot-to-code approaches (GPT-4V, Claude Vision)
- [ ] Research: Component generation vs full-page generation
- [ ] Research: Design-to-code pipelines (Figma → React, etc.)
- [ ] Document frontend-specific failure modes (styling, responsiveness, accessibility)
- [ ] Review browser automation agents (Playwright, Puppeteer integration)

---

## Phase 3: Problem Extraction
- [x] Create initial `problems/taxonomy.md`
- [x] Extract problems from collected papers
- [x] Categorize: planning, execution, memory, reasoning failures
- [x] Document multi-agent specific problems
- [x] Document evaluation challenges
- [x] Identify problems without existing benchmarks

### Coding Agent Specific Problems
- [x] Document code understanding failures (wrong file, wrong function, missing context)
- [x] Document code generation failures (syntax errors, logic bugs, test failures)
- [x] Document refactoring failures (breaking changes, incomplete updates)
- [x] Document repository navigation failures (large codebases, monorepos)
- [x] Document dependency/environment failures (package conflicts, version issues)
- [x] Document human-in-the-loop friction (too many confirmations, wrong granularity)
- [x] Document pair programming interaction patterns and failures
- [x] Create `problems/coding_agents.md` with coding-specific taxonomy

---

## Phase 4: Researcher Profiling
- [x] Identify top 10 researchers by paper frequency
- [x] Create profiles in `literature/researchers/`
  - yao_shunyu.md (Princeton/OpenAI - ReAct, ToT, SWE-bench)
  - narasimhan_karthik.md (Princeton/Sierra - ReAct, SWE-bench, τ-Bench)
  - zhang_lingming.md (UIUC - Agentless, SWE-RL)
  - tang_jie.md (Tsinghua/Zhipu AI - AgentBench, CogAgent)
  - xu_frank.md (CMU/Microsoft - WebArena, OpenHands)
  - jimenez_carlos.md (Princeton - SWE-bench, SWE-agent)
  - zhou_shuyan.md (CMU - WebArena)
  - wang_xingyao.md (UIUC/All-Hands - OpenHands)
  - xia_chunqiu.md (UIUC - Agentless)
  - liu_xiao.md (Tsinghua - AgentBench)
- [x] Map researcher networks/collaborations (`literature/researchers/NETWORK_MAP.md`)
- [x] Identify emerging researchers (newer to field)

---

## Phase 5: Solution Mapping
- [x] Create `solutions/approaches_overview.md`
- [x] Categorize: architectural, prompting-based, training-based, tool-based
- [x] Map solutions to specific problems (Section 6: Problem-Solution Mapping)
- [x] Identify under-explored solution directions (Section 7)

### Coding Agent Solutions
- [x] Document retrieval-augmented generation (RAG) for code context
- [x] Document AST/tree-sitter based code understanding approaches
- [x] Document test-driven agent loops (generate → test → fix cycles)
- [x] Document diff-based editing vs full-file rewrite tradeoffs
- [x] Document multi-file coordination strategies
- [x] Document IDE integration patterns (LSP, diagnostics, completions)
- [x] Document sandboxing and safe execution environments
- [x] Document human feedback integration (approve/reject/edit cycles)
- [x] Create `solutions/coding_agents.md` with coding-specific approaches

---

## Phase 6: Synthesis
- [ ] Write `synthesis/final_report.md`
- [ ] Create problem-solution matrix
- [ ] Identify research gaps
- [ ] Recommend future research directions

---

## Current Focus

**Active Task:** Phase 6 Synthesis (final_report.md) OR Phase 2 remaining items (more papers, GitHub framework reviews)

**Blockers:** None

**Notes:**
- **Phase 5 COMPLETE** - Created `solutions/coding_agents.md` with:
  - RAG for code context (embeddings, dense/sparse hybrid, graph-based retrieval)
  - AST/Tree-sitter code understanding (repo-map, symbol extraction)
  - Test-driven agent loops (iterative refinement, coverage)
  - Edit strategies (diff vs full-file vs semantic apply)
  - Multi-file coordination (atomic transactions, dependency ordering)
  - IDE integration (LSP capabilities, ACP protocol)
  - Sandboxing (E2B/Firecracker, Modal/gVisor, Docker)
  - Human feedback patterns (approval gates, trust calibration)
- Created `solutions/approaches_overview.md` with:
  - 5 architectural patterns (ReAct, Agentless, Architect/Editor, Subagent Delegation, Multi-Agent Coordination)
  - 5 prompting approaches (CoT, Self-Consistency, Reflexion, Role Specification, Structured Outputs)
  - 4 planning-specific approaches
  - Tool integration methods
  - Complete problem-solution mapping table
  - 7 under-explored research directions
- **Phase 4 COMPLETE** - Created 10 researcher profiles and network map showing 4 research clusters
- **Phase 3 COMPLETE** - Created comprehensive problem taxonomy with 8 categories and 50+ failure modes
- Prioritize 2023-2025 papers for relevance
- Focus on papers with reproducible code/benchmarks
- Track which problems are well-studied vs. under-explored
- **14 papers now summarized** - strong foundation on benchmarks, failure modes, and coding agents
- Key reliability finding: 60% single-run → 25% 8-run consistency (τ-Bench, CLEAR)
- Tool learning survey provides comprehensive taxonomy of tool-use approaches
- Practitioner insights documented from Simon Willison's 2025 LLM review
- **Coding agents research MAJOR PROGRESS:**
  - Agentless (FSE 2025 Distinguished Paper) challenges need for complex agents
  - SWE-bench Verified top scores: 79.2% (Claude Opus 4.5), 77.4% (Gemini 3 Pro)
  - SWE-bench Pro much harder: 45.8% SOTA vs 70%+ on Verified
  - Bug taxonomy: Functional bugs (40%+) dominate, syntax bugs rare (<5%)
  - Issue quality impacts agent success by 1.95x
  - Silent failures emerging: code runs but produces wrong results
  - 31.7% reproducibility failure rate for generated projects
- Created comprehensive `literature/coding_agents/overview.md` with landscape analysis

---

## Completed Items Log

| Date | Task | Output |
|------|------|--------|
| 2026-01-21 | Setup spec folder | `spec/*.md` |
| 2026-01-21 | Create folder structure | `Claude/*` |
| 2026-01-21 | Literature search: agent benchmarks | Found key papers via WebSearch |
| 2026-01-21 | Literature search: multi-agent coordination | Found failure taxonomy paper |
| 2026-01-21 | Literature search: planning limitations | Found planning survey |
| 2026-01-21 | Write 7 paper summaries | `literature/papers/*.md` |
| 2026-01-21 | Search: tool use failures | Found tool learning survey, UltraTool |
| 2026-01-21 | Search: agentic AI reliability | Found τ-Bench, CLEAR framework |
| 2026-01-21 | Write 3 more paper summaries | τ-Bench, CLEAR, tool-learning survey |
| 2026-01-21 | Review awesome-agent-papers | Cataloged key failure/evaluation papers |
| 2026-01-21 | Review simonwillison.net | Created `literature/blog_insights.md` |
| 2026-01-21 | Coding agent research: papers | Agentless, Bug fixing agents, What's Wrong, OpenHands |
| 2026-01-21 | Coding agent research: architectures | Cursor, Claude Code, Aider, SWE-agent |
| 2026-01-21 | SWE-bench leaderboard analysis | Top agents 79% Verified, 45% Pro |
| 2026-01-21 | Create coding agents overview | `literature/coding_agents/overview.md` |
| 2026-01-21 | Create problem taxonomy | `problems/taxonomy.md` - 8 categories, 50+ failure modes |
| 2026-01-21 | Create coding agent problems | `problems/coding_agents.md` - detailed coding failures |
| 2026-01-21 | Researcher profiling: identify top 10 | Yao, Narasimhan, Zhang, Tang, Xu, Jimenez, Zhou, Wang, Xia, Liu |
| 2026-01-21 | Create researcher profiles | `literature/researchers/*.md` - 10 profiles |
| 2026-01-21 | Map researcher networks | `literature/researchers/NETWORK_MAP.md` - 4 clusters, collaborations |
| 2026-01-22 | Create solution approaches overview | `solutions/approaches_overview.md` - 5 architectural, 5 prompting, problem-solution mapping |
| 2026-01-22 | Create coding agent solutions | `solutions/coding_agents.md` - RAG, AST, test loops, edit strategies, LSP, sandboxing, human feedback |
