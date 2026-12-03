# GEO Agent Crew

> A multi-agent system that turns one brand and one buyer question into a prioritised GEO action plan — specialist agents research AI visibility, technical readiness and content gaps, then a writer agent drafts the plan for human approval.

**Status:** This README is the design. Code is added as each roadmap item works.

---

## The problem

Answering "why doesn't ChatGPT recommend us, and what should we fix first?" takes three different investigations: are we mentioned at all, can AI crawlers read our page, and what do the cited competitor pages have that we don't. Done by hand, that's a day of work per question, and the findings rarely end up in one plan.

## My approach

A planner coordinates four specialist agents. Each specialist uses one of my own tools rather than asking an LLM to guess:

| Agent | Job | Tool it calls |
|---|---|---|
| **Planner** | Splits the request into tasks, decides what to run, merges results | — |
| **Visibility agent** | Is the brand mentioned or cited for this question, and by which engines? | [ai-visibility-tracker](https://github.com/NishantK11/ai-visibility-tracker) |
| **Technical agent** | Can AI crawlers reach and read the page? | [geo-readiness-auditor](https://github.com/NishantK11/geo-readiness-auditor) |
| **Content agent** | What do the cited pages cover that ours doesn't? | [ai-citation-gap-analyzer](https://github.com/NishantK11/ai-citation-gap-analyzer) |
| **Writer agent** | Turns the findings into a prioritised plan | — |

A **human approval step** sits before the plan is final: the draft is shown for approval or comments, and the writer revises if asked.

## Why multi-agent, and not one agent with tools?

One agent with three tools could do a basic version. I split it because:

- **Smaller, focused context per agent.** Each specialist only sees its own tool output and instructions, so prompts stay short and easier to debug.
- **Parallel research.** The three research agents don't depend on each other, so they run at the same time.
- **Testable parts.** Each agent can be evaluated on its own with my [agent-eval-suite](https://github.com/NishantK11/agent-eval-suite), so a failure can be traced to one step.
- **Clear hand-offs.** Each agent returns a fixed schema (Pydantic), so the writer works from structured findings, not free text.

The trade-off is more moving parts and more LLM calls, so the crew has strict limits (below).

## How it will work

```mermaid
flowchart TD
    U[Brand + buyer question + page URL] --> P[Planner agent]
    P --> V[Visibility agent<br/>ai-visibility-tracker]
    P --> T[Technical agent<br/>geo-readiness-auditor]
    P --> C[Content agent<br/>ai-citation-gap-analyzer]
    V & T & C --> W[Writer agent<br/>prioritised plan]
    W --> H{Human approval}
    H -->|approve| F[Final plan<br/>Markdown / Google Doc]
    H -->|comments| W
```

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Graph-based orchestration (LangGraph) | Explicit steps, parallel branches, a pause for human approval, and state that can be inspected | More setup than a single prompt loop |
| Specialists call real tools, not the LLM's memory | Findings come from data, not guesses | Depends on the three tools being built first |
| Fixed output schema per agent | Reliable hand-offs, easy to test | Less free-form output |
| Limits on steps, tokens and cost per run | Multi-agent runs can loop and burn money | Some runs stop early with a partial plan |
| Human approval before the final plan | Plans go to clients; a person signs off | Slower |

## Tech stack (planned)

Python 3.11 · LangGraph · Pydantic · OpenAI/Claude/Gemini API · the three tools above as Python packages or local APIs

## Planned structure

```
geo-agent-crew/
├── crew/
│   ├── graph.py          # planner, branches, approval step
│   ├── state.py          # shared state + schemas
│   ├── agents/
│   │   ├── planner.py
│   │   ├── visibility.py
│   │   ├── technical.py
│   │   ├── content.py
│   │   └── writer.py
│   └── limits.py         # step, token and cost limits
├── examples/sample_request.yaml
└── tests/
```

## Roadmap

- [ ] Shared state and output schemas for each agent
- [ ] Planner + writer with stubbed specialists
- [ ] Technical agent connected to geo-readiness-auditor
- [ ] Visibility agent connected to ai-visibility-tracker
- [ ] Content agent connected to ai-citation-gap-analyzer
- [ ] Parallel research branches
- [ ] Human approval step
- [ ] Step, token and cost limits
- [ ] Per-agent tests in agent-eval-suite

## Author

Nishant — SEO / GEO & AI Search Strategist, building AI agents and automations.

## License

MIT — see [LICENSE](LICENSE).
