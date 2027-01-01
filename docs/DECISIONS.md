# Decisions and discussion so far

What was discussed before this repository existed, so that work can continue here without repeating
it. Last updated 1 January 2027.

Read this first, then [ARCHITECTURE.md](ARCHITECTURE.md). Evidence is in [RESEARCH.md](RESEARCH.md).

## How the idea developed

1. **Quro**, an earlier customer support agent, was reviewed. It searches documents with keyword and
   vector search, and runs a LangGraph agent.
2. The first idea was to turn Quro into a reusable RAG foundation that handles 1M to 10M documents.
3. It grew into a full **AI harness** for company knowledge and operations, with RAG as one part.
   Memory, tools, MCP client and servers, AI evals and LLMOps are all required parts.
4. The harness should not be built around one invented company. It should be a **foundation that any
   company can use**, in the way companies use Clay or GoHighLevel.
5. That platform is **Aquarius**, in its own repository.

## Settled by the owner

| Decision | Detail |
|---|---|
| A full AI harness | RAG is one module, not the product |
| For businesses in general | Not limited to one industry |
| A foundation companies configure | Not a demo of one invented company |
| Serves employees and customers | Others may follow |
| Must include | Memory, tools, MCP client and servers, evals, LLMOps, reranking, permissions, model fallback, careful caching |
| Scale goal | Correct answers at 1M documents. 10M as a later design |
| Explain the choices | For each one: the problem, why this approach, and how it differs from before |

## Discussed: one kind of business first, or all of them?

The advice was to build a general foundation but launch for one kind of business. **The owner chose a
general platform.** The architecture follows that choice. The reasons for the advice are kept here,
because they are risks to manage:

| Risk of being general | How the design answers it |
|---|---|
| Too many possible customers. [Clay's early years](https://review.firstround.com/clays-path-to-product-market-fit/) are an example | Templates give each kind of business a clear starting point |
| "General" is claimed but never tested | Three unlike businesses are set up with no code change, checked in CI |
| Many shallow features | Few core ideas, each finished and measured before the next |
| Hard to explain | The demo shows one complete job from start to finish, then the same job in a different business |
| Hundreds of app connections needed | MCP and webhooks first, and only a few connectors of our own |

Choosing a general platform does not prevent a first real customer. The first company willing to
use it will teach more than any test business.

## Proposed, waiting for agreement

Each has a recommendation in the architecture.

| # | Choice | Proposed | Section |
|---|---|---|---|
| 1 | Setup stored as versioned data ("blueprint") | Yes | [4.3](ARCHITECTURE.md#43-the-blueprint) |
| 2 | Few built-in ideas, plus record types each company defines | Yes | [4.2](ARCHITECTURE.md#42-what-is-common-to-every-business) |
| 3 | One codebase with clear modules, not microservices | Yes | [3](ARCHITECTURE.md#3-system-overview) |
| 4 | One Postgres for data, search and jobs | Yes | [17](ARCHITECTURE.md#17-technology-and-code-layout) |
| 5 | Small companies share storage, large ones get their own section | Yes | [6.2](ARCHITECTURE.md#62-storage-that-suits-many-companies) |
| 6 | Outgoing actions need approval by default | Yes | [8.2](ARCHITECTURE.md#82-kinds-of-tool) |
| 7 | Cache of whole answers is off | Yes | [12](ARCHITECTURE.md#12-models-cost-and-caching) |

## Open questions

### For the owner

1. **First users.** Is there a real company that would try an early version?
2. **Which job comes first** in the demo? Suggested: answer an enquiry, follow up, take a request,
   and get approval. Nearly every business does this.
3. **Hosted service, open source, or both?** This affects the licence. Nothing is licensed yet, so
   others have no right to reuse the code until a licence is added.
4. **Spending limit** for model calls and embeddings before Phase 1, and for a large test machine
   before Phase 9.
5. **Which apps first?** Suggested: one for email, one calendar and one for documents.
6. **Public or private repository** while it is being built?

### Technical, to settle by testing

| Question | Options | Settled in |
|---|---|---|
| Keyword search | `pg_textsearch` or ParadeDB | Phase 2 |
| Where Postgres runs, given custom extensions | Own server, or a host that supports them | Phase 0 |
| Sign-in provider | Hosted or self-hosted | Phase 0 |
| Agent framework | LangGraph or our own loop | Phase 1 |
| Workflow engine | Our own, DBOS or Temporal | Phase 4 |
| App logins | Our own or Nango | Phase 5 |
| Permission engine | Postgres rules, Cedar or OpenFGA | When rules outgrow Postgres |
| Size at which a company gets its own section | Measure | Phase 2 and 9 |

## Considered and not chosen

| Idea | Why not |
|---|---|
| Extend Quro | One company's shape is built into its data and permissions. A new base is cleaner |
| One support agent only | Too narrow for the goal |
| A RAG library only | Useful, but it is one module of a harness |
| Separate code for each company | Cannot grow, and every fix is repeated |
| A model that writes code for each company | Cannot be reviewed or kept safe at this stage |
| Microservices from the start | More failure and no benefit yet |
| A separate vector database | Permissions and data would be kept in two places |
| GraphRAG, fine-tuning, groups of agents | No evidence yet that they are worth the cost here |
| A visual workflow canvas | Large effort. Forms and plain words come first |

## What comes from earlier projects

| From | Bring | Change |
|---|---|---|
| **Quro** | Keyword and vector search merged by rank, reranking, a LangGraph agent, an input check, a knowledge dashboard | BM25 that does not need every word to match. Chunks sized in tokens. Rerank 100 to 200, not 20. No loose answer cache. Companies and permissions from the first day |
| **Genesis** (Vow's engine) | Data-only blueprints, approval of an exact version, "look for what exists first", memory with history, MCP in two directions, pausing a changed service | Rebuilt in Python for many companies, with workflows, records and evals. Ideas are reused, not code |

## Working rules

Carried over from Quro. They apply here if the owner agrees:

- One step at a time. Stop after each and wait for approval.
- Keep a progress file, updated after each step.
- Ask before architectural decisions that are not written down.
- Production-grade patterns, and the simplest one that works.
- Python: types on every function, Pydantic for data shapes, async, no bare `except`, packages
  through `uv`. TypeScript: strict, no `any`.
- Comments only when the reason is not obvious.

## Next step

Discuss the open questions, change the architecture where needed, and agree on it. Then split Phase 0
into steps. **No code is written before that.**
