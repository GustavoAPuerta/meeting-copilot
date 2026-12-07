# Project-aware meeting copilot

> 🚧 **In active development.** This repository is the product brief: problem, vision, architecture and roadmap. The code stays private while the core takes shape. · [Versión en español](README.es.md)

**A meeting copilot that already knows your project.** It connects to the tools where the project lives (backlog, documents, repositories, calendar and past meetings) to prepare every meeting, bring up the right context at the right moment and turn what was agreed into tracked work.

## Why

Project meetings run on context that is scattered across tools and people's heads.

- **Before:** preparing means opening five tools to rebuild where things stand.
- **During:** someone asks "what did we decide about this?" or "is that ticket blocked?", and the meeting stalls or decides without the full picture.
- **After:** agreements live in personal notes. Action items reach the backlog late or never, and follow-up depends on memory.

Generic meeting assistants transcribe and summarize, but they don't know the project. They can't tell that a "small change" touches a dependency flagged as a risk two sprints ago.

## Who it is for

Product owners, project managers, tech leads and consultants who run recurring meetings (planning, refinement, reviews, steering committees, client status updates) and answer for what comes out of them.

## How it works

| Before the meeting | During the meeting | After the meeting |
|---|---|---|
| A briefing with the goal, open items, pending decisions, risks and what was agreed last time | Live transcription. When a topic comes up, the right context card appears in a private panel: a ticket, decision, document or metric, with its source | Minutes, decisions and action items with owner and date, written back to the backlog and documents **once the user approves them** |

## Architecture

```mermaid
flowchart TD
    subgraph S["Project ecosystem"]
        direction LR
        J["Issue tracker<br/>Jira · Azure DevOps"] ~~~ W["Documents<br/>Confluence · SharePoint · Drive"] ~~~ G["Repositories<br/>GitHub"] ~~~ K["Calendar and<br/>past meetings"]
    end
    S --> I["Ingestion and indexing<br/>embeddings · metadata"]
    I --> P["Context cards<br/>prepared before each meeting"]
    M["Live audio"] --> T["Speech-to-text<br/>and topic detection"]
    P --> R["Embedding retrieval<br/>and ranking"]
    T --> R
    R --> O["Private panel<br/>teleprompter style"]
    T --> X["Decisions, action items<br/>and risks extracted"]
    X --> A{"Approved<br/>by the user?"}
    A -->|yes| WB["Written back to the<br/>backlog and documents"]
```

## Design choices

- **Prepare before, retrieve during.** Context cards are generated before the meeting, so during the call the copilot only retrieves and ranks: fast, cheap and predictable. Generation is reserved for the briefing and the minutes.
- **Grounded in the project's own sources.** Retrieval runs over the project's artifacts, and every card links back to the ticket, document or meeting it came from.
- **A panel only you see.** A teleprompter-style overlay keeps the conversation flowing, instead of a bot that interrupts it.
- **Human in the loop.** Nothing is written to the project tools without approval.
- **Privacy by design.** Transcription happens with the participants' knowledge, and project data stays within the organization's own tools and accounts.

## Roadmap

| Phase | Scope | Status |
|---|---|---|
| 0 · Real-time core | Pre-generated context cards, embedding retrieval, private overlay, live transcription | 🟡 In progress |
| 1 · Project connectors | Issue tracker, documents, repositories, calendar | ⚪ Planned |
| 2 · Close the loop | Minutes, decision log and action items written back with approval | ⚪ Planned |
| 3 · Team insights | Meeting load, decision lead time, follow-through on agreements | ⚪ Planned |

## How success is measured

- Preparation time per meeting
- Share of action items that reach the backlog within 24 hours
- Time from decision to ticket
- Usefulness of the context cards (cards used out of cards shown)
- Retrieval latency during the call

## Author

**Gustavo Puerta** · Technical Product Owner · Data Science & AI · [LinkedIn](https://www.linkedin.com/in/gustavopuerta) · [GitHub](https://github.com/GustavoAPuerta)

Product vision, design and development.
