# Architecture, Security & Data Integrity

High-level conceptual overview of how **Cybytez Website & Management Suite** is architected for institutional security, data integrity, and real-world network reliability. *(Implementation source code and infrastructure credentials are intentionally omitted.)*

---

## 1. Multi-Surface Runtime Isolation

![System Architecture](../diagrams/system-architecture.svg)

Rather than exposing staff administration, public visitors, and exam-hall workstations on a single shared session context, the platform separates traffic across isolated runtime surfaces:

- **Public & Family Surface:** Serves the official school website, online admissions form, and Student/Parent portals using least-privilege portal data access.
- **Staff Administration Surface:** Serves leadership, academic, communications, bookstore, and bursary workflows under isolated staff authentication and session cookies.
- **Dedicated CBT / Examinations Surface:** Isolates high-concurrency student exam sessions and staff invigilation/authoring flows so student exam terminals never hold staff administrative credentials.
- **Isolated Technical Control Plane:** Separates rare system maintenance from ordinary institutional accounts, excluding technical identities from school finance, payroll, and academic approvals.

---

## 2. Scoped Authorization & Separation of Duties

![Authorization Flow](../diagrams/authorization-flow.svg)

- **Role + Academic Scope Union:** Holding a staff login is never enough to view or mutate student grades. Subject score entry, CBT authoring, homework, and attendance are dynamically scoped to the teacher's active session/class/department/subject assignments.
- **Maker-Checker Governance:** High-impact institutional actions require two distinct actors—including CBT exam approval before activation, subject result review before whole-school publication, fee structure sign-offs, payment reversals, and Proprietor confirmation of Bursar cash remittances.
- **Executive Financial Boundaries:** Operational bursary mutations are restricted to authorized Bursary staff, while Principals and Proprietors hold read-only financial oversight (plus Proprietor remittance confirmation), preventing accidental ledger edits.

---

## 3. Academic & Financial Immutability

![Academic Architecture](../diagrams/academic-architecture.svg)

- **Historical Context Safety:** Viewing or exporting a previous session or term resolves strictly against that historical scope without changing the school's active session/term or reopening locked records.
- **Single Result Calculation Pipeline:** Continuous Assessments, Exam totals, grade bands, averages, and positions flow through one deterministic server-side service feeding explorer tables, broadsheets, analytics, and PDFs alike.

![Results & Export Pipeline](../diagrams/results-architecture.svg)

- **Frozen Report-Card Snapshots:** Publishing a class's terminal results captures immutable report-card snapshot documents. Even if a school changes its grading bands or subject curriculum two years later, historical student report cards reproduce identically.
- **Append-Only Ledgers:** Payment rows and institutional audit logs enforce append-only integrity at the database layer; corrections create explicit, traceable reversal records rather than overwriting history.

---

## 4. Network Resilience & Operational Reliability

![Conceptual Deployment & Backup Topology](../diagrams/deployment-topology.svg)

- **Fast Server-Rendered Delivery:** Clean server-rendered HTML, modular CSS, and lightweight JavaScript deliver crisp responsiveness on modest smartphones and low-bandwidth mobile networks without heavy SPA bundle downloads.
- **Exam-Hall Continuity:** Active CBT attempts combine server-side timers with client-side answer autosave queues, heartbeat monitoring, and controlled invigilator reactivation when a workstation loses power or Wi-Fi mid-test.
- **Controlled Releases & Off-Site Backups:** Production deployments follow gated release checks paired with automated, integrity-hashed database backups and off-server retention.
