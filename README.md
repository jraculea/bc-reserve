# BC Booker

> A real-time study room reservation system for the Brooklyn College Library.
> *BC Booker is a temporary name until the team picks an official one.*

BC Booker is a **system design project** for CISC 3140 (Design and Implementation of Large-Scale Applications, Fall 2026) at Brooklyn College. The project designs a complete system **without writing application code**. It covers requirements, capacity estimates, architecture diagrams, data design, and the trade-offs behind each decision.

**Team:** Andrew · Vanna · Emily · Justin

---

## The Problem

Today, a student who needs a study room must go to the library's New Media Center (NMC) and ask staff in person. Availability is first-come, first-served, and only staff can see which rooms are free. At least 2 students must be present to book. Staff track rooms in Google Sheets, and students sign in with Google Forms.

## The Solution

BC Booker lets students:

- See the real-time status of all 17 study rooms and filter by date, time, length, party size, and features (whiteboard, PC, TV/projector, adaptive equipment).
- Create a **party**, invite classmates, and book a room once at least 1 member confirms.
- Check in at the NMC with their EMPLID. The system cancels the booking if the party does not check in on time and offers the slot to the waitlist.
- Get reminders for invites, confirmations, check-in, and the end of the session.

NMC staff get a live board of all rooms and can check in and book walk-in groups. Administrators manage rooms, roles, and policy values.

### Key design points

| Challenge | Approach |
|---|---|
| Two groups request the same room at the same time | Atomic Redis hold with an expiry time (TTL), so exactly one request wins; a PostgreSQL transaction and exclusion constraint block double-booking even if Redis fails |
| Burst of requests when a new booking day opens | Fast "slot taken" responses from Redis instead of queuing at the database; sized for a 3,000-request burst |
| Students who book and don't show up | 15-minute check-in deadline, automatic cancellation, and no-show strikes (3 per semester → 7-day suspension) |
| University budget | Free, open-source stack (PostgreSQL, Redis, Nginx) on BC-provided hosting or one low-cost server |

---

## Status

| Milestone | Date | Status |
|---|---|---|
| Check-Ins 1–3 | Fall 2026 | ✅ Done |
| Check-In 4: professor review of the current design | Pending | ⏳ In review |
| Design revision based on feedback | After Check-In 4 | — |
| Class presentation | December 9, 2026 | — |
| Final written report | December 21, 2026 | — |

---

## Contents

### Design

- [**Current System Design (PDF)**](src/current-system-design.pdf): the latest draft of the full design, Phases 1–9. Yellow-highlighted text marks decisions the team has not confirmed yet.
- [**Design Trade-offs**](src/trade-offs.md): each major decision, the alternatives we considered, and why we chose what we did.
- [**Phase pages**](src/phases/): one Markdown page per phase. These are placeholders until the team converts the PDF after the professor's review. Together with the [References & Sources](src/references.md), they become the final report.
- [**Future Enhancements**](src/future-enhancements.md): improvements beyond the current design (part of the final report).
- [**Meeting Log**](src/meeting-log.md): weekly record of meetings, decisions, and next steps.
- [**Concepts**](src/concepts/) (optional): background on how the techniques in the design work.

| Phase | Topic | Status in current draft |
|---|---|---|
| 1 | Understanding & Framing the Problem | Drafted, including back-of-the-envelope calculations |
| 2 | Requirement Analysis | Drafted, with prioritized requirements R1–R25 |
| 3 | Conceptual Design and Component Breakdown | Component diagram drafted; component table not started |
| 4 | Deep System Architecture | Not started |
| 5 | Data Design | Rough notes |
| 6 | Technology & Communication Decisions | Rough notes |
| 7 | Design Evaluation | Not started |
| 8 | System Reliability, Security, and Scalability | Not started |
| 9 | Team Roles & Collaboration | Not started |

### Course materials

- [**Project Guide**](docs/project-guide.pdf): the assignment framework, deliverables, and grading rubric.
- [**Example Project**](docs/example-project.pdf)
- **Course notes**
  - [Authentication and Authorization](docs/course-notes/authentication-and-authorization.pdf)
  - [Diagramming Tips](docs/course-notes/diagramming-tips.pdf)
  - [Estimation Cheat Sheet](docs/course-notes/estimation-cheat-sheet.pdf)
  - [List of Databases](docs/course-notes/list-of-databases.pdf)
  - [Network and Protocol](docs/course-notes/network-and-protocol.pdf)
  - Review: [Midterm 1](docs/course-notes/review/midterm-1.pdf) · [Ten System Design Questions](docs/course-notes/review/ten-system-design-questions.pdf)

Course materials were provided by the CISC 3140 instructor and belong to them.

### Contributing

- [**AGENTS.md**](AGENTS.md): how the documents are organized, which decisions are final, and rules for contributors and AI assistants.

---

## References

See [**References & Sources**](src/references.md) for every outside source the design cites.
