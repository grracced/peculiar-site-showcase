# Complete Module & Capability Guide

High-level functional overview of the **Cybytez Website & Management Suite**. All modules share unified institutional branding, role-based access control, and a responsive desktop + `390px` mobile design system.

---

## 1. Official School Website & Content Publishing CMS
- **Custom-Branded Public Pages:** Responsive Home, About, Academic Programmes, Admissions, News & Events, Leadership, and Contact pages tailored to the institution's identity.
- **Self-Service Publishing CMS:** Authorized communication staff publish and unpublish news articles, upcoming calendar events, and admissions notices with clean URL slugs and category filters—without editing code.
- **Enquiry Management:** Public contact submissions are rate-limited against spam and routed directly to the staff enquiries workspace.

## 2. Online Admissions & Student Onboarding
- **Multi-Step Online Application:** Guided digital application covering target class, senior department (Science, Art, Commercial), previous academic history, guardian details, and passport upload.
- **Maker-Checker Admissions Review:** Staff review pending applications in a dedicated queue; portal identities and deterministic admission numbers are provisioned only upon formal approval.
- **Bulk Spreadsheet Onboarding:** Validated CSV templates allow rapid migration of existing student rosters across classes and departments.

## 3. Academic Structure & Subject-Teacher Mapping
- **Sessions, Terms & Historical Context:** Roll forward cleanly into new terms and sessions without overwriting or mutating historical enrollments, teaching scopes, or past results.
- **Classes, Departments & Optional Subclasses:** Supports flat junior classes, department-scoped senior classes, and optional A/B/C arms (`JSS 2A`, `JSS 2B`) within one unified model.
- **Subject-Teacher & Class Leadership Matrix:** Assign Subject Teachers, Class Teachers, and Assistant Class Teachers per session; portal workspaces automatically inherit these exact boundaries.
- **Student Progression & Graduation:** End-of-session promotion, repeat placement, and graduation workflows preserve complete multi-year student histories.

## 4. Attendance, Timetable & Homework
- **Daily Attendance & 14-Week Watchlist:** Class teachers mark daily attendance (with school-holiday guards preventing erroneous absences), feeding automatic term attendance summaries and below-75% student watchlists.
- **Clash-Checked Timetables:** School-wide and personal teacher/student timetables with automatic conflict detection against double-booked teachers or periods.
- **Homework & Digital Submissions:** Subject teachers publish class-scoped assignments and review student submissions.

## 5. Computer-Based Testing (CBT) & Live Exam Hall
- **Topic-Grouped Question Banks:** Author and import large subject question banks across Multiple Choice, True/False, Fill-in-the-Gap, Short Answer, and Essay items.
- **Anti-Cheating Pooled Sections:** Define section quotas (e.g., draw 20 questions randomly from a 342-question subject pool per candidate) with shuffled options.
- **Approval & Live Invigilation Studio:** Principal/VP test approval workflow plus live exam-hall controls (Pause Assessment, Stop New Entries, +5m Global Extension, Exam-Hall IP Lock, and interrupted-session reactivation).
- **Resilient Student CBT Runner:** Direct exam-hall login (Admission Number + Surname), countdown timer enforcement, visual question palette, full-screen focus-lock monitoring, and offline answer-queue autosave.
- **Auto-Grading & Result Mapping:** Instant objective scoring, essay marking queue, audited bonus-mark governance, and 1-click mapping into CA or Exam result sheets.

## 6. Result Computation, Report Cards & Analytics
- **Configurable Score Components & Grade Bands:** Define level-specific CA weights, exam weights, and Junior/Senior grading scales.
- **Single Deterministic Calculation Engine:** Powers teacher score sheets, administrative broadsheets, performance analytics, PDFs, and report cards from one consistent calculation pipeline.
- **Editorial Review & Release Lifecycle:** Move subject scores through *Draft* → *Submitted* → *Approved* → *Published* (or *Returned with Reason*), with targeted student Result Holds where needed.
- **Immutable Branded Report Cards & Bulk ZIPs:** Freezes published report cards with conduct ratings and teacher/principal remarks; supports individual PDF downloads and asynchronous full-class ZIP exports.
- **Performance Analytics:** Visualizes class averages, pass rates, grade-tier distributions, subject benchmarks, and at-risk learner watchlists.

## 7. Finance, Bursary & Staff Payroll
- **Fee Structures & Student Ledgers:** Governed term fee schedules generate clear student obligations with oldest-first payment allocation across arrears and current bills.
- **Immutable Payments & Maker-Checker Reversals:** Supports Cash, Bank Transfer, and POS collections, account credits/prepayments, and fee concessions—with database-immutable payment rows and audited reversals.
- **Daily Expenses & Proprietor Remittances:** Bursar records daily expenses and prepares cash remittance batches; Proprietor confirms handovers via maker-checker sign-off.
- **Staff Payroll & Role Confidentiality:** Manage staff bank details and monthly payroll runs with strict server-side confidentiality boundaries between Bursary, Executive view-only oversight, and status-only roles.

## 8. Bookstore Inventory, POS & Pre-Orders
- **Class-Linked Book Groups & Reviewed Pricing:** Organize textbooks by class and package type with controlled retail pricing.
- **Concurrency-Safe POS & Pre-Orders:** Atomic stock deduction prevents overselling; supports payment-ahead family pre-orders, audited sales reversals, and printable receipt/summary PDFs.

## 9. Dedicated Teacher, Student & Parent Portals
- **Teacher Portal:** Focused daily hub showing only assigned classes, subjects, timetable, attendance, homework, CBT studio handoff, and score entry.
- **Student Portal:** Personal timetable, homework, published results, downloadable report-card PDFs, fee balance view, and CBT portal access.
- **Parent / Guardian Portal:** Scoped strictly to linked children—view child attendance, published terminal results, printable report cards, and family fee statements.

## 10. Institutional Governance & Security Plane
- **Append-Only Audit Log:** Tamper-evident institutional activity trail across Staff, Academic, and Finance operations.
- **Time-Bound Special Access:** Temporary, audited privilege grants that expire automatically.
- **Isolated Technical Maintenance:** Strictly separated from routine academic and financial operations so technical administration never mixes with school money or grades.
