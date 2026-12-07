# Concepts

> *OPTIONAL DIRECTORY*

This folder explains **how the general concepts in the BC Reserve design work**. Each page covers one concept, such as TTL holds, database locking, or message queues. Explanations do not need to depend on BC Reserve.

Read a concept pages for clarification on the techniques in phase pages. They can be used to prepare for the presentation when asked questions, such as "How does your hold actually prevent double-booking?"

## Where things go

| Location | Answers | Example |
|---|---|---|
| `src/phases/` | **What did we design?** | "Holds use an atomic Redis set-if-not-exists with a TTL." |
| `src/trade-offs.md` | **Why did we choose it over the alternatives?** | "Redis rejects losing requests in memory; queuing them at the database would cause timeouts." |
| `src/concepts/` | **How does the technique work?** | What a TTL is, and how set-if-not-exists lets exactly one request win |

## Writing a concept page

- Name the file after the technique, in lowercase with hyphens (e.g., `ttl-holds.md`).
- Start with what the technique does and the problem it solves.
- Explain how it works, step by step, with a short example. A Mermaid diagram is fine; application code probably not (this is a no-code project).
- End with a **Used in BC Reserve** line that links to the phase pages and `trade-offs.md` entries that use it.
- Keep design decisions out of this folder. They belong in the phase pages and `trade-offs.md`.

## Possible topics

Some suggested topics from the design (as of December 5, 2026). Only write for a topic when the team agrees it is necessary.

> Again, **this directory is optional**, and the guide/rubric do not require it.

- TTL holds and atomic set-if-not-exists (R4, D4)
- Pessimistic locking vs. MVCC (R14, open question O1)
- Database exclusion constraints (R14, D3)
- Caching read-heavy data (D5)
- Message queues and asynchronous notifications
- Back-of-the-envelope estimation (Phase 1)
- Availability budgets, RTO, and RPO (D1, D2)
