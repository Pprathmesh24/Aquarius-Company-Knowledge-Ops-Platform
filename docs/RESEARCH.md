# Research and reasons

Why the main technical choices were made, and how strong the evidence is. Collected in late December
2026 and on 1 January 2027. Product versions and prices change, so check them again before building.

**Strength of evidence:** *medium* (a study, or a small test of ours) or *reasoning* (our
judgement, or used in an earlier project). Nothing here is rated strong, because nothing has been
measured on Aquarius yet.

## 1. Each choice in brief

| Choice | Problem | Why this | Earlier approach (Quro) | Evidence |
|---|---|---|---|---|
| BM25 | Exact names and codes get lost. Long questions found nothing | Rare words count more, and not every word must match | Postgres text search that needed every word and ignored rarity | Medium |
| BM25 **and** vectors | Each misses what the other finds | Merge by rank, always run both | A model chose one or the other, so a wrong choice lost the answer | Medium |
| Rerank 100 to 200 | The right passage is found but ranked too low | A more accurate model on a short list | Reranked 20 | Medium |
| A note on each chunk | "It rose 3%" means nothing alone | Say which document and section it is from | Plain chunks | Medium |
| Permission before search | Filtering afterwards can leave nothing | Search only what may be seen | No separation between companies | Medium |
| Exact search for small companies | Shared vector indexes lose results | Small sets are quick to search fully | One index for everything | Medium |
| Check for enough evidence | Weak evidence causes confident mistakes | Decline or search again | Always answered | Medium |
| Grade the final state | Agents say "done" when it is not | Check the data | No automated evals | Medium |
| Setup as data | Each company would need code | Versioned, tested, approved | Settings in code | Reasoning, and used in Genesis |
| Approval by fingerprint | The action may change after approval | Approve the exact action, once | No approvals | Reasoning |

## 2. Search at scale

**Why agents that read files are not enough.** A study grew one collection from 1,144 to 511,959
documents ([2607.26497](https://arxiv.org/abs/2607.26497)). Scores fell as it grew:

| Method | Main run, full size | Separate controlled run, full size |
|---|---|---|
| Agent using BM25 | not included | **69.4** |
| BM25 alone | **50.5** | about 54.8 |
| Agent reading raw files | 30.7 | 36.9 |
| Vectors alone | 29.9 | not included |

Compare within a column only. The two runs were judged separately.

The file-reading agent led when the collection was small and fell behind as it grew. Giving the agent
BM25 was best, at about one ninth of the tokens. This supports good search first, with an agent on top
for hard questions.

**Keyword against vector.** On [EnterpriseRAG-Bench](https://arxiv.org/abs/2605.05253), BM25 was
correct on 68.8% of questions, a file-searching agent on 60.6%, and vectors on 51.4%. It did not test
hybrid search or reranking, so we must measure those ourselves. Both studies use the same data, so
they are not fully independent.

**Notes on chunks.** [Anthropic's test](https://www.anthropic.com/engineering/contextual-retrieval)
cut failed searches from 5.7% to 1.9% by combining notes, BM25 and reranking. It also advises putting
everything in the prompt when a knowledge base is under about 200,000 tokens.

**Enough evidence.** [Google's study](https://research.google/blog/deeper-insights-into-retrieval-augmented-generation-the-role-of-sufficient-context/)
found one model's wrong answers rose from 10.2% with no context to 66.1% with insufficient context.

## 3. Many companies in one search

| Finding | Source |
|---|---|
| Sharing an approximate index lets one company affect another's completeness and speed. Use partitions or separate tables | [pgvector](https://github.com/pgvector/pgvector) |
| On a BM25 index scan, other filters are applied after scoring, and it fetches more until the limit is filled. A separate index can filter first instead | [pg_textsearch](https://github.com/timescale/pg_textsearch) |
| BM25 word statistics are kept for each partition, and include rows hidden by row rules | Same |
| ParadeDB can hold the company id in its index and filter during the search. Its option to split by company is in beta. AGPL licence | [ParadeDB](https://www.paradedb.com/docs/reference/filtering-and-sorting/filtering/overview) |
| Check access before search, and apply filters inside it. Added about 19 ms in their test, which was small: 3 companies and 300 documents | [2605.05287](https://arxiv.org/abs/2605.05287) |

**Our own small tests** used Postgres 16, pgvector 0.8.1 and invented data. They show behaviour, not
production speed.

150,000 vectors of 64 numbers, 100 companies, asking for 20 results:

| Method | Results returned | Share of the true best | Time |
|---|---|---|---|
| Filter after the index | 0.4 | 2% | 0.3 ms |
| Index keeps looking (iterative scan) | 20 | 79% | 9.0 ms |
| Exact, within the company | 20 | 100% | 1.6 ms |

For small companies, the exact search was both complete and faster than the iterative scan. Real
vectors are far larger (1,536 numbers), so the size at which this stops being true must be measured.

Postgres's built-in text ranking, on a word found in 80% of rows, took about 19 to 22 ms at 25,000
rows and 113 to 181 ms at 400,000. It also scored a common word used three times above a rare error
code used once. BM25 is designed to avoid both problems.

## 4. Workflows, pauses and approvals

| Finding | Effect on the design | Source |
|---|---|---|
| After a pause, LangGraph runs the node again from its start | Nothing acts before a pause in the same node | [LangGraph](https://docs.langchain.com/oss/python/langgraph/interrupts) |
| DBOS steps run at least once, and are not repeated once finished | Writes must be safe to repeat in any engine | [DBOS](https://docs.dbos.dev/python/tutorials/workflow-tutorial) |
| In DBOS, a waiting workflow stays in memory unless the paid extension is used | Approvals that take days should be rows, not running processes | Same |

## 5. MCP and connections

| Finding | Source |
|---|---|
| The 2026-07-28 version has no session. Each request carries what it needs, which makes it easier to run on several servers | [MCP](https://blog.modelcontextprotocol.io/posts/2026-07-28/) |
| A server must not accept tokens that were not issued for it. Clients should block private networks and check redirects | [MCP security](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) |
| Tool descriptions can hide instructions, and can change after approval | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) |
| Nango manages logins for over 1,800 APIs. Elastic 2.0 licence, and limited features when self-hosted for free | [Nango](https://github.com/NangoHQ/nango) |

## 6. Market

| Product | Lesson |
|---|---|
| **Clay** | Founded in 2017. Its difficulty was [too many possible customers](https://review.firstround.com/clays-path-to-product-market-fit/), and it grew after focusing on outbound sales |
| **GoHighLevel** | One account for each client, set up by [marketing agencies](https://thenextweb.com/news/gohighlevel-agency-software-platform) who resell it. Agencies could be a route to market for Aquarius too |
| **Lindy, Relevance AI, Dust, n8n, Copilot Studio, Glean** | The space is crowded. Agents, connections and company search are all available already |

**Where Aquarius can differ:** most of these show what an agent can do. Fewer make it easy to see
whether it is *right*, what it was allowed to do, and what changed. Evals before publishing, exact
approvals and full history are the proposed strengths. This is our opinion from public comparisons,
many written by vendors. It has not been tested with customers.

## 7. Not yet known

- How BM25 behaves with many small companies in one partition and row rules switched on.
- Whether the added note on each chunk is worth its cost on business documents.
- How much each kind of memory helps. Most published results are from vendors.
- Whether one setup format really fits very different businesses. Phases 1 and 8 test this.
- Whether a model can propose a good setup from an interview.
- What a typical company would cost to run each month.
