# Product truth

Canonical, versioned description of what Global Campus OS is: the platform Global Schools Group (GSG) runs for **all of its school brands** (DL-22). The design system (`design-tokens/`, `prompts/`) defines how screens look; these files define what the screens are about. The AI design workflow reads them before it shapes a flow or generates a screen.

**Tóm tắt (VI):** Product truth mô tả Campus OS như những gì đã biết, mỗi phát biểu có nguồn (Known), giả định (Assumed, DL-xx) hoặc câu hỏi mở (Open, OQ-xx). Bằng chứng nằm ở `../research/`; product truth không tự nghĩ ra giải pháp cho các khoảng trống.

## Rules

1. **State what is known, and cite it.** Each statement is Known (with a source or research ID), Assumed (with a DL ID) or Open (with an OQ ID). See [CONVENTIONS.md](./CONVENTIONS.md).
2. **Gaps become open questions, not solutions.** Anything unknown goes to [`08-open-questions/`](./08-open-questions/open-questions.md).
3. **Research is evidence, not truth.** [`../research/`](../research/README.md) never overrides these files. A decision in [`07-decisions/`](./07-decisions/decision-log.md) is how product truth changes.
4. **Scope is every GSG brand.** GIIS is the brand described in most detail; label its facts as GIIS examples. SmartLearn is out of scope.

## Structure

Folders are numbered in reading order: context first, then users, domain, the two cross-cutting models (access, data governance), then design slices, decisions and open questions.

```
product-truth/
├── README.md                  ← you are here
├── CONVENTIONS.md             statuses, IDs, citations, where things go
├── index.json                 machine-readable map for the AI design workflow
├── 00-sources/                canonical source documents (Proposed)
│   ├── Global_Campus_OS_Product_Architecture_v1.md
│   ├── Global_Campus_OS_Employee_Data_Dictionary_v1.md (+ .xlsx)
│   └── Global_Campus_OS_Student_Data_Dictionary_v1.md  merged into 03-domain student dictionary
├── 01-context/                why the product exists and for whom
│   ├── product-brief.md       platform scope, bets, problem, coverage
│   ├── operating-context.md   GSG, 12 brands, countries, entities, systems
│   └── glossary.md            terms to use in screens
├── 02-users/
│   ├── stakeholders.md        user segments and decision-makers across GSG
│   └── roles-personas.md      Admin Platform personas P1–P5 mapped to GA/TM
├── 03-domain/
│   ├── architecture.md           Layer 0: data architecture, AR rules, AP patterns, screen contract
│   ├── objects/                  Layer 1: object registry + cards OBJ-01…OBJ-14
│   ├── modules-and-services.md   surfaces, 12 modules, 8 core services
│   ├── tenancy-and-scope.md      Group › Brand › Brand-country › Campus tree
│   ├── variation-catalogue.md    MC-01…MC-15: what varies, and coverage
│   ├── student-directory-data-dictionary.md  the one student dictionary: students, enrolments, guardians (ST01–ST11)
│   ├── organisation-data-dictionary.md  scope tree, data locations, legal entities, settings (OR01–OR09)
│   ├── admissions-data-dictionary.md  enquiry to enrolment handoff (AD01–AD10)
│   ├── classes-data-dictionary.md  classes, class plan, placement, houses, year-end rollover (CL01–CL07)
│   ├── fees-billing-data-dictionary.md  fee plans, billing accounts, invoices, payments, refunds (FB01–FB17)
│   ├── assessment-data-dictionary.md  schemes, assessments, marks, report cards, appeals, promotion, predicted grades (AS01–AS13)
│   ├── attendance-data-dictionary.md  school days, registers, marks, leave, gate log, thresholds, ICA (AT01–AT10)
│   ├── academic-structure-data-dictionary.md  packs, grade levels, subjects, offerings, years, terms (AC01–AC09)
│   ├── cases-communications-data-dictionary.md  case engine, complaints, messages, announcements, notifications (CC01–CC16)
│   ├── teaching-timetable-data-dictionary.md  teaching groups, assignments, bell schedules, rooms, timetables, dated lessons, cover (TE01–TE13)
│   ├── staff-hr-data-dictionary.md  staff records, contracts, leave, compliance, recruitment, joining and leaving, appraisal, training (E01–E08 refined, HR01–HR18)
│   ├── admin-platform-data-dictionary.md  Person, accounts, access, setup and go-live, data protection settings (A01–A18, PA01–PA10)
│   ├── governance-data-dictionary.md  consent, campus transfers, sharing records, data requests, incidents, legal holds (GV01–GV09)
│   └── conduct-wellbeing-data-dictionary.md  behaviour and merits, corrective actions, suspension, referrals, counselling, SEN support, access arrangements, child protection (CD01–CD06, WB01–WB07)
├── 04-access/                 RBAC models
│   ├── README.md              access paths by actor, constraints, gaps
│   ├── role-catalogue.md      school roles, access roles, undefined families
│   ├── rbac-model.md          six-layer model (DL-16…DL-21; DL-32…DL-38)
│   └── permission-catalogue.md   canonical capabilities and field policies (DL-33)
├── 05-data-governance/        data controller model
│   ├── data-controller-model.md  legal roles, parties, known relationships
│   ├── data-classification.md    Tier 1/2/3
│   └── regulatory-context.md     Singapore, India; other countries open
├── 06-experience/             design slices
│   ├── README.md              slice structure and index
│   └── admin-platform/        brief, scenarios, screen map, flows/, rules-to-ui
├── 07-decisions/decision-log.md   DL-01…DL-50
├── 08-open-questions/open-questions.md   OQ-01…OQ-59
├── _templates/design-slice/   skeleton for a new slice
└── _archive/                  superseded reviews (gap analysis, 18 Oct)
```

## Index

| Folder | File | Answers | Status |
|---|---|---|---|
| 00-sources | [Product Architecture v1](./00-sources/Global_Campus_OS_Product_Architecture_v1.md) | Apps, 12 modules, shared core, roles, workflows, tenancy, data model, tech stack, integrations, security, roadmap (written for GIIS; scope note added) | Proposed |
| 00-sources | [Employee Data Dictionary v1](./00-sources/Global_Campus_OS_Employee_Data_Dictionary_v1.md) ([xlsx](./00-sources/Global_Campus_OS_Employee_Data_Dictionary_v1.xlsx)) | Employee master data, GA/TM access management | Proposed |
| 00-sources | [Student Data Dictionary v1.0](./00-sources/Global_Campus_OS_Student_Data_Dictionary_v1.md) | Student master data, 1 Nov 2026; merged into the [student dictionary](./03-domain/student-directory-data-dictionary.md), which wins | Proposed (merged) |
| 01-context | [product-brief.md](./01-context/product-brief.md) | Who runs it, for whom, bets, problem, how much product truth covers | Known / Proposed |
| 01-context | [operating-context.md](./01-context/operating-context.md) | GSG structure, brands, countries, entities, systems in use | Known (labelled) |
| 01-context | [gsg-landscape.md](./01-context/gsg-landscape.md) + [gsg-footprint.json](./01-context/gsg-footprint.json) | All 62 public campuses by brand, brand-country and data location; source systems; GIIS authority seed; transfer types; sample scope nodes | Known (public list) / Open |
| 03-domain | [samples/](./03-domain/samples/README.md) | Synthetic record sets the object cards point to (`sample:`): students across GIIS and five other brands, and the organisation tree | Synthetic |
| 01-context | [glossary.md](./01-context/glossary.md) | Terms for organisation, access and data protection | Living |
| 02-users | [stakeholders.md](./02-users/stakeholders.md) | Seven user segments, decision-makers, observations | Known (desk research) |
| 02-users | [roles-personas.md](./02-users/roles-personas.md) | Admin Platform personas P1–P5, access role catalog A06, capability matrix | Confirmed (DL-02) |
| 03-domain | [modules-and-services.md](./03-domain/modules-and-services.md) | Surfaces, modules with codes, core services, market coverage | Proposed / Confirmed (DL-04) |
| 03-domain | [architecture.md](./03-domain/architecture.md) | **Layer 0 for design:** global vs cell, scope tree, Person, ownership, governance records, rules AR-01…AR-14, patterns AP-01…AP-14, screen request contract | Confirmed (DL-39…DL-46) |
| 03-domain | [objects/](./03-domain/objects/README.md) | **Layer 1 for design:** object registry OBJ-01…OBJ-24 and 14 object cards | Confirmed structure (DL-43, DL-46) |
| 03-domain | [tenancy-and-scope.md](./03-domain/tenancy-and-scope.md) | Scope tree with Brand and Brand-country, legal entity beside it, what each level owns | Confirmed (DL-40, DL-41) / Open |
| 03-domain | [variation-catalogue.md](./03-domain/variation-catalogue.md) | MC-01…MC-15 mapped to product truth | Known |
| 03-domain | [student-directory-data-dictionary.md](./03-domain/student-directory-data-dictionary.md) | The one student dictionary (merged with v1.0, 9 Nov 2026): student, enrolment, guardian, documents, identifiers; field tiers and visibility | Proposed / Assumed (DL-23…DL-27) / Confirmed (DL-28…DL-31) |
| 03-domain | [organisation-data-dictionary.md](./03-domain/organisation-data-dictionary.md) | Scope tree nodes, brands, brand-countries, campuses, segments, data locations, legal entities, campus operators, inherited settings | Proposed / Confirmed (DL-39…DL-41) / Assumed (DL-47…DL-50) |
| 03-domain | [admissions-data-dictionary.md](./03-domain/admissions-data-dictionary.md) | Admissions pipeline: enquiry, application, documents, assessment, capacity, offer, contract, admission fees, Student Pass/MOE case, enrolment handoff | Proposed / Assumed (DL-56…DL-61) |
| 03-domain | [classes-data-dictionary.md](./03-domain/classes-data-dictionary.md) | Classes: class per campus × offering × grade × year, class plan (seat limit source), class teacher, placement and class moves, houses, year-end rollover | Proposed / Confirmed (DL-70…DL-76) |
| 03-domain | [fees-billing-data-dictionary.md](./03-domain/fees-billing-data-dictionary.md) | Fees & Billing: fee types and plans, billing periods, payers and family accounts, billing runs, invoices, discounts, payments, reminders, refunds, long-leave pause, FPS, parent view | Proposed / Confirmed (DL-77…DL-86) |
| 03-domain | [assessment-data-dictionary.md](./03-domain/assessment-data-dictionary.md) | Assessment & Report Cards: scheme templates and brand-country schemes, assessments, mark sheets, marks, grades, report cards, appeals, promotion decisions, predicted grades | Proposed (DL-87…DL-95 Confirmed) |
| 03-domain | [attendance-data-dictionary.md](./03-domain/attendance-data-dictionary.md) | Attendance: school days per offering, registers and day marks, corrections, leave requests, gate log, thresholds and early warnings, ICA review Cases, attendance % for Assessment | Proposed (DL-97…DL-107 Confirmed) |
| 03-domain | [academic-structure-data-dictionary.md](./03-domain/academic-structure-data-dictionary.md) | Academic structure: programme packs (GSG template, brand-country version), grade levels and bands, pack subjects, offerings per campus, year templates, academic years and terms per campus × offering, offered subjects with choice groups; read by every module | Proposed (DL-109…DL-117 Confirmed) |
| 03-domain | [cases-communications-data-dictionary.md](./03-domain/cases-communications-data-dictionary.md) | Cases & Communications: case types and brand-country case policies, the shared Case with working-day deadlines, escalation, approvals and timeline; complaints and feedback; staff ↔ guardian messages; announcements; notification templates, delivery log and preferences | Proposed (DL-119…DL-130 Confirmed) |
| 03-domain | [teaching-timetable-data-dictionary.md](./03-domain/teaching-timetable-data-dictionary.md) | Teaching & Timetable: teaching groups (class and cross-class), members, teaching assignments and load, academic responsibilities, period plans, bell schedules, rooms, versioned timetables with clash checks, dated lessons, teacher absences and cover | Proposed (DL-131…DL-145 Confirmed) |
| 03-domain | [staff-hr-data-dictionary.md](./03-domain/staff-hr-data-dictionary.md) | Staff & HR: employee profile and employments (refines Employee DD E01–E08), departments, positions, line managers, contract terms, staff leave and balances (feeds Teaching's absence), compliance items and status, vacancies, candidates and offers, joining and leaving checklists, appraisal, training | Proposed (DL-146…DL-164 Confirmed) |
| 03-domain | [admin-platform-data-dictionary.md](./03-domain/admin-platform-data-dictionary.md) | Admin Platform: Person, accounts and sign-in, grants, memberships, roles and templates, special access, campus setup and go-live, module switch-on, settings, purposes, retention, notices, access reviews (A01–A18, R01–R03, F01, PA01–PA10) | Proposed (DL-165…DL-179 Confirmed) |
| 03-domain | [governance-data-dictionary.md](./03-domain/governance-data-dictionary.md) | Governance: consent topics, requests and records; within-year campus transfers with handover lists; sharing records; data requests; data incidents; legal holds (GV01–GV09; OBJ-17, OBJ-18, OBJ-37, OBJ-38) | Proposed (DL-180…DL-189 Confirmed) |
| 03-domain | [conduct-wellbeing-data-dictionary.md](./03-domain/conduct-wellbeing-data-dictionary.md) | Conduct & Wellbeing: behaviour categories and corrective ladder, behaviour entries and merits, corrective actions, suspension and expulsion (DISCIPLINE case); referrals, counselling sessions, support profiles and plans, access arrangements, child protection concerns and designated persons (CD01–CD06, WB01–WB07; OBJ-21, OBJ-22, OBJ-39) | Proposed (DL-200 Confirmed; DL-201…DL-210 Assumed) |
| 04-access | [README.md](./04-access/README.md) | Access paths by actor, constraints, research gaps | Mixed |
| 04-access | [role-catalogue.md](./04-access/role-catalogue.md) | All role names and the families with none | Known / Assumed / Open |
| 04-access | [rbac-model.md](./04-access/rbac-model.md) | Six layers, evaluation algorithm, v1 scope, screen impact | Assumed; changes Confirmed (DL-32…DL-38) |
| 04-access | [permission-catalogue.md](./04-access/permission-catalogue.md) | **Canonical** capabilities, field policies, capability sets | Confirmed (DL-33) |
| 05-data-governance | [data-controller-model.md](./05-data-governance/data-controller-model.md) | Legal roles, parties, relationships, flows needing an answer | Known / Open |
| 05-data-governance | [data-classification.md](./05-data-governance/data-classification.md) | Sensitivity tiers and design rules | Known / Assumed |
| 05-data-governance | [regulatory-context.md](./05-data-governance/regulatory-context.md) | SG and IN rules, timeline, regulators | Known (secondary legal) |
| 06-experience | [README.md](./06-experience/README.md) | Slice structure, slice index, how a screen is designed | Living |
| 06-experience | [admin-platform/](./06-experience/admin-platform/README.md) | v1 design slice: brief, scenarios, screen map (SCR-…), flows S1–S5, rules to UI | Proposed (v1 scope DL-118) |
| 07-decisions | [decision-log.md](./07-decisions/decision-log.md) | Every decision, its status and evidence | Living |
| 08-open-questions | [open-questions.md](./08-open-questions/open-questions.md) | Everything not yet known | Living |

## How the AI design workflow uses this folder

| Task | Read, in order |
|---|---|
| **Generate a screen** | `prompts/system.md` → `03-domain/architecture.md` (Layer 0) → the object cards in `03-domain/objects/` the screen shows (Layer 1) → the slice in `06-experience/<slice>/` (screen map → flow → rules to UI → sample data) → `01-context/glossary.md` → `03-domain/variation-catalogue.md` → OQ IDs the screen touches |
| **Screen touches access or permissions** | add `04-access/permission-catalogue.md`, `04-access/rbac-model.md` |
| **Screen touches several brands, countries, consent or sensitive data** | add `03-domain/tenancy-and-scope.md`, `05-data-governance/`, and the research file |
| **Shape product truth** (brief, persona, scenario, decision) | the research file first, then `01-context/` → `05-data-governance/`, then add DL or OQ entries |
| **Start a new design slice** | `06-experience/README.md` → copy `_templates/design-slice/` |
| **Review a design** | `08-open-questions/` (is anything open being shown as settled?), `07-decisions/` (Assumed vs Confirmed), research §10 |

The same routes are in [`index.json`](./index.json) for tools and prompts that load files programmatically.
