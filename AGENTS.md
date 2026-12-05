# AGENTS.md

Instructions for AI assistants (Claude Code, GitHub Copilot, Codex, Cursor, and others) and for human contributors. This file explains what we are building, where the current design lives, which decisions are final, and how to work on the documents. If this file and a team member's direct instruction disagree, follow the team member and point out the conflict.

---

## Project Overview

**BC Booker** (temporary name until the team picks an official one) is a CISC 3140 (Design and Implementation of Large-Scale Applications, Fall 2026) semester-long team project by 4 students: **Andrew, Vanna, Emily, and Justin**.

The project designs a complete system concept **without writing application code**. The team analyzes requirements, estimates capacity, draws architecture diagrams, evaluates design choices, and presents a justified solution.

### Problem Domain

BC Booker replaces the Brooklyn College Library New Media Center (NMC) study room process. Today, students queue in person, staff track rooms in Google Sheets, and students sign in with Google Forms. BC Booker is a web/mobile platform where students see room availability in real time and book rooms as a group from anywhere.

### Core Design Areas

The professor assigned our team the **Ticket Booking System** project. Its required main design areas are **reservations, concurrency, locking, queues, and payments**. BC Booker applies that project to library study rooms, so the design must cover all 5:

1. **Reservations**: room search and filtering, temporary slot holds, session limits (3 hours on normal days, 2 hours around exam days), a 30-minute per-student cooldown, and automatic cancellation when a party does not check in by EMPLID in time.
2. **Concurrency**: many students requesting the same slot at once, and group confirmation (a Party Host plus at least 1 confirmed Party Member) before a booking is final.
3. **Locking**: preventing double-booking of a room and time slot.
4. **Queues**: the waitlist, peak-hour request bursts, and asynchronous notifications.
5. **Payments → Quotas & no-show penalties**: "payments" is a required design area for our assigned project. The team decided not to charge students, because charging for bookings would likely go against library policy. Quotas and no-show strikes take the role that payments and deposits play in ticket booking: they limit how much one person can reserve and make a no-show cost something. The design must still show that it addresses the "payments" area (see D7 in `src/trade-offs.md`).

---

## Status & Timeline

| Milestone | Date | Status |
|---|---|---|
| Check-Ins 1–3 | Earlier in the semester | Done |
| **Check-In 4**: professor reviews `src/current-system-design.pdf` | Pending | **Current milestone** |
| Revise the design based on the professor's feedback | After Check-In 4 | Not started |
| Class presentation (10–12 minutes, plus questions) | **December 9, 2026** | Not started |
| Final written report (10–15 pages) | **December 21, 2026** | Not started |

December 28 is CUNY's deadline for final grades, not the report due date. The professor needs the week between December 21 and 28 to grade.

---

## Sources & Precedence

Each source has a different job. When two sources conflict, the one higher in this list wins:

1. **Professor feedback** (Check-In 4 review, and any later comments). The professor wrote the project guide and grades the work, so their feedback overrides everything below, including the guide.
2. **The assignment**: `docs/project-guide.pdf` defines **what the report must contain**: the phases, the required deliverables per phase, the Phase 10 report outline, and the grading rubric. The professor's project list assigns our team "Ticket Booking System" with the main design areas listed in [Core Design Areas](#core-design-areas). (The list is not in the repo, because it names other students.)
3. **`src/current-system-design.pdf`**: the team's **latest design draft**. It defines **what we have designed so far**. Text that is not highlighted is the team's current position. Text **highlighted in yellow is undecided** and needs team confirmation (see [Open Decisions](#open-decisions)).
4. **This file (`AGENTS.md`)**: a summary to help contributors and AI agents. It can be out of date. If it disagrees with the design PDF, the PDF wins; fix this file.
5. `docs/course-notes/` and `docs/example-project.pdf`: reference material from the course. Use them for methods and format examples, not as requirements.

How this works in practice:

- **The design PDF is a living draft, not a fixed truth.** When the team revises it, replace `src/current-system-design.pdf` with the new export so the path always points to the latest version.
- **The design PDF must not contradict the guide.** If a team edit removes something the guide requires, or adds something that conflicts with it, the guide still wins. Point out the conflict to the team instead of silently following either document.
- **Do not treat yellow text as decided.** Do not build other sections on top of an undecided value without saying so.

---

## Current Design Decisions

These are the team's positions in the current design PDF (not highlighted). Professor feedback can still change them. **Ask the team before changing any of them.**

| Area | Current decision | PDF location |
|---|---|---|
| Scale | 16,000 students; 17 study rooms; average party of 3; booking window is today + 7 days | Phase 1, §4 |
| Load targets | ~160 concurrent users / 5.38 QPS at the normal peak hour; ~360 / 24.4 QPS during exams; designed for ~720–750 concurrent users and ~50 QPS (2× headroom); a 3,000-request burst within 1–5 seconds | Phase 2, NFR "Scalability" and R15 |
| Authentication | CUNY Login single sign-on (SSO); fallback is a verified @bcmail.cuny.edu account plus EMPLID | Phase 2, FR "Authentication" |
| Party rules | Minimum 2 people (host + 1 confirmed member), maximum 6; only the host removes members; any member can re-invite | Phase 2, FR "Party Sessions" |
| Session rules | 3 hours (normal) / 2 hours (around exams), no extensions; 30-minute per-student cooldown; no overlapping bookings; sessions end by closing time | Phase 2, FR "Reservation Lifecycle" |
| Check-in | Host + 1 member check in by EMPLID (kiosk or staff); fewer than 2 by the 15-minute mark → auto-cancel, record a no-show, release the slot to the waitlist | Phase 2, FR "Reservation Lifecycle" |
| Waitlist | 10-minute claim window when a slot is offered | Phase 2, FR "Waitlist" |
| Penalties | 3 no-show strikes in one semester → 7-day booking suspension; strikes reset each semester or after the penalty | Phase 2, FR "Quotas & No-Show Penalties" |
| Double-booking prevention | Every booking commit is an ACID transaction in PostgreSQL; a database exclusion constraint on room + time range rejects overlaps; the same transaction checks quota and cooldown | Phase 2, NFR "Consistency", R14 |
| Holds | Atomic Redis "set if not exists, with expiry"; one request wins each slot; losers get a fast "slot taken" response | Phase 2, NFR "Concurrency & burst handling" |
| Caching | Room availability is cached in Redis (read-heavy system) | Phase 1, §4 |
| Architecture baseline | The **detailed component diagram** (Excalidraw) is the current Phase 3 design. It includes an HTTPS load balancer from the start, with stateless app servers behind it. The whiteboard sketch is kept only as a record of early work. | Phase 3; Phase 2 NFR "Scalability" |
| Notifications | Web Push (default), email, opt-in SMS for time-critical messages | Phase 2, FR "Notifications" |
| Availability | Stated as a weekly downtime budget in open hours, minutes first: normal weeks ≤ 60 min/week (matches RTO ≤ 1 h; ≈ 98.5% Spring/Fall, ≈ 97.0% Winter/Summer); exam weeks ≤ 15 min/week (matches the check-in window; ≈ 99.63% Spring/Fall, ≈ 99.26% Winter/Summer); availability is not prioritized over consistency | Phase 2, NFR "Availability", R17 |
| Outage protection | While the system is down, check-in deadlines pause and no-shows/strikes are not recorded; staff use a printed schedule; the database sweep applies paused deadlines after recovery (chosen over a standby server because of the budget; see `src/trade-offs.md`) | Phase 2, FR "Reservation Lifecycle", NFR "Fault tolerance", R6 |
| Fault tolerance | Durable timers plus a periodic database sweep; daily backups with point-in-time recovery (RPO ≤ 15 min, RTO ≤ 1 h); if Redis fails, the database constraint still blocks double-booking | Phase 2, NFR "Fault tolerance" |
| Security & privacy | FERPA; TLS everywhere; encryption at rest; role-based access control (RBAC); EMPLIDs and phone numbers never shown to other students; per-account rate limits | Phase 2, NFR "Security & privacy" |
| Data retention | Reservation history kept 1 year, then deleted or anonymized (~0.16 GB/year) | Phase 2, NFR "Data retention" |
| Budget | Free, open-source software (PostgreSQL, Redis, Nginx); BC-provided hosting or one low-cost server; paid services limited to opt-in SMS and possibly email beyond a free tier | Phase 2, NFR "Budget" |

---

## Open Decisions

### Yellow-highlighted items (undecided)

These items are highlighted in yellow in `src/current-system-design.pdf`. Each needs team confirmation, unless the professor's review settles it first.

| # | Topic | Current text | Open question | PDF location |
|---|---|---|---|---|
| 1 | Hold length | 15-minute hold on a selected slot | "Time can be adjusted." Also appears in the Redis cache estimate and the Ticketmaster comparison. | Phase 1 §4 and §5; Phase 2 FR "Reservation Lifecycle" |
| 2 | Advance confirmation | Members must confirm if the booking is ≥ 1 day ahead | May be redundant because of the in-person check-in. | Phase 2 FR "Reservation Lifecycle" |
| 3 | End-of-session enforcement | Sessions cannot be extended | Staff today only ask a group to leave if another group is waiting, so strict enforcement may only matter when a booking follows. | Phase 2 FR "Reservation Lifecycle" |
| 4 | Check-in window | Within 15 minutes after the scheduled start | "(or before?)": whether check-in can open before the start time. | Phase 2 FR "Reservation Lifecycle" |
| 5 | No-show attribution | A no-show is recorded | Whether the strike goes to the host only or to every planned attendee. | Phase 2 FR "Reservation Lifecycle" |
| 6 | Waitlist ordering | Simple FIFO queue | Could become a priority queue favoring parties with the fewest weekly booked hours; this affects quotas and needs early-end tracking. | Phase 2 FR "Waitlist" |
| 7 | Quotas | 2 bookings per day, 8 booked hours per week | Enforce always or only in high-activity periods; whether enforcing them only part of the time still covers the required "payments" area. | Phase 2 FR "Quotas & No-Show Penalties" |
| 8 | Check-in reminders | One reminder | Or several reminders that students must confirm. | Phase 2 FR "Notifications" |
| 9 | SMS provider | Twilio (~$0.0083/message, ~$97.11/month worst case) | Telnyx (~$0.004/message, ~$46.80/month). | Phase 1 §4; Phase 2 NFR "Latency" |
| 10 | Budget cap | No cap | Whether to set a hard monthly budget cap. | Phase 2 NFR "Budget" |
| 11 | Locking strategy | Pessimistic locking | "(or MVCC?)": multi-version concurrency control as the alternative. | Phase 2 R14 |

### Phase 6 notes that conflict with Phases 1–3

Team members wrote these Phase 6 notes and likely had reasons for them, so each conflict is an open question, not an error. The PDF highlights each one in yellow with a note. Until the team decides, Phases 1–3 remain the working position.

| # | Topic | Phases 1–3 position | Phase 6 note | Open question |
|---|---|---|---|---|
| 12 | Live availability updates | Open pages update without a refresh within 2 s (FR "Room Discovery", R13 as P2, NFR "Latency"); 8 Mbps of bandwidth is reserved for live updates (Phase 1, Step 7); the Phase 3 diagram has a WebSocket/SSE gateway | WebSockets are "still unnecessary since live updates are not an important feature"; little back-and-forth is needed; if a room becomes unavailable, the user is told on the next page load and sent back to room selection | Push live updates (WebSocket or SSE), or refresh on page load only? Note: SSE (server-sent events) is one-way, server to client, which fits "no constant back-and-forth." |
| 13 | When a slot is locked | A hold starts when the host **selects** a room and slot (FR "Reservation Lifecycle", R4) | A lock is put on rooms "currently being viewed/reserved" | Should viewing a room also lock it, or only selecting it? |
| 14 | Requests while the library is closed | Students book up to 7 days ahead from anywhere, only for days and times when the library is open; Phase 1 counts users checking the app while the library is closed (Winter/Summer Sat–Sun) | "There will be no requests while campus is closed, and if there are they can automatically be denied" | Accept all requests at any time, accept reads only, or deny all requests while closed? |

The Phase 6 **Load Balancing** notes were written before the current Phase 3 component diagram. The diagram, which includes an HTTPS load balancer from the start, replaces them (see Current Design Decisions).

The Phase 6 **Security** notes (CUNY account verification, SSO, the college's two-factor authentication) agree with Phases 1–3 (R1). Two-factor authentication appears only in Phase 6.

### Phase 5 notes (checked: no conflicts)

- **Database choices:** the PDF now states the split: PostgreSQL (ACID transactions, exclusion constraints) stores confirmed bookings, and Redis (key-value) stores holds before confirmation. This matches R4, R14, D3, and D4 in `src/trade-offs.md`.
- **Entities:** the list is incomplete compared with Phases 1–3, but nothing conflicts. When Phase 5 is written, use the Phase 1 storage estimate (Step 6) and Phase 2 as the field list:
  - **Users** also need role, quota counters, strikes, and push subscription.
  - **Rooms** need a features list (adaptive equipment, whiteboard + markers, smart board, PC, TV/projector), capacity, and status (free, held, booked, occupied, out of service), not only "whiteboard/no whiteboard."
  - **Missing entities** from the Phase 1 estimate: participants, check-ins, notification logs, state/audit events, and waitlist entries.

### Other open items (not highlighted)

- **App name**: "BC Booker" is still temporary. The team will confirm it after the professor's Check-In 4 review. The Phase 3 component diagram still says `(Project_Title_Here)`.
- **Phase 9 roles**: the role table is empty, and the guide also requires a weekly meeting log / progress tracker.
- **Empty or partial phases**: Phases 4, 7, and 8 are empty. Phases 5 and 6 are rough notes (see above).
- **gRPC**: the to-do list asks whether to note gRPC in the diagram or the document.

### Fixes needed in the design PDF

The team has decided these. The PDF text still needs the change. Do not copy the old values into new work.

| Item | Correct value | Where the PDF is wrong |
|---|---|---|
| SSE spelling | "SSE" (server-sent events) | Phase 6 WebSockets note says "WebSocket/SEE gateway" |

### Maturity of each phase

- **Phases 1–3** are the reviewed design (Check-Ins 1–3).
- **Phases 4–8** are early drafts or empty. When a Phase 4–8 note conflicts with Phases 1–3, list it as an open question (as above) instead of deleting it. Phases 1–3 stay the working position until the team decides.

---

## Document Structure

The final report follows the phases in `docs/project-guide.pdf`. Every phase uses the heading format `Phase N: <Title>`, shown below. (The design PDF still uses longer headings for Phases 1 and 2, such as `Problem Statement Document - Phase 1: …`; the Markdown files and the final report use the short format.) The guide's required deliverables for each phase are listed so no section misses one.

### Phase 1
**Heading**: `Phase 1: Understanding & Framing the Problem`
**Guide deliverable**: a one-page problem statement (use case, users, objectives).

1. **What problem are we solving?** A **Problems** bullet list of pain points in the current NMC process, then a **Solution** narrative.
2. **Who are the users?** A `| User Type | Description |` table with: Party Host, Party Member, New Media Center Staff, System Administrator.
3. **What are the main user goals?** Split into **Main Goals** and **Sub-Goals**.
4. **What is the expected scale?** Includes the **Back-of-the-Envelope Calculations**: inputs and assumptions table, schedule and demand table, DAU (normal vs. exams), read/write ratio, QPS and peak concurrency, storage, and bandwidth. Show every formula and step.
5. **Are there any similar systems we can take inspiration from?** A `| System | What it does | Pattern we borrow for BC Booker |` table (e.g., Ticketmaster TTL holds, OpenTable no-show policies, Calendly).

### Phase 2
**Heading**: `Phase 2: Requirement Analysis`
**Guide deliverables**: requirements table (functional + non-functional); requirement priority chart.

1. **Functional Requirements**, grouped: Authentication & Accounts, Room Discovery & Filtering, Party Sessions, Reservation Lifecycle, Waitlist, Quotas & No-Show Penalties, Notifications, Staff Portal, Admin Console.
2. **Non-Functional Requirements**, each with a number tied to Phase 1: consistency, concurrency & burst handling, availability, latency, scalability, fault tolerance, security & privacy, data retention, usability & accessibility, budget.
3. **Prioritization**: `| ID | Requirement | Functional or Non-Functional | What it covers | Priority |` with IDs `R1`, `R2`, … and priorities `P1` (must-have), `P2` (should-have), `P3` (nice-to-have).

### Phase 3
**Heading**: `Phase 3: Conceptual Design and Component Breakdown`
**Guide deliverables**: component diagram; table describing each component.

1. **Diagram**: a high-level component diagram (Mermaid, Excalidraw, or Draw.io) showing clients, load balancer / API gateway, core services (Auth, Room/Search, Party/Reservation, Notification), Redis (cache and TTL holds), message queue, and database.
2. **Component Key** directly below the diagram: `| Component | Responsibility | Communication | Dependencies |`. The guide asks for communication types (API calls, WebSocket, message queue) and dependencies.

### Phase 4
**Heading**: `Phase 4: Deep System Architecture`
**Guide deliverables**: system architecture diagram; explanation of architectural decisions; table comparing chosen vs. alternative approaches.

Cover: the architecture style and why; at least one alternative and why we did not pick it; frontend, backend services, databases/caches, and external services (CUNY SSO, push/email/SMS providers); the path of one user request through the system; how the design would scale to millions of users if needed.

### Phase 5
**Heading**: `Phase 5: Data Design`
**Guide deliverables**: ER diagram; database design document; rationale for design decisions.

Cover: main entities (the PDF lists Users, Rooms, Invite, Booking); the ERD; SQL vs. NoSQL choice with justification; consistency, indexing, partitioning, and backups; trade-offs such as consistency vs. availability.

### Phase 6
**Heading**: `Phase 6: Technology & Communication Decisions`
**Guide deliverables**: communication diagram; table of chosen technologies with alternatives and justification.

Cover: which parts use REST APIs, WebSocket/SSE, or webhooks, and why; data format (e.g., JSON); load balancing, caching, and queues; security (authentication, encryption, role access).

### Phase 7
**Heading**: `Phase 7: Design Evaluation`
**Guide deliverables**: comparison table of design alternatives; written justification paragraphs.

Compare at least two options for each major decision (e.g., SQL vs. NoSQL, monolith vs. microservices, REST vs. WebSocket, pessimistic locking vs. MVCC). Give pros and cons, the final choice, and how to test or validate the design without code (e.g., walking through a concurrency scenario step by step).

### Phase 8
**Heading**: `Phase 8: System Reliability, Security, and Scalability`
**Guide deliverable**: reliability and scalability strategy document.

Cover: failure handling (redundancy, backups); vertical vs. horizontal scaling; security design (authentication, encryption, data privacy); monitoring and logging plan.

### Phase 9
**Heading**: `Phase 9: Team Roles & Collaboration`
**Guide deliverables**: role distribution table; weekly meeting log / progress tracker.

- `| Member | Role | Tasks |` with rows for **Andrew**, **Vanna**, **Emily**, and **Justin**. Roles from the guide: Team Lead, Research Analyst, Diagram & Documentation Lead, Presentation Lead.
- A weekly meeting log.

### Phase 10: Final Report & Presentation

**Written report (10–15 pages)** must include: cover page and team details; problem statement; requirements; architecture and data design; design alternatives and justifications; communication plan; reliability and security considerations; **future enhancements**; references.

**Presentation (10–12 minutes)**: use visuals (architecture diagrams, ERD, flowcharts); **every member speaks**; focus on reasoning, not code. Team notes from the PDF: about 10 minutes of talk and about 5 minutes of questions; walk through scenarios on the diagram step by step ("if you want to do X, this is how it happens"); explain why each choice fits this application.

**Assembling the final report:** after the professor's review, the team converts the design PDF into the Markdown files in `src/`. For the December 21 submission, combine them into one document in this order:

1. Cover page and team details
2. Phases 1–9: `src/phases/phase-1-*.md` through `phase-9-*.md`, with diagrams from `src/diagrams/` embedded in their phases
3. Future enhancements: `src/future-enhancements.md`
4. References: `src/references.md`

Supporting files feed into phases rather than being added whole: `src/trade-offs.md` → Phase 7; `src/meeting-log.md` → Phase 9. `src/concepts/` is not part of the report.

**Length:** the guide recommends 10–15 pages, and the current design PDF is about 34 pages. The team must shorten it when converting. One option is to move detailed calculations into an appendix, but confirm with the professor whether an appendix counts toward the page limit.

**Grading rubric** (from the guide):

| Criteria | Weight |
|---|---|
| Clarity of Problem & Requirements | 10% |
| Depth of Design & Architecture | 25% |
| Data Design & Communication Plan | 15% |
| Design Justifications / Trade-offs | 25% |
| Team Collaboration & Organization | 10% |
| Presentation & Documentation | 15% |

---

## Repository Layout

| Path | Contents |
|---|---|
| `README.md` | Project summary, status, and links |
| `AGENTS.md` / `CLAUDE.md` | Contributor and AI agent instructions (`CLAUDE.md` imports this file) |
| `src/current-system-design.pdf` | Latest design draft (replace on each revision) |
| `src/trade-offs.md` | Log of design decisions: chosen option, alternatives, reasoning, and accepted trade-offs (feeds Phase 7 and the presentation) |
| `src/phases/phase-N-*.md` | One page per phase (1–9). **Placeholders for now**: the PDF stays the source until the team converts each phase after the professor's review. |
| `src/concepts/` | Optional background pages on how the general techniques in the design work (e.g., TTL holds, locking, queues). Phase pages link here instead of repeating them. `src/concepts/README.md` explains the folder and lists possible topics. |
| `src/diagrams/` | Diagrams, named `bcb-<diagram>.svg` (e.g., `bcb-component-diagram.svg`, `bcb-architecture.svg`, `bcb-erd.svg`, `bcb-communication-diagram.svg` for Phases 3–6). Empty for now (`.gitkeep`). |
| `src/future-enhancements.md` | Improvements beyond the current design (required report section, placed after Phase 9) |
| `src/meeting-log.md` | Weekly meeting log: date, attendees, decisions, and next steps (Phase 9 deliverable) |
| `src/references.md` | Every outside source the design cites, grouped by phase (matches the PDF's "References & Sources" section) |
| `docs/project-guide.pdf` | Assignment framework and rubric |
| `docs/example-project.pdf` | Example project from the course |
| `docs/course-notes/` | Course notes and review material from the instructor |
| `.plans/` | Local agent plans (ignored by git) |

---

## Rules for AI Agents

### Always
- Read `docs/project-guide.pdf` and `src/current-system-design.pdf` before drafting or editing any phase.
- Follow the [Sources & Precedence](#sources--precedence) order, and point out any conflict you find.
- Keep yellow-highlighted items marked as undecided. If your work depends on one, say which value you assumed.
- Back every component, database, locking method, or queue with a reason and a trade-off that fits Brooklyn College's scale (~16,000 students) and low budget.
- Show every assumption and arithmetic step in back-of-the-envelope calculations.
- When you add a component to a diagram, add its row to the matching component table and explain how it connects to the existing services.
- Track planning and to-dos in GitHub Issues and the team's GitHub Projects board, not in the repo files. Record what each meeting decided in `src/meeting-log.md`, referring to issues by number (e.g., "Decided #12").
- When you cite a new outside source, add it to `src/references.md`.
- When the team makes or changes a design decision, add or update its entry in `src/trade-offs.md`. Record only reasoning the team stated; mark missing reasoning as "to confirm" instead of inventing it.

### Ask First
- Changing anything in [Current Design Decisions](#current-design-decisions), including database paradigm (SQL vs. NoSQL) and locking strategy.
- Changing capacity assumptions (student count, room count, concurrency, burst size).
- Resolving any [Open Decision](#open-decisions).
- Deleting files, reorganizing directories, or rewriting existing phase sections.

### Never
- Write application source code, boilerplate repositories, or deployment scripts. This is a no-code design project. Mermaid diagrams and brief schema or API sketches that illustrate a design idea are allowed.
- Add expensive enterprise cloud services without comparing them against a free or open-source option suitable for a university budget.
- Invent requirements or team role assignments without team confirmation.
