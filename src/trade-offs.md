# Design Trade-offs

This file records each major BC Reserve design decision: what we chose, what we compared it against, why we chose it, and what we give up. It supports **Phase 7: Design Evaluation** and the presentation. The rubric gives 25% to "Design Justifications / Trade-offs."

**How to use this file**

- Each entry lists the part of `current-system-design.pdf` it comes from. If the PDF and this file disagree, the PDF wins; update this file.
- Only record reasoning the team has stated. If the reason is missing, write **"Reasoning to confirm"** instead of guessing.
- The **"In one sentence"** line in each entry is for slides and for answering questions at the presentation.

---

## Summary

| # | Decision | Chosen | Main alternative | Deciding factor | Status |
|---|---|---|---|---|---|
| D1 | Availability target | ≤ 60 min downtime/week normal; ≤ 15 min/week exams | 99.9% / 99.95% | Each budget matches a system value: the 1-hour RTO and the 15-minute check-in window | Decided |
| D2 | Outage protection | Pause check-in deadlines and strikes during outages | Standby server (RTO ≤ 15 min) | Low budget | Decided |
| D3 | Booking database | PostgreSQL (relational, ACID) | Key-value store | Constraints that block double-booking | Decided |
| D4 | Slot holds under burst load | Atomic Redis hold with TTL | Locking rows in the database | Fast "slot taken" rejection for a 3,000-request burst | Decided |
| D5 | Availability reads | Redis cache | Query the database every time | Read-heavy traffic | Decided |
| D6 | Deployment size | One database, stateless app servers | Sharded or distributed database | ~0.16 GB of data and ~50 QPS design load | Decided |
| D7 | Payments (required design area) | Quotas and no-show strikes | Booking fees or deposits | Charging students would likely go against library policy | Decided |
| D8 | Sign-in | CUNY SSO, verified BC email as fallback | Own username/password accounts | No passwords stored | Decided |
| D9 | Notification channels | Web Push default, SMS opt-in only | SMS for everyone | SMS cost | Decided |
| D10 | Rate limiting | Per authenticated account | Per IP address | Many students share one campus IP | Decided |
| D11 | Data retention | 1 year | 5 years | Privacy (both sizes are small) | Decided |
| O1 | Locking method in the database | Pessimistic locking | MVCC | — | **Open** |
| O2 | Waitlist order | FIFO queue | Priority queue (fewest weekly hours first) | — | **Open** |
| O3 | SMS provider | Twilio | Telnyx | — | **Open** |
| O4 | Live availability updates | Push within 2 s (WebSocket/SSE) | Refresh on page load only | — | **Open** |
| O5 | When a slot is locked | On select | On view | — | **Open** |
| O6 | Requests while the library is closed | Accept (book from anywhere, 7 days ahead) | Deny | — | **Open** |

---

## Decided

### D1. Availability target

- **Chosen:** a weekly **downtime budget** measured in open hours only, because the system has no users while the library is closed:
  - **Normal weeks: ≤ 60 minutes of downtime per week.** This matches the recovery time objective (RTO ≤ 1 hour, the longest time allowed to restore service), so the system can absorb one full worst-case recovery per week.
  - **Exam weeks: ≤ 15 minutes of downtime per week.** This matches the 15-minute check-in window. During exams, demand is highest and a missed check-in costs a group its room.
- **Why minutes first:** the minutes stay the same every semester. The percentage changes because Winter/Summer has fewer open hours:

  | Budget | Spring/Fall (67.25 h = 4,035 min/week) | Winter/Summer (33.75 h = 2,025 min/week) |
  |---|---|---|
  | 60 min (normal) | 1 − 60 ÷ 4,035 ≈ **98.5%** | 1 − 60 ÷ 2,025 ≈ **97.0%** |
  | 15 min (exams) | 1 − 15 ÷ 4,035 ≈ **99.63%** | 1 − 15 ÷ 2,025 ≈ **99.26%** |

- **Alternative:** **99.9% / 99.95%**, typical default targets for large-scale applications with strong consistency. In Spring/Fall, they allow about 4 minutes (4,035 × 0.001) and about 2 minutes (4,035 × 0.0005) of downtime per week. These defaults are not tied to any value in BC Reserve.
- **Trade-off we accept:** 98.5% looks weaker on a slide than the typical 99.9%. We chose a number our recovery plan can actually meet. Option A (D2) means students are not penalized during that downtime, and staff switch to a printed schedule and a manual log.
- **In one sentence:** "Each downtime budget matches a real value in the system: one full recovery (1 hour) in a normal week, and one check-in window (15 minutes) in an exam week."
- **Source:** Phase 2, NFR "Availability" and "Fault tolerance"; R17, R20.

### D2. Outage protection: pause deadlines instead of buying a standby server

- **Chosen (Option A):** While the system is down, check-in deadlines pause and the system records no no-shows or strikes. Staff use the printed schedule. When service returns, the periodic database sweep applies the paused deadlines.
- **Alternative (Option B):** A standby server with database replication, so service returns within 15 minutes (RTO ≤ 15 min) during exams.
- **Why:** D1 allows 15 minutes of exam downtime per week, but the recovery time objective (RTO, the longest time allowed to restore service) is 1 hour. One failure could use 4 times the weekly budget. Option B closes that gap by adding hardware, which goes against our free/low-cost budget (R19). Option A closes it with a policy, so a long outage cannot punish students who did nothing wrong. It reuses parts the design already has: durable timers, the database sweep, and the staff paper fallback.
- **Trade-off we accept:** a long outage still interrupts booking and live availability. Option A protects students from penalties, not from the outage itself.
- **In one sentence:** "Instead of paying for a standby server, we pause check-in deadlines during outages, so downtime never turns into unfair strikes."
- **Source:** Phase 2, NFR "Availability" and "Fault tolerance"; R6, R17, R19, R20.

### D3. PostgreSQL for bookings

- **Chosen:** PostgreSQL. Every booking commit is an ACID transaction, and an exclusion constraint on room + time range rejects any overlap. The same transaction checks quota and cooldown.
- **Alternative:** A key-value store. The Phase 5 notes considered it for short-lived booking data, because holds and no-shows do not all need permanent storage.
- **Why:** Booking data is structured, and a database constraint blocks double-booking even if every other safeguard fails. The Phase 1 numbers show one relational database is enough: about 0.16 GB after one year and no need for sharding.
- **Trade-off we accept:** a single relational database is harder to scale horizontally than a key-value store. Our data volume makes that cost irrelevant.
- **In one sentence:** "The database itself refuses an overlapping booking, so double-booking is impossible even if every other layer fails."
- **Source:** Phase 1, Step 6 and Summary; Phase 2, NFR "Consistency", R14; Phase 5 notes.

### D4. Redis holds with a TTL for the booking burst

- **Chosen:** An atomic Redis "set if not exists, with expiry" operation places the hold on a slot. Exactly one request wins each slot. All others get an immediate "slot taken, join the waitlist?" response.
- **Alternative:** Send every request to the database and let it lock rows.
- **Why:** At 8:00 AM during exams, up to 3,000 students may request about 90 sessions within 1–5 seconds, so at least 85% of requests must fail. Rejecting them in memory is fast. Queuing them at the database causes timeouts. Ticketmaster uses the same pattern: a temporary hold with a TTL (time to live) and early rejection when demand is far above supply.
- **Trade-off we accept:** if Redis fails, active holds are lost and users must retry. The PostgreSQL constraint (D3) still prevents double-booking.
- **In one sentence:** "Redis decides the winner in memory in milliseconds; PostgreSQL is the final safety net."
- **Source:** Phase 1, Step 5 and §5 (Ticketmaster); Phase 2, NFR "Concurrency & burst handling", "Fault tolerance"; R4, R15.

### D5. Cache room availability in Redis

- **Chosen:** Serve availability searches from a Redis cache (~347 KB).
- **Alternative:** Query PostgreSQL for every search.
- **Why:** The system is read-heavy. For example, on a normal Mon–Thu, about 64,000 reads and about 465 writes. Caching keeps the database focused on correct writes and meets the search target (p95 < 300 ms).
- **Trade-off we accept:** the cache can be briefly out of date. A student may see a slot as free that was just taken. The hold (D4) and the database constraint (D3) still reject the booking, and the student is told the slot is taken.
- **In one sentence:** "Reads come from memory; writes are always checked against the source of truth."
- **Source:** Phase 1, Step 3 and Step 6; Phase 2, NFR "Latency".

### D6. One database, stateless app servers

- **Chosen:** One PostgreSQL instance. Application servers keep no session state, and an HTTPS load balancer sits in front of them from the start (Phase 3 component diagram), so the team can add servers when load grows. The Phase 6 notes ("load balancing is not a major concern") were written before the current component diagram, which replaces them.
- **Alternative:** A sharded or distributed database from the start.
- **Why:** The design load is about 720–750 concurrent users and about 50 QPS, and the data is about 0.16 GB per year (about 0.62 GB even with 5-year retention). Sharding would add cost and complexity with no benefit at this scale.
- **Trade-off we accept:** the database is a single point of failure. Backups with point-in-time recovery (RPO ≤ 15 min, RTO ≤ 1 h) and D2 cover this.
- **In one sentence:** "Our entire first year of data fits in under 200 MB, so one database is enough; app servers can still be added if traffic grows."
- **Source:** Phase 1, Summary; Phase 2, NFR "Scalability", "Fault tolerance"; Phase 3 component diagram.

### D7. Payments: quotas and no-show strikes instead of fees

- **Context:** Our assigned project, "Ticket Booking System," lists **payments** as a required main design area. In ticket booking, payment does two jobs: it **commits** the buyer to the reservation, and it makes a no-show **cost** the buyer something.
- **Chosen:** No charges. Two mechanisms do those two jobs instead:
  - **Quotas** limit how much one student can reserve (current draft: 2 bookings per day, 8 booked hours per week; the values are still open).
  - **No-show strikes** make a no-show cost something: 3 strikes in one semester → a 7-day booking suspension.
- **Alternatives:** A booking fee, or a refundable deposit that is kept on a no-show.
- **Why:** Study rooms are a free library service, and charging students for bookings would likely go against library policy. OpenTable shows that strikes and account restrictions reduce no-shows without charging users.
- **Trade-off we accept:** losing booking access is a weaker deterrent than losing money.
- **In one sentence:** "Payments in ticketing exist to make people commit and show up; we get the same effect with quotas and strikes, because a free library service can't charge students."
- **Source:** Professor's project list (Ticket Booking System design areas); Phase 1, §5 (OpenTable); Phase 2, FR "Quotas & No-Show Penalties (alternative to payments)"; R9, R10.

### D8. CUNY single sign-on

- **Chosen:** Students sign in with CUNY Login (SSO). The system receives name, BC email, and EMPLID, and stores no passwords. Fallback if BC IT does not grant SSO access: a verified @bcmail.cuny.edu account plus EMPLID.
- **Alternative:** BC Reserve's own username/password accounts.
- **Why:** BC Reserve stores no passwords, and it uses the college's existing two-factor authentication and security standards. Only enrolled BC students can book.
- **Trade-off we accept:** the system depends on BC IT approval, so the design keeps the email-verification fallback.
- **In one sentence:** "Students log in the way they already do for CUNY, and we never store a password."
- **Source:** Phase 2, FR "Authentication & Accounts"; Phase 6 notes (Security); R1.

### D9. Web Push by default, SMS opt-in only

- **Chosen:** Web Push is the default channel, plus email. SMS is opt-in and only for time-critical messages (check-in reminders, waitlist offers).
- **Alternative:** SMS for every notification.
- **Why:** A booking produces about 14 notifications, and most go out as free Web Push. Opt-in SMS alone could cost about $46.80–$97.11 per month in the worst case.
- **Trade-off we accept:** students who block push notifications and do not opt in to SMS may miss time-critical alerts. Email still reaches them.
- **In one sentence:** "Free push notifications do most of the work; we only pay for SMS when a student asks for it."
- **Source:** Phase 1, Step 8; Phase 2, FR "Notifications", NFR "Budget"; R8, R23.

### D10. Rate limiting per account

- **Chosen:** Rate limits apply to each authenticated student account. Unauthenticated traffic gets a high per-IP limit.
- **Alternative:** Rate limits per IP address only.
- **Why:** Many students on campus share the same public IP address. Per-IP limits would throttle all of them together.
- **Trade-off we accept:** unauthenticated traffic is only loosely limited.
- **In one sentence:** "We limit students, not the campus Wi-Fi."
- **Source:** Phase 2, NFR "Security & privacy".

### D11. One-year data retention

- **Chosen:** Keep reservation history for 1 year, then delete or anonymize it for usage statistics.
- **Alternative:** Keep 5 years of history.
- **Why:** Student records fall under FERPA, so keeping less personal data lowers privacy risk. Storage is not the deciding factor: 0.16 GB versus 0.62 GB both fit easily.
- **Trade-off we accept:** less history for long-term usage analysis (R25). Anonymized statistics cover most of that need.
- **In one sentence:** "Storage would allow 5 years; privacy says keep 1."
- **Source:** Phase 1, Step 6; Phase 2, NFR "Data retention"; R22.

---

## Open

Each of these needs a team decision. When one is decided, move it to the Decided section.

### O1. Pessimistic locking vs. MVCC

- **Current text:** pessimistic locking, "(or MVCC?)", in R14.
- **Options:** Pessimistic locking makes a transaction lock rows before it changes them, so other transactions wait. MVCC (multi-version concurrency control) lets transactions read a snapshot without waiting and detects conflicts at commit.
- **Reasoning to confirm.**
- **Source:** Phase 2, R14.

### O2. FIFO vs. priority waitlist

- **Current text:** simple FIFO queue.
- **Option:** a priority queue that favors parties with the fewest weekly booked hours.
- **Known cost of the option:** it changes the planned quotas and needs a way to track sessions that end early.
- **Source:** Phase 2, FR "Waitlist"; R11.

### O3. Twilio vs. Telnyx for SMS

- **Twilio:** about $0.0083 per message, about $97.11/month worst case.
- **Telnyx:** about $0.004 per message, about $46.80/month.
- **Reasoning to confirm:** the PDF says the choice depends on user needs and service costs.
- **Source:** Phase 1, Step 8; Phase 2, NFR "Latency".

### O4. Live availability updates: push vs. refresh on page load

- **Phases 1–3:** open pages update within 2 s without a refresh (R13, P2 should-have). Bandwidth includes 8 Mbps for live updates, and the Phase 3 diagram has a WebSocket/SSE gateway.
- **Phase 6 notes:** WebSockets are unnecessary because live updates are not an important feature and the app needs little back-and-forth. If a room becomes unavailable, the user learns on the next page load and returns to room selection.
- **Options:** WebSocket (two-way); SSE (server-sent events, one-way from server to client); refresh on page load only.
- **Reasoning to confirm.**
- **Source:** Phase 1, Step 7; Phase 2, FR "Room Discovery & Filtering", NFR "Latency", R13; Phase 3 diagram; Phase 6 notes.

### O5. When a slot is locked: on select vs. on view

- **Phases 1–3:** the hold starts when the host selects a room and slot (R4).
- **Phase 6 notes:** a lock is put on rooms "currently being view/reserved."
- **Reasoning to confirm.**
- **Source:** Phase 2, FR "Reservation Lifecycle", R4; Phase 6 notes.

### O6. Requests while the library is closed

- **Phases 1–3:** students book up to 7 days ahead from anywhere. Phase 1 counts users checking the app while the library is closed.
- **Phase 6 notes:** there are no requests while campus is closed, and any that arrive can be denied automatically.
- **Options:** accept all requests at any time; accept reads only; deny all requests while closed.
- **Reasoning to confirm.**
- **Source:** Phase 1, Step 4 (Winter/Summer Sat–Sun); Phase 2, FR "Room Discovery & Filtering"; Phase 6 notes.

Other undecided values (hold length, check-in window, strike attribution, quotas, reminders, budget cap) are listed in the Open Decisions section of `AGENTS.md`. Add them here once the team compares options for them.
