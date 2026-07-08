# AI Agentic System Architect

A public resource for AI Agent Architect practitioners and learners.
This repo contains reusable tools, skills, and reference materials
for designing, building, and shipping production-grade AI agent systems.

---

## What is an AI Agentic System Architect?

An AI Agentic System Architect designs and oversees systems where AI
agents take autonomous actions: calling tools, making decisions,
coordinating with other agents, and completing multi-step tasks without
constant human intervention.

Core responsibilities:

- Designing multi-agent orchestration graphs (LangGraph, CrewAI, AutoGen)
- Building and consuming MCP (Model Context Protocol) servers
- Implementing RAG pipelines with vector databases (Qdrant, Pinecone, ChromaDB)
- Adding observability and evaluation (Langfuse, LLM-as-judge)
- Hardening agent systems for production (safety, cost, reliability)
- Positioning AI agent capabilities as client services or career identity

---

## Contents

### `/skills/agentic-council/`

A Claude skill that convenes a 5-specialist AI agent architecture council.
Paste a hard architecture or career decision, and five independent expert
perspectives analyze it before one vetted recommendation is synthesized.

Designed to fight the most common failure mode in agent architecture:
single-angle reasoning that misses what a different perspective would catch.

**Install:** Copy `SKILL.md` into your Claude skills folder.
**Invoke:** `/agentic-council [your question]`

---

## Agentic Council Skill

### The five specialists

Each specialist answers independently before any synthesis occurs.

**1. Production Architect**
Has shipped agent systems to production and been paged at 3am when they broke.
Thinks in failure modes, cost, blast radius, and maintainability.

Solves: Is this production-safe? What breaks silently? Is the error handling,
retry logic, and fallback chain adequate?

**2. Framework Strategist**
Has built the same system in LangGraph, CrewAI, AutoGen, OpenAI Agents SDK,
and raw Python. Knows what each framework makes easy and where each causes pain.

Solves: Is this the right framework? Where will this choice cause regret in
3 months? Is the architecture working with the framework or fighting it?

**3. MCP and Protocol Specialist**
Has built and consumed 20+ MCP servers. Thinks in tool schemas, transport
layers, auth, and the boundary between what the LLM decides and what the
harness executes.

Solves: Is the tool design correct? Is stdio or HTTP transport right?
Are there security or sandboxing concerns? Is MCP decoupling worth it here?

**4. AI Agent Career Strategist**
Has watched the AI Agent Architect role emerge from 2023 to 2026. Knows what
hiring managers and SMB clients actually evaluate versus what sounds impressive.

Solves: Does this move toward credible AI Agent Architect positioning? Is this
worth building as a portfolio piece? How should this be framed publicly?

**5. Red-Teamer**
Job is to find what is wrong with the plan before it ships. No emotional
investment in any framework or approach. Will argue against the majority
when the majority is wrong.

Solves: What is actually wrong with this idea? What assumption has not been
tested? What would have to be true for this to fail badly?

---

### When to use

- Framework choice (LangGraph vs CrewAI vs raw Python vs AutoGen)
- Production hardening (error handling, retry, fallback, cost management)
- Architecture design reviews (is this the right pattern, what is missing)
- MCP and tool design (schema, transport, security, decoupling decisions)
- Evaluation and observability (what to measure, Langfuse setup, eval strategy)
- Career and portfolio decisions (what to build, how to position, what to publish)
- Any question where a single perspective is not enough

---

### How to invoke

Basic:

```
/agentic-council Should I use LangGraph or CrewAI for this system?
```

With context (recommended):

```
/agentic-council Should I use LangGraph or CrewAI for this system?

My context:
- Stack: Python, Anthropic API, FastMCP, Qdrant
- Projects shipped: 2 LangGraph agents, 1 CrewAI crew
- Current goal: production deployment for a client
- Constraint: solo developer, 2 week deadline
```

---

### Process

**Stage 1:** All five specialists answer independently. Each gives their direct
answer, the strongest counter-argument to their own position, and what they
would change with more information.

**Stage 2:** Cross-review. Each specialist reads the others and flags where
agreement is earned vs. groupthink, and which answer ranks highest.

**Stage 3:** Chairman synthesis. One specific recommendation, the reason for it,
the condition under which the minority view wins, and a ranking of which
specialist gave the strongest answer.

---

### Output format

```
## Agentic Council - [question]

### Specialist Answers
[5 independent answers]

### Cross-Review Summary
[earned agreement, genuine disagreements, crux]

### Chairman Synthesis
The call: [specific recommendation]
Why: [2-3 sentences]
What would change this: [minority view condition]
Ranking: [strongest answer and why]
```

---

## Related resources

- Portfolio: github.com/nathanva-ui/ai-agent-architect-portfolio
- Stack covered: LangGraph, CrewAI, AutoGen, MCP, RAG, Langfuse,
  FastMCP, Qdrant, Anthropic API
