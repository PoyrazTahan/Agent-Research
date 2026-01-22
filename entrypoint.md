# Entrypoint - Research Loop

This document defines the standard operating procedure for agents working on this research.

---

## The Ralph Loop

When starting a research session, follow this loop:

```
1. study Claude/spec/research_outline.md
2. study Claude/TODO.md and pick the most important incomplete task
3. your task is to complete that task and validate the output quality
4. update TODO.md when done

IMPORTANT:
- update TODO.md when the task is done (mark complete, add notes)
- read existing content BEFORE writing to avoid duplication
- cite all sources with links
- follow the output formats defined in Agents.md
- save work incrementally - don't lose progress
- if you discover new problems/papers during research, add them to the backlog
- commit progress when a logical unit of work is complete
```

---

## Session Start Checklist

1. **Read the spec**
   ```
   Read Claude/spec/research_outline.md
   Read Claude/spec/sources_plan.md
   ```

2. **Check current state**
   ```
   Read Claude/TODO.md
   ```

3. **Identify next task**
   - Pick highest priority incomplete item
   - Mark it as in-progress in TODO.md

4. **Execute task**
   - Follow agent-specific guidance from `Agents.md`
   - Use appropriate tools (WebSearch, WebFetch, Read, Write)

5. **Validate output**
   - Check format matches templates
   - Verify sources are cited
   - Ensure no duplication with existing content

6. **Update state**
   - Mark task complete in TODO.md
   - Add any new discovered tasks to backlog
   - Note any blockers or issues

---

## Task Priority Order

1. **Literature collection** - Can't analyze what we haven't read
2. **Problem extraction** - Core research objective
3. **Researcher profiling** - Supports literature discovery
4. **Benchmark analysis** - Evaluation landscape
5. **Solution mapping** - Depends on problem understanding
6. **Synthesis** - Final integration, do last

---

## Quality Gates

Before marking any task complete:

### For Paper Summaries
- [ ] Has title, authors, venue, year
- [ ] Has 2-3 paragraph summary
- [ ] Lists key findings as bullets
- [ ] Explains relevance to agentic pipelines
- [ ] Includes link to paper

### For Problem Entries
- [ ] Has clear definition
- [ ] Cites source(s) where identified
- [ ] Categorized in taxonomy
- [ ] Notes if benchmarks exist

### For Researcher Profiles
- [ ] Has affiliation and links
- [ ] Lists key papers
- [ ] Describes contribution to field

---

## Handling Edge Cases

### Found something off-topic but interesting
- Note it briefly in `notes.md` (create if needed)
- Don't pursue it - stay focused on agentic pipelines

### Paper is behind paywall
- Check arxiv for preprint version
- If unavailable, note in summary that full text wasn't accessible
- Use abstract and any available information

### Conflicting information across sources
- Document both perspectives
- Note the conflict explicitly
- Prefer more recent or higher-cited sources

### Task is blocked
- Document the blocker in TODO.md
- Move to next available task
- Return to blocked task when unblocked

---

## File Naming Conventions

```
literature/papers/YYYY_author_short-title.md
literature/researchers/lastname_firstname.md
literature/benchmarks/benchmark-name.md
problems/category_specific-problem.md
solutions/approach-name.md
```

Examples:
```
literature/papers/2023_yao_react.md
literature/researchers/yao_shunyu.md
literature/benchmarks/agentbench.md
problems/planning_goal-decomposition-errors.md
solutions/reflexion-self-correction.md
```

---

## Commit Message Format

```
[research] phase: brief description

Examples:
[research] literature: add ReAct paper summary
[research] problems: create planning failures taxonomy
[research] synthesis: draft final report outline
```
