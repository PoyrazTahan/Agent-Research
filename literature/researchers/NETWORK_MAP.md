# Researcher Network Map

This document maps the collaborations and relationships between key researchers in the agentic AI space.

---

## Research Clusters

### Princeton NLP Cluster (Agent Foundations)

The Princeton NLP group under Karthik Narasimhan has produced foundational work on language agents.

```
                    Karthik Narasimhan (PI)
                           |
        +------------------+------------------+
        |                  |                  |
   Shunyu Yao        Carlos Jimenez      John Yang
   (ReAct, ToT)      (SWE-bench)        (SWE-agent)
        |                  |                  |
        +------------------+------------------+
                           |
                     Ofir Press
                   (SWE-bench/agent)
```

**Key Papers:** ReAct, Tree of Thoughts, Reflexion, SWE-bench, SWE-agent, τ-Bench, CoALA

**Industry Connection:** Narasimhan → Sierra AI (Head of Research)

---

### CMU LTI Cluster (Web Agents & Platforms)

Carnegie Mellon's Language Technologies Institute focuses on web agents and practical platforms.

```
                    Graham Neubig (PI)
                           |
        +------------------+------------------+
        |                  |                  |
    Frank F. Xu       Shuyan Zhou        Yufan Song
    (WebArena,        (WebArena)      (TheAgentCompany)
     OpenHands)            |                  |
        |                  |                  |
        +------------------+------------------+
                           |
                      Boxuan Li
                   (OpenHands, TAC)
```

**Key Papers:** WebArena, VisualWebArena, OpenHands, TheAgentCompany, Beyond Browsing

**Cross-Cluster Connection:** Frank Xu ↔ Xingyao Wang (OpenHands collaboration)

---

### Tsinghua KEG Cluster (Agent Evaluation & Models)

The Knowledge Engineering Group at Tsinghua focuses on comprehensive evaluation and foundation models.

```
                      Jie Tang (PI)
                         |
        +----------------+----------------+
        |                |                |
    Xiao Liu       Yuxiao Dong      Minlie Huang
   (AgentBench)    (Graph/Agents)   (Dialogue)
        |                |                |
        +----------------+----------------+
                         |
                  Large team (20+)
```

**Key Papers:** AgentBench, AgentTuning, CogAgent, AutoWebGLM, WebRL

**Industry Connection:** Jie Tang → Zhipu AI (Co-founder)

---

### UIUC SE Cluster (Software Engineering Agents)

The software engineering group at UIUC challenges agent complexity assumptions.

```
                    Lingming Zhang (PI)
                           |
        +------------------+------------------+
        |                  |                  |
  Chunqiu Steven Xia   Yinlin Deng       Soren Dunn
     (Agentless)       (Agentless)       (Agentless)
```

**Key Papers:** Agentless, SWE-RL, KNighter

**Industry Impact:** Agentless adopted by OpenAI, Meta, DeepSeek

---

### OpenHands/All-Hands-AI Cluster (Open-Source Platform)

Community-driven platform development spanning academia and industry.

```
        Xingyao Wang (Lead)
              |
    +---------+---------+
    |         |         |
Boxuan Li  Frank Xu  Yufan Song
    |         |         |
    +---------+---------+
              |
      188+ contributors
```

**Connection to:** CMU (Frank Xu), UIUC

---

## Cross-Institutional Collaborations

### Key Bridges

| Researcher | Institutions Connected | Key Papers |
|------------|----------------------|------------|
| Shunyu Yao | Princeton → OpenAI | ReAct, SWE-bench |
| Frank F. Xu | CMU → Microsoft AI | WebArena, OpenHands |
| Karthik Narasimhan | Princeton ↔ Sierra AI | SWE-bench, τ-Bench |
| Jie Tang | Tsinghua ↔ Zhipu AI | AgentBench, GLM models |

### Advisor-Student Network

```
PhD Advisors                    Students (selected)
-----------                     ------------------
Karthik Narasimhan (Princeton)  → Shunyu Yao (now OpenAI)
                                → Carlos Jimenez
                                → John Yang

Graham Neubig (CMU)             → Frank F. Xu (now Microsoft)
                                → Shuyan Zhou

Lingming Zhang (UIUC)           → Chunqiu Steven Xia
                                → Xingyao Wang (OpenHands)
```

---

## Research Theme Connections

### Agent Architecture
```
ReAct (Yao) → Tree of Thoughts (Yao) → CoALA (Yao/Narasimhan)
     ↓
LangChain, AutoGPT (industry adoption)
```

### Coding Agents
```
SWE-bench (Jimenez/Yang) → SWE-agent (Yang) → OpenHands (Wang)
                        ↘                   ↗
                         Agentless (Xia) challenges complexity
```

### Agent Evaluation
```
AgentBench (Liu/Tang) → WebArena (Zhou/Xu) → τ-Bench (Yao)
          ↓                    ↓                  ↓
   8 environments        Web tasks          Reliability focus
```

---

## Industry-Academic Flow

```
Academic Research                        Industry
-----------------                        --------
Princeton NLP ──────────────────────────→ OpenAI (Yao)
                                        → Sierra AI (Narasimhan)

Tsinghua KEG ───────────────────────────→ Zhipu AI (Tang)

CMU LTI ────────────────────────────────→ Microsoft AI (Xu)

UIUC SE ────────────────────────────────→ OpenAI/Meta/DeepSeek
                                          (Agentless methodology)
```

---

## Benchmark Ecosystem

```
                     General Agent Evaluation
                            |
            +---------------+---------------+
            |               |               |
       AgentBench      GAIA         TAU-bench
      (Liu/Tang)                  (Yao/Narasimhan)
            |
            |
    +-------+-------+
    |               |
Web Agents      Coding Agents
    |               |
WebArena        SWE-bench
(Zhou/Xu)    (Jimenez/Yang)
    |               |
    |          +----+----+
    |          |         |
    |     SWE-agent  Agentless
    |     (Yang)     (Xia)
    |          |         |
    +----------+---------+
               |
           OpenHands
            (Wang)
```

---

## Summary Statistics

| Metric | Count |
|--------|-------|
| Profiled researchers | 10 |
| Research clusters | 5 |
| Institutions represented | 4 (Princeton, CMU, Tsinghua, UIUC) |
| Key papers covered | 20+ |
| Cross-cluster collaborations | 8+ |
