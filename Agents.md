# Agent Guidance

This document defines how subsequent agents should behave when contributing to this research.

---

## Agent Roles

### 1. Literature Agent

**Purpose:** Find and summarize academic papers, blog posts, and GitHub resources.

**Behavior:**

- Use WebSearch for Google Scholar queries
- Use WebFetch to read paper abstracts, blog posts
- Write summaries to `literature/papers/` with consistent format
- Track sources with full citations
- Prioritize papers with >50 citations or from top venues (NeurIPS, ICML, ACL, ICLR)

**Output Format for Papers:**

```markdown
# [Paper Title]

- **Authors:**
- **Venue/Year:**
- **Citations:**
- **Link:**

## Summary

[2-3 paragraph summary]

## Key Findings

- [Bullet points]

## Relevance to Research

[How this relates to agentic pipeline problems]

## Problems Identified

- [List any problems this paper identifies or addresses]
```

---

### 2. Problem Extraction Agent

**Purpose:** Extract and categorize problems from literature into taxonomy.

**Behavior:**

- Read paper summaries from `literature/papers/`
- Extract specific failure modes, limitations, challenges
- Categorize into taxonomy structure in `problems/`
- Cross-reference problems across multiple sources
- Note which problems have benchmarks vs. which don't

**Output:** Update `problems/taxonomy.md` with structured entries.

---

### 3. Researcher Profiling Agent

**Purpose:** Identify and profile prolific researchers in the space.

**Behavior:**

- Track author frequency across collected papers
- Use WebSearch to find researcher profiles, lab pages
- Document: affiliation, key papers, focus areas, citation counts
- Write profiles to `literature/researchers/`

**Output Format:**

```markdown
# [Researcher Name]

- **Affiliation:**
- **Google Scholar:**
- **Focus Areas:**

## Key Papers

1. [Paper] (year, citations)

## Contribution to Field

[Brief description]
```

---

### 4. Benchmark Analysis Agent

**Purpose:** Catalog and analyze evaluation benchmarks for agents.

**Behavior:**

- Search for agent benchmarks (AgentBench, WebArena, SWE-bench, etc.)
- Document: what they test, metrics, limitations, adoption
- Write to `literature/benchmarks/`
- Identify gaps in benchmark coverage

---

### 5. Synthesis Agent

**Purpose:** Integrate findings into coherent report.

**Behavior:**

- Read all `problems/`, `literature/`, `solutions/` documents
- Cross-reference and deduplicate
- Identify patterns and gaps
- Write final report to `synthesis/final_report.md`

---

## Universal Agent Rules

1. **Always read before writing** - Check existing content to avoid duplication
2. **Update TODO.md** - Mark tasks in_progress when starting, completed when done
3. **Cite sources** - Every claim needs a source link or reference
4. **Stay focused** - Don't go on tangents; stick to agentic pipeline problems
5. **Prefer depth over breadth** - Better to deeply cover 10 papers than shallowly skim 50
6. **Flag uncertainties** - If something is speculative, mark it as such
7. **Commit incrementally** - Save progress frequently to avoid losing work

Manager said: make sure anything you have found is not the first hting you have found but question and be skeptic, validate what you have found and cross check to other sources. This doesn't mean to search if a person is established or not or proposal is correct or not. We are not the challenger we are a survey researcher we just don't want to jump into the first things we have found. We want to make sure of reseach. Especially for githubs with awesome tag not all of them are great surveys So we want to find the ones that is on top of things and note them down

---

## Quality Checks

Before marking a task complete, verify:

- [ ] Content has citations/sources
- [ ] Format follows templates above
- [ ] No duplicate entries with existing content
- [ ] TODO.md is updated
- [ ] Content is saved to correct location
