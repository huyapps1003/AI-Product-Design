# Modules and core services

**Status:** Proposed (Architecture v1); module codes Confirmed (DL-04, Henry 22 Nov 2026) · **Owner:** Henry
**Cites:** [Architecture v1 § Domains and modules](../00-sources/Global_Campus_OS_Product_Architecture_v1.md#domains-and-modules) · research §05 · DL-04
**Tóm tắt (VI):** 4 bề mặt trải nghiệm, 12 module campus và 8 dịch vụ lõi theo Architecture v1, kèm mã module (DL-04), bằng chứng từ tài liệu GIIS và mức thị trường đã có.

Use these names exactly in navigation and copy. Don't invent new module names or navigation groups.

## Experience surfaces

| Surface | Who | Design status |
|---|---|---|
| Parent app | Parents and guardians | Not started (later, DL-118) |
| Student app | Students | Not started |
| Staff app and web | All staff; the Admin Platform lives inside it (DL-05) | Admin Platform slice designed; module prototypes for Student Directory, Admissions, Classes, Fees, Assessment, Attendance, Cases & Communications, Teaching & Timetable, Staff & HR, Admin Platform, Governance and Conduct & Wellbeing (`screens/`) |
| Leadership views | Principals, Country Directors, group leadership | Not started |

## Campus modules

| `module_code` (DL-04) | Module | Domain | Evidence in GIIS files | Market coverage found |
|---|---|---|---|---|
| `admissions` | Admissions and Enrolment | Learner lifecycle | Transfer policy, Student Pass cases | Most SIS suites, OpenApply. Transfers within a group not found as a feature |
| `student_records` | Student Records | Learner lifecycle | Identity documents kept current | Most SIS suites |
| `careers` | Careers and Universities | Learner lifecycle | AEPP placement, LOR, predicted grades | — |
| `teaching_learning` | Teaching and Learning (includes Academic Allocation and Timetable) | Teaching and assessment | Syllabus, worksheets, timetables. Allocation, timetable and cover designed in the [teaching & timetable dictionary](./teaching-timetable-data-dictionary.md) (DL-131); homework, lesson plans, syllabus and LMS later | Toddle, ManageBac for IB |
| `assessment` | Assessment and Reporting | Teaching and assessment | CBSE eighths, IB 1–7, IGCSE and CLSP scales; re-evaluation in 2 days | IB/Cambridge in international suites; CBSE in Indian ERPs |
| `attendance_conduct` | Attendance and Conduct | Daily operations | 90% and 85% attendance rules, ICA notice after 7 days, gate log. Attendance designed first ([attendance dictionary](./attendance-data-dictionary.md), DL-97); Conduct in the [conduct & wellbeing dictionary](./conduct-wellbeing-data-dictionary.md) (DL-200): behaviour entries and merits, corrective ladder, suspension and expulsion | Common |
| `campus_services` | Campus Services | Daily operations | Bus requests, bookshop, canteen | Common |
| `activities_awards` | Activities and Awards | Daily operations | Clubs, house points, awards | Common |
| `wellbeing` | Wellbeing and Inclusion | Care | Counselling, SEN, child protection restricted to named roles. Designed in the [conduct & wellbeing dictionary](./conduct-wellbeing-data-dictionary.md) (DL-200): referrals, counselling, support profiles and plans, access arrangements, child protection; medical and sick bay later | Veracross, iSAMS |
| `fees_finance` | Fees and Finance | Money | Term billing in 4-month blocks, refund tables 3A and 3B, FPS | Most suites; strong in Indian ERPs |
| `communication_cases` | Communication and Cases | Engagement | Complaint SLAs of 2, 7, 14 and 21 working days. Designed in the [cases & communications dictionary](./cases-communications-data-dictionary.md) (DL-119): Case engine, complaints, messages, announcements, notifications; PTM booking and surveys later | Messaging common; SLA-tracked cases not found |
| `staff_hr` | Staff and HR | People | Staff across campuses and programmes; Child Protection Policy (HB p.210–213); IB training (HB p.138). Designed in the [staff & HR dictionary](./staff-hr-data-dictionary.md) (DL-146): records, contracts, leave, compliance, recruitment, joining and leaving, appraisal, training; payroll stays outside | Central HR in Arbor (UK trusts) |

Platform modules (DL-04): `global_admin` (Global Admin) and `governance` (access review, audit, reports). Both are defined in the [admin platform dictionary](./admin-platform-data-dictionary.md) (DL-165): setup and go-live, module switch-on, sign-in and accounts, roles and access, support sessions, access reviews, purposes, retention and notices. `governance` also holds consent, sharing records, data requests, data incidents and legal holds, and Student Records holds within-year campus transfers ([governance dictionary](./governance-data-dictionary.md), DL-180).

The evidence column is GIIS only. Whether other brands' rules fit the same modules hasn't been researched (OQ-27).

## Shared core services

| Service | What it does (Architecture) |
|---|---|
| Identity and roles | One login per person; role plus scope ([`../04-access/`](../04-access/README.md)) |
| Tenancy and config | The hierarchy and inherited settings ([tenancy and scope](./tenancy-and-scope.md)) |
| Calendar engine | Academic years, terms, events, working week per campus |
| Rules engine | Versioned policies and thresholds |
| Programme packs | Curricula as data: GSG template per board, brand-country version (DL-110; [academic structure](./academic-structure-data-dictionary.md)) |
| Cases and SLAs | One Case object for complaints, appeals, withdrawals, leave over 2 days, Student Pass issues; reused for access requests and reviews (DL-08) |
| Notifications | Email, SMS, WhatsApp Business, push |
| Events and audit | Event log behind every change; immutable audit |

Market note (research §05): group configuration exists in vendors (iSAMS, Arbor); versioned policy rules were not found as a product feature.

## Open

OQ-20 (who owns programme packs and policy templates across brands) · OQ-27 (other brands' systems) · OQ-31 (LMS).
