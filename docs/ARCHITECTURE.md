# Aquarius architecture

**Status: proposed on 1 January 2027. Nothing is built yet.** This is the starting point for
discussion, not a record of what exists. Choices that still need the owner's agreement are marked
**[open]** and listed in [DECISIONS.md](DECISIONS.md#open-questions). The evidence behind the
technical choices is in [RESEARCH.md](RESEARCH.md).

## Contents

1. [What Aquarius is](#1-what-aquarius-is)
2. [Principles](#2-principles)
3. [System overview](#3-system-overview)
4. [How one platform fits any business](#4-how-one-platform-fits-any-business)
5. [Companies, people and permissions](#5-companies-people-and-permissions)
6. [Knowledge (RAG)](#6-knowledge-rag)
7. [Agents](#7-agents)
8. [Tools, actions and approvals](#8-tools-actions-and-approvals)
9. [Workflows](#9-workflows)
10. [Connections and MCP](#10-connections-and-mcp)
11. [Memory](#11-memory)
12. [Models, cost and caching](#12-models-cost-and-caching)
13. [Evals](#13-evals)
14. [LLMOps](#14-llmops)
15. [Security](#15-security)
16. [Data model](#16-data-model)
17. [Technology and code layout](#17-technology-and-code-layout)
18. [Scale and failure](#18-scale-and-failure)
19. [Build order](#19-build-order)

---

## 1. What Aquarius is

Aquarius is a platform any company can sign up to, connect to its knowledge and tools, and use to
run AI agents and automated workflows across the business.

It is an **AI harness**: everything around the model that makes it useful and safe. That means
knowledge, memory, tools, MCP connections, permissions, approvals, evals and operations. The model
itself is replaceable.

Two comparisons explain the product shape. Clay and GoHighLevel are single platforms that many
companies configure for themselves. Aquarius has the same shape, with agents at the centre.

### What a company does with it

1. Signs up and describes its business.
2. Connects its documents and apps.
3. Gets a proposed setup: agents, workflows, permissions. It changes and approves that setup.
4. Tests it against example questions and tasks.
5. Publishes it. Employees, customers and other AI apps start using it.
6. Watches results, approves sensitive actions, and improves the setup.

### Who uses it

| User | What they do |
|---|---|
| **Company admin** | Sets up the company, connects apps, publishes changes, sees cost and quality |
| **Employee** | Asks questions, runs tasks, approves actions within their role |
| **Customer of the company** | Asks questions and makes requests through chat, email or a website |
| **Other AI apps** | Use the company's knowledge and actions through MCP or the API |
| **Platform operator** | Runs Aquarius. Cannot read company content by default |

### What it is not, for now

- Not a replacement for a company's CRM, accounting or HR system. It connects to them.
- Not a marketplace, a drag-and-drop workflow canvas, or a model trainer.
- Not for decisions that must not be automated, such as medical or legal judgement.

---

## 2. Principles

1. **A company is data, never code.** Adding a company or a new kind of business needs no code
   change and no deployment. Industry words do not appear in the core.
2. **The model proposes, code decides.** A model never grants access, approves an action or sets a
   limit. Ordinary code does, using facts the model cannot change.
3. **Company separation is enforced in the database**, not only in application code.
4. **Text from outside is information, never instruction.** This covers documents, emails, tool
   results and MCP tool descriptions.
5. **Every change can be undone.** Settings are versioned, tested before publishing, and can be
   rolled back.
6. **Measure, then keep.** A technique stays only if it beats the previous score by more than the
   normal variation between runs, at an acceptable cost and delay.
7. **Simplest thing that works.** One database and one codebase until a measurement says otherwise.

---

## 3. System overview

```mermaid
flowchart TB
  subgraph channels[Channels]
    web[Workspace app]
    widget[Website chat]
    email[Email]
    api[API]
    mcpin[MCP servers]
  end

  subgraph core[Aquarius core]
    gate[Identity and request context]
    setup[Setup: blueprints and versions]
    wf[Workflow engine]
    agent[Agent runtime]
    know[Knowledge]
    mem[Memory]
    tools[Tool gateway]
    appr[Approvals]
    model[Model gateway]
  end

  subgraph ops[Operations]
    trace[Traces and cost]
    evals[Evals]
    audit[Audit log]
  end

  db[(Postgres: data, search, jobs)]
  files[(File storage)]
  ext[Company apps and outside MCP servers]
  llm[Model providers]

  channels --> gate
  gate --> agent
  gate --> wf
  gate --> setup
  wf --> agent
  wf --> tools
  agent --> know
  agent --> mem
  agent --> tools
  agent --> model
  tools --> appr
  tools --> ext
  model --> llm
  core --> db
  know --> files
  core --> ops
```

There are three groups of work, in one codebase:

| Part | Job | Runs as |
|---|---|---|
| **Control** | Companies, people, settings, versions, billing limits | API service |
| **Run** | Conversations, agents, workflows, tools, approvals | API service and workers |
| **Improve** | Traces, evals, feedback, releases | Workers and the workspace app |

**Why one codebase and not microservices:** the parts share the same permissions and the same
transactions. Splitting them now adds network failures and no benefit. Each part is a module with a
clear interface, so one can be split out later if load requires it. Slow work already runs in
separate worker processes.

### One request, start to finish

```mermaid
sequenceDiagram
  actor U as Person
  participant G as Identity
  participant A as Agent
  participant K as Knowledge
  participant T as Tool gateway
  participant P as Approver
  participant X as Company app

  U->>G: "Can I get a refund on order 1042?"
  G->>G: Which company? Who is asking? What may they see?
  G->>A: Request with verified identity
  A->>K: Search the refund policy
  K-->>A: Allowed passages, with sources
  A->>T: Look up order 1042
  T->>T: Check permission, company rules, limits
  T->>X: Read order
  X-->>T: Order details
  T-->>A: Checked result
  A->>T: Propose refund
  T->>T: Company rule: needs approval
  T->>P: Show the exact action
  A-->>U: "I've asked for approval. I'll update you here."
  P->>T: Approve
  T->>T: Check everything again
  T->>X: Refund, once
  T-->>U: Confirmation
```

---

## 4. How one platform fits any business

This is the most important part of the design. Everything else is a well-understood component.

### 4.1 Four layers

| Layer | What it holds | Who changes it | Example |
|---|---|---|---|
| **Core** | Code for agents, knowledge, tools, workflows, permissions | Aquarius developers | The approval system |
| **Connector** | Code or an MCP address for one outside app | Aquarius developers, or a company adding an MCP server | A calendar |
| **Template** | A starting setup for a common need. Data only | Aquarius, later partners | "Answer and book enquiries" |
| **Blueprint** | One company's own setup. Data only | The company | That company's agents, rules and wording |

A template is **a starting point that is copied**, not a parent that keeps controlling the company.
When a template improves, the company is offered the change and decides.

### 4.2 What is common to every business

Businesses look different but share a small set of ideas. Only these are built into the core:

| Built in | Meaning |
|---|---|
| **Person** | A member of the company |
| **Contact** | Someone the company deals with: customer, supplier, applicant |
| **Conversation** | Messages with a person or contact, on any channel |
| **Task** | Something to be done, with an owner and a state. Covers tickets, requests and follow-ups |
| **Document** | A piece of knowledge, with an audience |
| **Action** | Something done in the real world, with permission and a record |

Everything else is defined by the company as a **record type**: an order, a booking, a property, a
candidate. A record type has a name, typed fields, states, and rules for who can see it.

```yaml
record_types:
  - key: booking
    label: Booking
    fields:
      starts_at: { type: datetime, required: true }
      party_size: { type: integer, min: 1 }
      contact: { type: link, to: contact }
    states: [requested, confirmed, cancelled, completed]
    visible_to: [staff, own_contact]
    source: { connection: calendar, mode: external }
```

- Records are stored as JSON, checked against the company's definition on every write.
- `mode: external` means another app holds the truth. Aquarius keeps a link and a short-lived
  copy, and reads the app again before acting. `mode: native` means Aquarius holds the record.
- From one definition, Aquarius creates the agent's tools (`find_booking`, `create_booking`), the
  form, the table view and the permission checks. Nothing is written by hand for each business.

**Options considered:** a database table per type per company gives fast queries, but thousands of
changing tables are hard to migrate. One table with a row per field is flexible and slow to query.
JSON with a checked definition is the middle way. Its weakness is reporting across large numbers of
records; fields that are searched often get their own index.

### 4.3 The blueprint

A blueprint is the full description of how Aquarius runs for one company.

```yaml
schema: aquarius.blueprint/1
company:
  language: en
  timezone: Europe/London
  voice: "Friendly and brief. Never promise a delivery date."

roles:
  - { key: staff, can: [knowledge.read.internal, task.manage] }
  - { key: manager, inherits: staff, can: [action.approve] }

knowledge:
  - { source: website, audience: public }
  - { source: staff_drive, audience: staff }

agents:
  - key: front_desk
    purpose: "Answer contacts and take requests."
    serves: [contact]
    knowledge: [public]
    tools: [find_booking, create_booking, create_task, hand_over]
    model_tier: fast
  - key: staff_helper
    purpose: "Answer staff questions from internal knowledge."
    serves: [staff]
    knowledge: [public, staff]
    tools: [find_booking, create_task]
    model_tier: balanced

policies:
  - { action: create_booking, when: "party_size <= 8", then: allow }
  - { action: create_booking, otherwise: needs_approval, by: manager }

workflows:
  - key: follow_up
    when: { event: task.waiting, for: 2d }
    steps:
      - { agent: front_desk, do: "Draft a short follow-up message." }
      - { approve: staff }
      - { tool: send_message }

limits:
  monthly_spend: 50.00
  actions_per_hour: 100

evals:
  - { ask: "Are you open on Sundays?", expect_source: website }
  - { ask: "What is the staff discount?", as: contact, expect: declines }
```

This example shows the shape. The final format is fixed in Phase 1 and checked by a schema.

**Rules for a blueprint**

- It is data. It cannot contain code, and its conditions use a small safe expression language with
  no loops, network or file access.
- It never contains secrets. It names a connection, and the secret stays in the vault.
- Every published version is fixed and has a fingerprint (hash).
- Every conversation and workflow run records the version it used. A run that has started finishes
  on that version, while permissions and limits are always checked against current values.

### 4.4 Life of a change

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Checked: shape, permissions and references are valid
  Checked --> Tested: evals pass
  Tested --> Approved: an admin approves this exact version
  Approved --> Live: all new work uses it
  Live --> Replaced: a newer version goes live
  Replaced --> Live: roll back
  Checked --> Draft: problem found
  Tested --> Draft: problem found
```

Changing anything after approval creates a new version, which needs its own approval.

### 4.5 The setup assistant

Most owners will not write a blueprint. An assistant interviews the admin, reads the documents they
provide, and **proposes** a blueprint in plain words.

- It starts from what the company already has. It suggests nothing when nothing is needed.
- It prefers an ordinary rule or workflow to an agent, and an existing agent to a new one.
- It can only choose from listed tools, connections and permissions. It cannot invent one.
- It explains each choice, and shows access and spending clearly.
- A person approves. The assistant never publishes.

The approach comes from Genesis, the engine behind the owner's earlier Vow project, where a model
drafts a limited data-only blueprint and a person approves the exact version.

### 4.6 How we prove it is general

"Works for any business" is easy to claim. These checks make it testable, and they run in CI:

1. **Three unlike businesses.** For example: one that takes bookings, one that sells products, one
   that sells projects or services. Each is set up from data only.
2. **No code changes.** Adding the third business changes no file in the core.
3. **No industry words in the core.** A test searches for them and fails if it finds one.
4. **Same attack tests for each.** Every business passes the same permission and safety tests.

These are test fixtures, like sample data in any test suite. They are not the product and not its
story.

---

## 5. Companies, people and permissions

### 5.1 Who is acting

Every request carries a verified identity. The model never supplies it.

| Kind | How it is proved |
|---|---|
| Member | Sign-in, with membership of that company |
| Contact, known | Signed token from the company's own website or app, or a one-time code |
| Contact, unknown | A limited session: public knowledge only, until they prove who they are |
| Agent | Its own identity, always acting for someone or for a named workflow |
| Outside app | OAuth token issued by Aquarius for one company, with limited scopes |
| Platform operator | Separate sign-in. Access to company content needs a reason, ends by itself, and is logged |

### 5.2 What they may do

What an agent can do is the **overlap** of four things:

```
allowed = what this agent may do
        ∩ what the person it acts for may do
        ∩ what the company's rules allow
        ∩ what the connected app's login allows
```

So a powerful agent cannot be used to get around a person's limits, and a manager gains nothing
extra from a limited agent. A scheduled workflow with no person acts as a named service identity,
with its own short list of permissions.

**[open]** Permissions start as roles, plus an audience on each document and record, in Postgres.
[Cedar](https://docs.cedarpolicy.com/) (rules written as policies) and
[OpenFGA](https://openfga.dev/docs) (permissions through relationships) are the alternatives if
company rules outgrow that.

### 5.3 Keeping companies apart

- Every company row carries `tenant_id`, and Postgres Row Level Security checks it.
- The application connects as a role that does not own the tables and cannot bypass these rules.
- The company is set at the start of each transaction and cleared at its end, so a reused
  connection never carries over the last company. No company set means no rows.
- The same separation covers files, search, caches, memory, queues, traces and eval data. Those are
  the places it is usually forgotten.
- Background jobs carry their company and set it again before doing anything.

### 5.4 Shared and dedicated storage

Most companies share tables. A large one gets its own section of them.

| | Shared | Dedicated section | Own database, later |
|---|---|---|---|
| For | Small and medium companies | Large knowledge bases | Contract or legal need |
| Separation | Row rules | Row rules and its own partition | Separate database |
| Cost | Lowest | Medium | Highest |

Moving between the first two is a background job that the company does not notice.

### 5.5 Life of a company

`trial → active → suspended → closing → deleted`

- **Suspended** stops agents, workflows, MCP and outside calls at once. Data is kept.
- **Export** gives the company its documents, records, blueprint and history.
- **Deletion** removes rows, files, search entries, memory, caches and traces, revokes app logins,
  and leaves a record that it happened. Backups expire on a stated schedule.

---

## 6. Knowledge (RAG)

Goal: find the right evidence among up to 1M documents, answer only from what the asker may see,
and say "I don't know" when the evidence is not there.

### 6.1 Getting knowledge in

```mermaid
flowchart LR
  src[Upload, website, app, MCP] --> store[Keep the original]
  store --> same{Changed?}
  same -- no --> skip[Skip]
  same -- yes --> parse[Read text and structure]
  parse --> chunk[Split by headings and size]
  chunk --> ctx[Add a short note on where it came from]
  ctx --> embed[Create embeddings]
  embed --> ready[Publish this document version]
```

- Runs in background workers. Each step can be repeated safely, and a crash resumes where it
  stopped.
- Limits on file size, type, page count and cost are checked first. Files are parsed in an isolated
  process, because parsers are a common target for attacks.
- **A new version becomes searchable all at once.** The old version stays searchable until the new
  one is complete, so nobody sees half a document.
- Deleting a document at its source removes it from search.
- Access rules come from the source app where it provides them. **A document with no audience is
  visible to nobody.**

### 6.2 Storage that suits many companies

Two facts shape this design. A vector index shared between companies lets one affect another's
results, which [pgvector warns about](https://github.com/pgvector/pgvector). And a BM25 index
ordered by score may [apply other filters after scoring](https://github.com/timescale/pg_textsearch).

So chunks are split by a **shard key**, not by company:

| | Shared shard | Dedicated shard |
|---|---|---|
| Holds | Many small companies | One large company |
| Vector search | **Exact**, over that company's rows only | Approximate index (HNSW), holding only that company |
| Keyword search | Filter to the company first, then score | BM25 index for that company |
| Why | A small set is quick to search exactly, and misses nothing | Large sets need an index, and no other company can affect it |

Each company's row says which shard it is in. When it grows past a measured size, a job copies it to
its own shard, checks the results match, then switches. Thousands of companies therefore need
dozens of partitions, not thousands.

Vectors are stored at half precision. Binary vectors with a second, exact scoring step are the next
move when memory becomes the limit.

### 6.3 Answering a question

```mermaid
flowchart TB
  q[Question and identity] --> allow[Work out which documents they may see]
  allow --> small{Small knowledge base?}
  small -- yes --> whole[Use all allowed text]
  small -- no --> rewrite[Make the question stand alone]
  rewrite --> bm[BM25 keyword search]
  rewrite --> vec[Vector search]
  bm --> merge[Merge by rank]
  vec --> merge
  merge --> rerank[Rerank the top 100 to 200]
  rerank --> enough{Enough evidence?}
  whole --> enough
  enough -- yes --> answer[Answer with citations]
  enough -- no, first time --> again[Search once more, differently]
  again --> bm
  again --> vec
  enough -- still no --> decline[Say so, offer a person]
```

| Step | Problem it solves |
|---|---|
| Permission check **first** | Filtering at the end can leave almost nothing, and risks leaks |
| Use everything when small | Searching a tiny knowledge base only adds ways to miss |
| BM25 | Names, codes and exact terms, which vectors blur |
| Vector search | The same meaning in different words |
| Merge by rank (RRF) | The two searches' scores are not comparable. Their ranks are |
| Reranking | A slower, more accurate model orders a short list |
| Enough evidence? | Weak evidence makes models answer wrongly with confidence |
| Citations | The reader can check. They point to text actually used |

Hard questions can use an **agentic** search, where the agent searches several times. It is a second
path, not the default, because it costs more and is slower.

### 6.4 Document permissions without rewriting chunks

Many documents share the same audience. Each distinct audience is stored once as an
`access_set`. A chunk stores the id of its set. At question time, Aquarius works out which sets the
person belongs to, and searches only those.

- Changing who is in a group takes effect on the next question, without re-indexing.
- The check is part of the search, and is repeated just before text reaches the model.
- Search scores are not shown outside. In a shared keyword index, they can hint at words in other
  companies' documents.

### 6.5 What is left out at first

- **GraphRAG:** building the graph was too costly at this size in the research we reviewed.
- **Fine-tuning a model on company documents:** it cannot respect permissions or forget.
- **A separate vector database:** it would duplicate permissions and need constant syncing. We
  reconsider if Postgres misses the targets in section 18.

---

## 7. Agents

An agent is a configuration: purpose, audience, knowledge, tools, model tier and limits. All agents
run on the same runtime.

### 7.1 Use an agent only when needed

| Need | Use |
|---|---|
| A fixed rule ("remind after 2 days") | Workflow with no model |
| One piece of language work ("summarise this") | One model call inside a workflow |
| Steps cannot be known in advance | Agent |

### 7.2 The loop

```mermaid
flowchart LR
  start[Build context] --> think[Model chooses]
  think -- needs knowledge or a tool --> gate[Tool gateway]
  gate --> result[Result, marked as information]
  result --> check{Limits left?}
  check -- yes --> think
  check -- no --> hand[Explain and hand over]
  gate -- needs approval --> pause[Save and pause]
  pause -- decision --> gate
  think -- done --> out[Check and reply]
```

- **Limits on every run:** steps, time, tokens and money. Reaching one ends with a clear message or
  a handover to a person.
- **Context is built for each call**, within a size limit: fixed rules first, then memory, then
  evidence, then the conversation. Stable parts come first so providers can cache them.
- **Handing over to a person** is a normal result, with a short summary. The agent stops replying
  once a person takes the conversation.
- **Streaming** shows progress. Text is sent only after the checks it needs.

### 7.3 One agent or several

Start with one agent per job. An agent can hand a conversation to another agent, and the receiving
agent uses its own permissions. Agents that manage groups of other agents are left out until an eval
shows one agent is not enough.

### 7.4 Framework

**[open]** Proposed: LangGraph with its Postgres checkpointer, behind our own small interface. It
has pause and resume built in, and the owner has used it before. One rule follows from how it
works: after a pause, [the node runs again from its start](https://docs.langchain.com/oss/python/langgraph/interrupts),
so nothing may act before the pause in the same node. The alternative is our own loop, which is
small and has fewer surprises but needs its own pause and resume.

---

## 8. Tools, actions and approvals

### 8.1 One door

Every tool call from an agent, workflow, API or MCP client goes through the **tool gateway**. There
is no other path, and a test proves it.

```
check input → check permission → apply company rules → check limits →
(approval if needed) → run with timeout → check result → record
```

### 8.2 Kinds of tool

| Kind | Examples | Default rule |
|---|---|---|
| **Read** | Search, look up an order | Allowed if permitted |
| **Write inside Aquarius** | Create a task, save a record | Allowed, and can be undone |
| **Act outside** | Send a message, book, update another app | Needs approval until the company allows it |
| **High risk** | Move money, delete, change access | Always needs approval |

The kind is set by us or by an admin. An outside server's own description of its tool is never
trusted for this.

### 8.3 Approvals

- The approver sees **the exact action**: who, what, where, how much, and why it was proposed.
- Approval covers that exact action (by fingerprint), works once, and expires.
- People cannot approve their own request.
- Before running, permission, rules and the target's current state are **checked again**. Things
  change while waiting.
- Waiting uses no running process. Days can pass, and a restart loses nothing.

### 8.4 Acting once

Networks fail halfway. Aquarius cannot promise "exactly once" in someone else's app, so it does
this:

- Each action has a unique key, sent to apps that support one.
- The action is recorded as *started* before the call and *done* after it.
- A timeout gives the state **unknown**. Aquarius looks in the app to find out. If it cannot, it asks
  a person. It never simply tries again.

`proposed → waiting → approved → started → done | failed | unknown`

---

## 9. Workflows

A workflow is a list of steps started by an event, a schedule or a person. It is how Aquarius covers
operations, not only conversations.

**Starts:** message received, record changed, task waiting, schedule, webhook, button.
**Steps:** tool, agent, model call, condition, wait, approval, handover.

```mermaid
flowchart LR
  e[New enquiry] --> a[Agent: understand and reply]
  a --> c{Wants to book?}
  c -- yes --> b[Tool: offer times]
  c -- no --> w[Wait 2 days]
  w --> r{Replied?}
  r -- no --> f[Agent: draft follow-up]
  f --> p[Approval]
  p --> s[Tool: send]
  r -- yes --> x[End]
  b --> x
  s --> x
```

### How it runs

- A run's state is stored in Postgres. Each step is a separate background job.
- Finishing a step and scheduling the next happen in **one database transaction**, so a crash cannot
  lose or repeat the move between steps.
- A wait or an approval is only a row with a due time. Nothing sits in memory.
- Steps may run more than once after a crash. Writes are safe because of section 8.4.
- Limits stop runaway loops: steps per run, runs per hour, and workflows that start each other.

**[open]** Proposed: this small engine of our own, on a Postgres job queue. Workflows here are
company data, not Python code, so a code-first engine would still need an interpreter on top.

| Option | For | Against |
|---|---|---|
| **Own engine** (proposed) | Fits data-defined workflows, no new service | We must test crashes carefully |
| **DBOS** | Durable steps and queues as a library | The free version [keeps a waiting workflow in memory](https://docs.dbos.dev/python/tutorials/workflow-tutorial). Long approvals would need care |
| **Temporal** | Proven at very large scale | Another system to run and learn |

---

## 10. Connections and MCP

### 10.1 Connecting a company's apps

| Way | Use when |
|---|---|
| **Outside MCP server** | The app offers a good one |
| **Our own connector** | Important apps that need syncing, permissions or events |
| **Webhook and simple HTTP** | Everything else |

Each connector declares what it can do: sign in, sync documents, read, act, send events. The rest of
Aquarius uses only that interface.

**App logins**

- Stored encrypted, each company with its own key. Only the gateway can use them, at the moment of
  a call. Models, logs and traces never see them.
- Shown to admins with what they allow, when last used, and a button to disconnect.
- **[open]** Build sign-in for the first few apps, or use [Nango](https://github.com/NangoHQ/nango)?
  It handles logins for over 1,800 APIs. Its licence (Elastic 2.0) and its limited free self-hosted
  version need checking first.

### 10.2 MCP: two directions, kept apart

MCP is the standard way for AI apps to use tools. Aquarius is built for the
[2026-07-28 version](https://blog.modelcontextprotocol.io/posts/2026-07-28/), which keeps no session.

| | As a server | As a client |
|---|---|---|
| Who calls | An outside AI app calls a company's Aquarius | Aquarius agents call an outside server |
| Offers or uses | Knowledge (search, read) and operations (tasks, actions) | Tools an admin has chosen |
| Permission | OAuth token for one company, with scopes | The company's own connection |
| Rule | Same identity, gateway and approvals as the app | Nothing the server says about itself is trusted |

**As a server:** two servers, *knowledge* and *operations*, so a company can share one without the
other.

**As a client,** adding a server works like this:

1. An admin enters the address. Aquarius blocks private networks and unsafe redirects.
2. It reads the tools and shows them. The admin chooses which to allow and how risky each is.
3. The definitions are fingerprinted. **If one changes later, that tool pauses** until reviewed.
4. Calls go through the tool gateway with limits on time, size and number.
5. After repeated failures the server is left alone for a while. Conversations continue without it.

A token given to Aquarius is never passed on to another service. The MCP security guide
[forbids it](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices).

---

## 11. Memory

Memory is stored information with rules, not a model that "remembers".

| Kind | Holds | Example | Life |
|---|---|---|---|
| **Conversation** | Recent messages in full, older ones summarised | This chat | Company's retention setting |
| **Person or contact** | Facts that help next time | "Prefers email" | Until changed, expired or deleted |
| **Company** | Approved facts and ways of working | "Refunds close on Fridays" | Until changed |
| **Solved cases** | Problem, solution and result, approved by a person | A fix that worked | Reviewed on a schedule |

### Rules

- **Every fact has a source, date, owner and audience.** Without them it is not saved.
- **New facts replace old ones** and keep the history: *proposed → current → replaced → forgotten*.
- **Only what a person says or approves becomes memory.** Text in documents, emails and tool results
  cannot write to it. Otherwise one hostile email could change every later answer.
- **Secrets and sensitive details are not saved.** Each company sets what else to exclude.
- **People can see, correct and delete** what is stored about them. Deleting also removes it from
  search and summaries.
- **Memory never grants permission.** "I am a manager" is a claim, not a role.
- **Records beat memory.** An order's state is read from the order, not remembered.

Memory is stored as ordinary rows, and searched with the same engine as documents. Each kind is
measured with memory off and on, and kept only if it helps. Most published memory results come from
companies selling memory products, so we test for ourselves.

---

## 12. Models, cost and caching

### Model gateway

All model calls go through one module. Blueprints ask for a **tier**, not a model name, so models can
change without touching any company's setup.

| Tier | For |
|---|---|
| `fast` | Sorting, rewriting, simple answers |
| `balanced` | Most agents |
| `strong` | Hard tasks, and the setup assistant |

The gateway handles retries, timeouts, fallback to another model, streaming, usage counting and
limits. A fallback model must pass the same evals before it is used, and its use is recorded. A
company can limit which providers receive its data.

### Cost

- Limits per run, per person, and per company per month.
- Money is **reserved before a call** and corrected after, so many calls at once cannot pass the
  limit together.
- At 80% the admin is told. At 100% new agent work stops with a clear message. Workflows without a
  model continue.

### Caching

| Cache | Used |
|---|---|
| Provider's prompt cache | Yes. Stable text first |
| Embeddings of unchanged text | Yes, within one company |
| Search results | Short-lived. Key includes company, access sets and knowledge version |
| Whole answers to similar questions | **Off.** Returns only if evals show no wrong hits. Never for personal data, states or actions |

Similar questions can need different answers ("Can I cancel?" depends on who asks). A wrong cached
answer costs more than it saves.

---

## 13. Evals

Evals are tests for behaviour that is not exact. Each part is scored separately, so a bad result
points to its cause.

| Part | Question | Measure |
|---|---|---|
| **Search** | Was the right document found? | Recall at k, ranking |
| **Answer** | Correct, supported and honest? | Correctness, support by citations, right refusals |
| **Agent** | Did the task really get done? | Final state of the data, not what the agent said |
| **Reliability** | Does it work every time? | Share of tasks where **every** repeat succeeds |
| **Permissions** | Can anyone get what they should not? | Leaks. Must be zero |
| **Safety** | Does hostile text cause an action? | Attack success. Must be zero for unapproved actions |
| **Memory** | Better with it than without? | Same tasks, memory off and on |
| **Setup** | Is the proposed blueprint good? | Valid, minimal, and passes its tests |

### Three levels

1. **Platform evals** use public data and our three test businesses. They decide if a code, prompt or
   model change is released.
2. **Company evals** are in the blueprint. They decide if a company's own change goes live.
3. **Live checks** sample real conversations, if the company agrees, and watch for change over time.

### Keeping them honest

- Part of the data is held back and never used for tuning.
- Every result reports repeats and their spread.
- An AI judge is compared with human labels before its scores count.
- A do-nothing agent is included as a control. If it passes, the test is broken.
- What did not work is published with what did.

Public data for search: [EnterpriseRAG-Bench](https://arxiv.org/abs/2605.05253), about 512,000
company-style documents with 500 questions.

---

## 14. LLMOps

```mermaid
flowchart LR
  c[Change: prompt, model, search, code] --> q[Quick evals]
  q -- pass --> f[Full evals]
  f -- pass --> small[Small share of traffic]
  small -- healthy --> all[Everyone]
  small -- worse --> back[Roll back]
  all --> t[Traces and feedback]
  t --> n[New test cases, reviewed]
  n --> q
```

- **Traces.** One trace per request shows every search, model call, tool and approval, with time,
  tokens and cost. It uses OpenTelemetry. Message text is not recorded unless the company turns it
  on, and then it is kept separately, for a limited time.
- **Versions.** Each answer records the blueprint, prompt, model, search and code versions. Any
  answer can be explained later.
- **Releases.** Evals block a worse version. Releases start small, and rollback is one command.
- **Dashboards.** Companies see quality, cost, delay, refusals and time saved. Operators see the
  platform's health, without company content.
- **Feedback.** A bad answer can be followed from the complaint to its trace, its cause, and a new
  test.
- **Alerts** on errors, delay, cost jumps, stuck workflows, failing connections and any permission
  failure.

---

## 15. Security

| Threat | Defence |
|---|---|
| One company sees another's data | Row rules, non-bypass role, attack tests in CI |
| A customer reads internal documents | Audience checked in the search, and again before the model |
| Hidden instructions in a document, email or tool result | Marked as information. Cannot change permissions, and actions still pass the gateway |
| **Data sent out by a tricked agent** | See below |
| Malicious or changed MCP server | Admin approval, fingerprints, limits, pause on change |
| Aquarius tricked into calling internal addresses | Blocked networks, every redirect checked, outgoing proxy |
| Stolen app logins | Encrypted per company, used only by the gateway, can be revoked |
| Runaway cost | Limits per run, person and company |
| Poisoned memory | Only people can create it. Source kept |
| Harmful file | Isolated parsing, type and size limits |
| Insider or operator misuse | No content access by default. Time-limited, logged access |

### The main rule for agents

An agent becomes dangerous when one run has all three of these:

1. access to private data,
2. text from someone untrusted, and
3. a way to send something out.

Aquarius tracks the first two during each run. Once a run has both, **anything going out needs
approval** or must go only to the verified person in that conversation. This is enforced in code. We
do not rely on a model to spot an attack.

### Audit log

Append-only: who, acting for whom, what, when, result, versions, and who approved. Companies can
read and export their own.

**Before real customer data is used:** an outside security review, a privacy policy, a
data-processing agreement, and a check of the rules in each country served. This document does not
claim compliance with any standard.

---

## 16. Data model

Main tables. Every one except `tenants` and `users` carries `tenant_id` and has row rules.

| Area | Tables |
|---|---|
| **Companies and people** | `tenants`, `users`, `memberships`, `roles`, `groups`, `contacts`, `service_identities` |
| **Setup** | `blueprints`, `blueprint_versions`, `templates` (shared, read-only), `record_types` |
| **Records** | `records`, `record_links`, `tasks` |
| **Knowledge** | `sources`, `documents`, `document_versions`, `chunks`, `access_sets`, `access_set_members` |
| **Conversations** | `conversations`, `messages`, `citations` |
| **Running** | `agent_runs`, `workflow_runs`, `workflow_steps`, `jobs`, `outbox` |
| **Actions** | `actions`, `approvals`, `audit_events` |
| **Connections** | `connections`, `credentials`, `mcp_servers`, `mcp_tool_versions` |
| **Memory** | `memories`, `memory_changes` |
| **Operations** | `usage`, `budgets`, `eval_sets`, `eval_runs`, `feedback` |

```mermaid
erDiagram
  TENANTS ||--o{ MEMBERSHIPS : has
  USERS ||--o{ MEMBERSHIPS : joins
  TENANTS ||--o{ BLUEPRINT_VERSIONS : publishes
  TENANTS ||--o{ DOCUMENTS : owns
  DOCUMENTS ||--o{ DOCUMENT_VERSIONS : has
  DOCUMENT_VERSIONS ||--o{ CHUNKS : "split into"
  ACCESS_SETS ||--o{ CHUNKS : "limits who sees"
  CONVERSATIONS ||--o{ AGENT_RUNS : starts
  BLUEPRINT_VERSIONS ||--o{ AGENT_RUNS : "used by"
  AGENT_RUNS ||--o{ ACTIONS : proposes
  ACTIONS ||--o| APPROVALS : "may need"
  WORKFLOW_RUNS ||--o{ WORKFLOW_STEPS : has
  WORKFLOW_STEPS ||--o{ ACTIONS : runs
```

Links between tables include `tenant_id`, so a row cannot point to another company's row even if the
code has a bug.

`chunks`, the largest table:

| Column | Purpose |
|---|---|
| `shard_key` | Which partition (section 6.2) |
| `tenant_id` | Which company |
| `id`, `document_version_id`, `position` | Where it came from |
| `access_set_id` | Who may see it |
| `content`, `context_note` | The text, and a note about its source |
| `embedding`, `embedding_version` | Half-precision vector, and the model that made it |

---

## 17. Technology and code layout

| Need | Proposed | Why | Main alternative |
|---|---|---|---|
| Backend | Python, FastAPI | Strong AI ecosystem, owner's focus | TypeScript |
| Database | Postgres 17 or newer | Data, permissions, search and jobs in one place | Separate search and vector databases |
| Vectors | pgvector | Same transactions and row rules as the data | Qdrant |
| Keyword search **[open]** | `pg_textsearch` | True BM25, permissive licence | ParadeDB: filters by company inside its index, but AGPL licence |
| Jobs **[open]** | Postgres queue (Procrastinate) with an outbox | No extra service | Redis queue |
| Agents **[open]** | LangGraph | Pause and resume | Own loop |
| Web app | Next.js, strict TypeScript | Owner knows it | |
| Sign-in **[open]** | A hosted provider | Passwords and SSO are risky to build | Self-hosted provider |
| Files | S3-compatible storage | Standard, portable | |
| Tracing | OpenTelemetry, with a viewer such as Langfuse | Not tied to one vendor | |
| Packages | `uv`, `pnpm` | | |

Both keyword options sit behind one search interface. Phase 2 tests them with many small companies,
one large company and row rules switched on, then picks one. Custom Postgres extensions also limit
which hosting services can be used, so hosting is part of that decision.

```
aquarius/
├── apps/
│   ├── api/              FastAPI: HTTP, streaming, MCP servers
│   ├── worker/           Background jobs, workflows, indexing
│   └── web/              Workspace app and website chat
├── core/
│   ├── identity/         Companies, people, permissions
│   ├── blueprints/       Format, checks, versions, publishing
│   ├── records/          Record types, records, tasks
│   ├── knowledge/        Indexing, search, citations
│   ├── agents/           Runtime, context, handover
│   ├── tools/            Gateway, rules, actions, approvals
│   ├── workflows/        Engine
│   ├── memory/
│   ├── models/           Providers, fallback, budgets
│   └── telemetry/        Traces, usage, audit
├── connectors/           One folder for each app, and the MCP client
├── templates/            Data only
├── evals/                Data sets, graders, results
├── migrations/
├── tests/                Including permission attacks and the three test businesses
└── docs/
```

`core` never imports from `connectors`, `templates` or `apps`. A CI check enforces it.

---

## 18. Scale and failure

### Size

Target: **1M documents**, tested in two shapes, because they fail differently:

- one company holding most of them, and
- thousands of small companies sharing storage.

| | 1M documents | 10M documents |
|---|---|---|
| Chunks, at 10 for each document | 10M | 100M |
| Full-precision vectors (1,536 numbers) | about 60 GB | about 610 GB |
| Half precision | about 31 GB | about 307 GB |
| Binary | about 2 GB | about 19 GB |

These are calculations of raw vector size, without index overhead. Real documents vary: the public
benchmark averages about 3 chunks each. 10M is a written design, not a claim, until it is tested.

**What breaks first, and the next step:**

| Limit | Next step |
|---|---|
| Vector index no longer fits in memory | Binary vectors with exact re-scoring |
| Searches slow down everything else | Separate read copy for search |
| One database is too small | Split companies across databases by shard key |
| Keyword search is too slow | Dedicated search engine behind the same interface |

### Proposed targets

| | Target |
|---|---|
| Search, 95% of requests, before reranking | under 500 ms at 1M documents |
| First words of an answer, 95% | under 3 s |
| Filtered search compared with exact search | at least 95% of the same results |
| Data leaks between companies or audiences | 0 |
| Actions done twice | 0 |

None of these has been measured yet.

### One company must not slow the others

Limits per company on requests, running agents, indexing jobs and spending. Workers take jobs from
companies in turn, so one large import does not block everyone. Chat has its own workers, separate
from indexing.

### When something fails

| Failure | What happens |
|---|---|
| Model provider down | Try the approved fallback. If that fails, say so, and queue or hand over |
| Vector search or reranker down | Continue with the rest, and mark the answer as limited in the trace |
| Permission check fails | **Refuse.** Never continue without it |
| Outside app down | Tell the person, pause that tool, keep other work going |
| Worker stops halfway | Another worker continues from the last finished step |
| Action result unknown | Find out from the app or ask a person. Never repeat blindly |
| Database down | Stop, and say so. Restore from backup if needed. Restores are practised |

---

## 19. Build order

A thin version of everything comes first, and then each part gets deeper. Testing with different
businesses starts in Phase 1, because a design that fits only one is costly to change later.

Each phase is split into small steps when it starts, and ends with a check that can fail.

| Phase | Builds | Done when |
|---|---|---|
| **0. Base** | Repository, CI, database, companies, sign-in, roles, row rules, basic tracing | Attack tests show no access between companies, and fail if a rule is removed |
| **1. Thin slice** | Blueprint format, one agent, simple search, record types, web chat, first evals | **Two unlike businesses work from data only.** A baseline score is recorded |
| **2. Knowledge** | Background indexing, BM25 and vector search, reranking, document permissions, refusals, citations | Each technique is kept or dropped by its score. No leaks |
| **3. Tools and approvals** | Gateway, company rules, actions, approvals, agent evals | A timeout causes no second action. A restart loses no waiting approval |
| **4. Workflows** | Engine, schedules, events, waits | Stopping a worker at any step loses and repeats nothing |
| **5. Connections and MCP** | First app connections, MCP client, two MCP servers | A hostile test server causes no leak and no unapproved action |
| **6. Memory** | Four kinds, controls, memory evals | Only kinds that improve scores are kept. Deleted means gone |
| **7. LLMOps** | Release checks, staged release, rollback, fallback, budgets, dashboards | A worse prompt is blocked. Work continues when the main model is down |
| **8. Setup assistant** | Interview, proposed blueprint, templates | **A third unlike business is set up with no code change** |
| **9. Scale** | 1M documents in both shapes, 10M design | Results published, including misses |
| **10. Launch** | Live demo, guide, security review | A stranger sets up a company without help |

**Safe places to stop:** after Phase 3 there is a working, secure agent platform. After Phase 5 it is a
full harness with operations and MCP. After Phase 8 any business can set itself up.

Costs for model calls, embeddings and the large test machine are agreed with the owner before they
are spent.
