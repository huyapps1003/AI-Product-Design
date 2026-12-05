# Decision log

**Status:** Living document · started 18 Oct 2026 · **Owner:** Henry

**Tóm tắt (VI):** Các giả định đã chọn để thiết kế được ngay, kèm lý do và phương án đã loại. Viết theo dạng dùng thẳng cho case study: bối cảnh → quyết định → lý do → cần ai xác nhận.

Status values: **Assumed** (chosen by design, needs confirmation) · **Confirmed** (stakeholder agreed) · **Superseded**.

**Evidence lines.** Since 25 Oct 2026 an entry may carry an *Evidence* line citing research (`RES-F…`, `MC-…`) and open questions (`OQ-…`). Evidence never changes an entry's status by itself; only a new or superseding DL entry does.

The "Linked" column uses the old flat file numbers: `00` = admin-platform brief, `01` = roles-personas, `07` = rbac-model; `G…` = archived gap analysis.

| ID | Decision | Status | Linked |
|---|---|---|---|
| DL-01 | v1 design scope is the Admin Platform | **Superseded by DL-118** (Henry, 22 Nov 2026) | G1, 00 |
| DL-02 | Personas map to GA/TM constructs, not to new tables | **Confirmed** (Henry, 22 Nov 2026) | G2, 01, Arch Q9 |
| DL-03 | One canonical sample data set based on GIIS campuses; OWIS Singapore is the second sample brand | **Confirmed** (Henry, 22 Nov 2026; OWIS added, answers OQ-33) | G8 |
| DL-04 | R01 module catalog = 12 campus modules + 2 platform modules (a module is what access is granted to; a domain is who owns the data, DL-43) | **Confirmed** (Henry, 22 Nov 2026) | G3 |
| DL-05 | Admin Platform lives inside the staff web app | **Confirmed** (Henry, 22 Nov 2026) | G12 |
| DL-06 | Desktop-first for admins, mobile-first for self-service, approvals and daily teacher tasks | **Confirmed** (Henry, 22 Nov 2026) | G16 |
| DL-07 | Permission evaluation: deny wins, fail closed | **Confirmed** (Henry, 22 Nov 2026) | Decision D08 |
| DL-08 | Access requests and reviews reuse the shared Case object | **Confirmed** (Henry, 22 Nov 2026) | G11, Decision D07, D10 |
| DL-09 | Separation of duties between HR, Global Admin and Module Admin | Assumed | 01 |
| DL-10 | Adopt candidate status enums with fixed colours | **Confirmed** (Henry, 22 Nov 2026) | Decision D15 |
| DL-11 | Tier 1/2/3 = Internal/Confidential/Restricted | **Confirmed** (Henry, 22 Nov 2026) | G10, Decision D13 |
| DL-12 | Rename entity D01–D03 to X01–X03 | **Withdrawn** (Henry, 22 Nov 2026: CONVENTIONS § 3 already separates "Decision D01" from "entity D01") | G13 |
| DL-13 | Account invite timing and suspension cascade | Assumed | Decision D10 |
| DL-14 | Per-member overrides off by default | Assumed | Decision D09 |
| DL-15 | UI language English for the v1 staff web app, per-user locale for dates and numbers, campus time zone; parent-facing languages stay open (OQ-25, OQ-53) | **Confirmed** (Henry, 3 Dec 2026, decision card "As proposed, staff app only") | E01 `preferred_locale` |
| DL-16 | Derived scope is suggestion by default; auto-apply opt-in per module | **Confirmed** (Henry, 22 Nov 2026) | 07, Decision D11 |
| DL-17 | Grants use scope-node hierarchy (Group > Country > Campus) | **Confirmed** (Henry, 22 Nov 2026); refined by DL-35, DL-40 | 07, A03/A04 |
| DL-18 | Relationship-based access for parents via family links, not grants | **Confirmed** (Henry, 22 Nov 2026); refined by DL-28, DL-37 | 07 |
| DL-19 | Record-level ACL for restricted cases and Tier 3 fields | **Confirmed** (Henry, 22 Nov 2026) | 07, Decision D13 |
| DL-20 | Templates have BASE and MODULE categories | **Confirmed** (Henry, 22 Nov 2026) | 07, A08 |
| DL-21 | Time-boxed delegation with reason, max duration, and audit | Assumed | 07 |
| DL-22 | Scope is every GSG brand; GSG operates Campus OS; SmartLearn excluded | **Confirmed** (Henry, 25 Oct 2026) | RES-F01, RES-F02 |
| DL-23 | `student_id` is an immutable UUID, separate from Student ID, board IDs and legacy IDs | **Confirmed** (Henry, 13 Nov 2026) | Student dictionary ST01, ST10 |
| DL-24 | Enrolment and student directory records are effective-dated; history never overwritten | **Confirmed** (Henry, 13 Nov 2026) | Student dictionary ST02 |
| DL-25 | Student–guardian relationship is the directory record; Family Link is created only from a verified relationship | **Confirmed** (Henry, 13 Nov 2026) | Student dictionary ST05, DL-18 |
| DL-26 | Tiers and role visibility for student fields Architecture doesn't classify | **Confirmed** (Henry, 13 Nov 2026) | Student dictionary § Field visibility, DL-11 |
| DL-27 | Candidate enums for the student directory | **Confirmed** (Henry, 13 Nov 2026) | Student dictionary § Candidate enums |
| DL-28 | Parents edit their child's profile as in MyGIIS Profile Update | **Confirmed** (Henry, 30 Oct 2026) | OQ-38, DL-18, HB p.35 |
| DL-29 | Product terms: Class (a group like 7B) and Segment (Pre-Primary…Higher); "Section" not used | **Confirmed** (Henry, 30 Oct 2026) | OQ-40 |
| DL-30 | Teachers see a student's attendance threshold, not the Student Pass behind it | **Confirmed** (Henry, 30 Oct 2026) | OQ-41, DL-11 |
| DL-31 | Student ID is unique across Campus OS and stays the same on campus transfer | **Confirmed** (Henry, 30 Oct 2026) | OQ-36 |
| DL-32 | One Access Registry (Identity and Roles) is the only writer of access definitions and assignments; modules keep no permission tables | **Confirmed** (Henry, 7 Nov 2026) | RBAC review 7 Nov; permission-catalogue |
| DL-33 | `04-access/permission-catalogue.md` is the canonical list of capabilities, field policies and template contents | **Confirmed** (Henry, 7 Nov 2026) | DL-32 |
| DL-34 | Field visibility is expressed as capabilities on field groups, not school roles | **Confirmed** (Henry, 7 Nov 2026) | BR-06, DL-26 |
| DL-35 | TM memberships sit on a scope node, like grants; campus is the default | **Confirmed** (Henry, 7 Nov 2026) | A05, DL-17 |
| DL-36 | Delegation (A16) and Tier 3 type grants (A17) are registry entities and steps in evaluation | **Confirmed** (Henry, 7 Nov 2026) | DL-19, DL-21 |
| DL-37 | The parent path is an alternative path, not a layer; relationship-derived scope removed from Layer 3 | **Confirmed** (Henry, 7 Nov 2026) | DL-18, DL-28 |
| DL-38 | The decision service returns the deciding layer and the source record | **Confirmed** (Henry, 7 Nov 2026) | DL-07 |
| DL-39 | Global layer holds Tier 1 identity, directory index, scope tree, access definitions and de-identified analytics only | **Confirmed** (Henry, 7 Nov 2026) | Arch § System architecture |
| DL-40 | Scope tree Group › Brand › Brand-country › Campus › Segment / Programme offering | **Confirmed** (Henry, 7 Nov 2026) | OQ-14, OQ-17, DL-17 |
| DL-41 | Legal entity and campus operator are effective-dated links; `operating_entity_id` on enrolment, employment and cases | **Confirmed** (Henry, 7 Nov 2026) | OQ-02, OQ-04, MC-03 |
| DL-42 | One Person with Student, Guardian and Employee profiles and one account | **Confirmed** (Henry, 7 Nov 2026) | OQ-35 |
| DL-43 | One writer per entity, per the object registry | **Confirmed** (Henry, 7 Nov 2026) | OQ-44, Employee DD D01 |
| DL-44 | Consent, purpose, sharing record and retention policy are first-class records with empty legal slots | **Confirmed** (Henry, 7 Nov 2026) | OQ-07, OQ-09, OQ-10, OQ-43 |
| DL-45 | Legacy systems are authoritative per field until a cutover date; conflicts are quarantined | **Confirmed** (Henry, 7 Nov 2026) | OQ-44, Student DD D09 |
| DL-46 | Design works through three layers: architecture rules, object cards, slices | **Confirmed** (Henry, 7 Nov 2026) | 03-domain/architecture.md, 03-domain/objects/ |
| DL-47 | Product term for a cell is "Data location" everywhere (staff and parent UI) | **Confirmed** (Henry, 12 Nov 2026) | Organisation dictionary, DL-39 |
| DL-48 | One Scope node record per tree node with typed profiles; nodes close, never move | **Confirmed** (Henry, 12 Nov 2026) | Organisation dictionary OR01, DL-40 |
| DL-49 | Every publicly listed campus is a Campus node, including stage campuses | **Confirmed** (Henry, 12 Nov 2026) | Organisation dictionary OR04, OQ-50 |
| DL-50 | Candidate enums for the organisation tree, legal entities and settings | **Confirmed** (Henry, 12 Nov 2026) | Organisation dictionary |
| DL-51 | The GSG platform team owns the Identity and Roles service and the Access Registry | **Confirmed** (Henry, 12 Nov 2026) | OQ-46, DL-32 |
| DL-52 | The Campus Leader approves a platform-operator or support session into their campus | **Confirmed** (Henry, 12 Nov 2026) | OQ-48, OQ-15 |
| DL-53 | Capability codes follow `module.object.action` in every module | **Confirmed** (Henry, 12 Nov 2026) | OQ-49, DL-33 |
| DL-54 | The academic year decides promotion vs transfer: grade up into a new year is a promotion, any campus move within a year is a transfer | **Confirmed** (Henry, 12 Nov 2026) | OQ-50, DL-49, student dictionary SR-16 |
| DL-55 | One global Person for a guardian; guardian profile held in each child's data location | **Confirmed** (Henry, 12 Nov 2026) | OQ-39, DL-39, DL-42 |
| DL-56 | Enquiry per family; application per child per target (campus × offering × grade × academic year) | **Confirmed** (Henry, 14 Nov 2026) | Admissions dictionary AD01–AD03 |
| DL-57 | Student and Enrolment (OFFERED) are created when an offer is issued | **Confirmed** (Henry, 14 Nov 2026) | Admissions dictionary, ST02 |
| DL-58 | Enquirers and applicants matched to existing Persons via the DL-42 review queue | **Confirmed** (Henry, 14 Nov 2026) | DL-42 |
| DL-59 | Admission rules are set per brand-country or campus, no group default; unset = "Not set", step blocked | **Confirmed** (Henry, 14 Nov 2026) | MC-14, DL-22 |
| DL-60 | SEN evaluation and identity documents stay Tier 3 with their owners; Admissions sees outcome and link | **Confirmed** (Henry, 14 Nov 2026) | DL-30 pattern |
| DL-61 | Seat limit (classes × size, Principal); held seats; manager buffer override, beyond = Principal; waitlist siblings › staff children › completion date | **Confirmed** (Henry, 14 Nov 2026) | OQ-65 |
| DL-62 | Stage-campus promotion needs no extra approval; any other year-end campus change needs both principals | **Confirmed** (Henry, 13 Nov 2026) | OQ-60, DL-54 |
| DL-63 | A year-end move into another brand or country is a new admission, not a promotion | **Confirmed** (Henry, 13 Nov 2026) | OQ-60, OQ-07 |
| DL-64 | A guardian's own contact and address changes apply in every data location; per-child flags stay per child | **Confirmed** (Henry, 13 Nov 2026) | OQ-61, DL-55, DL-28 |
| DL-65 | AEPP is a placement inside a regular enrolment, not a programme offering | **Confirmed** (Henry, 13 Nov 2026) | OQ-45, DL-29 |
| DL-66 | Student card shows a "Medical alert" flag only, no detail | **Confirmed** (Henry, 13 Nov 2026) | OQ-42 |
| DL-67 | Student ID = prefix + year of first admission + global sequence, no campus or brand code | **Confirmed** (Henry, 13 Nov 2026) | OQ-36, DL-31 |
| DL-68 | Students see only their own Tier 1 profile and enrolment | **Confirmed** (Henry, 13 Nov 2026) | OQ-19 |
| DL-69 | The Campus Leader alone approves a Tier 3 type grant (A17); no DPO countersign | **Confirmed** (Henry, 14 Nov 2026) | OQ-47, DL-36 |
| DL-70 | A class is one group per campus × offering × grade × academic year; new records each year; feature area of Academic structure, prefix `classes` | **Confirmed** (Henry, 14 Nov 2026) | Classes dictionary CL01, DL-29 |
| DL-71 | The Principal's class plan (classes × size limit) is the only place the seat limit is set; AD06 reads it; over-limit placement needs the Principal | **Confirmed** (Henry, 14 Nov 2026) | DL-61, CL02 |
| DL-72 | Placement history is the single writer of a student's class; an in-year class move doesn't end the enrolment | **Confirmed** (Henry, 14 Nov 2026) | ST02, SR-16, CL04 |
| DL-73 | Class teacher assignment automatically sets the teacher's data scope to that class (Registry auto-derive); never adds capabilities; Tier 3 excluded | **Confirmed** (Henry, 14 Nov 2026) | DL-16, DL-32, DL-38, CL03 |
| DL-74 | AEPP is only a SUPPORT subject; the student stays in their regular class; AEPP 1/2 are Teaching groups, not classes (narrows DL-65) | **Confirmed** (Henry, 14 Nov 2026) | DL-65, OQ-77 |
| DL-75 | Year-end rollover: one run per campus and year, outcomes from Assessment, Principal approves before it applies (run is per campus × offering × year since DL-96) | **Confirmed** (Henry, 14 Nov 2026) | DL-54, DL-62, DL-63, CL06/CL07 |
| DL-76 | House stays on the enrolment, allocated by Classes and copied forward; each campus sets whether it uses houses | **Confirmed** (Henry, 14 Nov 2026) | OQ-20, OQ-76 |
| DL-77 | Campus OS owns billing (fee plans, invoices, payments, credit notes, refunds); the ERP receives journals only; prefix `fees` | **Confirmed** (Henry, 14 Nov 2026) | Arch § Integrations, § Open questions (build, buy or hybrid) |
| DL-78 | Fee types per brand-country; fee plans per campus × offering × grade(s) × year, versioned, Finance Controller approves; no group default amounts | **Confirmed** (Henry, 15 Nov 2026) | DL-59, FB01–FB03 |
| DL-79 | Billing account = one payer (verified guardian or sponsor) in one brand-country; enrolments linked by share; siblings on one statement; issuer = operating entity | **Confirmed** (Henry, 15 Nov 2026) | DL-25, DL-41, DL-55, FB05/FB06, OQ-85 |
| DL-80 | Invoices only from approved billing runs or defined events; issued invoices never edited, corrected by credit notes | **Confirmed** (Henry, 15 Nov 2026) | FB08–FB10, FB13 |
| DL-81 | Discounts, scholarships, bursaries, waivers are dated adjustments with an approver, shown on the invoice line | **Confirmed** (Henry, 15 Nov 2026) | FB07, OQ-83 |
| DL-82 | Gateway confirmation is the truth online; offline payments recorded with receipt; oldest-first allocation; no card numbers stored; refund bank details masked | **Confirmed** (Henry, 15 Nov 2026) | FB11/FB12, OQ-82 |
| DL-83 | One derived fee status per enrolment (CLEAR, DUE, OVERDUE, PAUSED) for other modules; no automatic sanctions; teachers don't see it | **Confirmed** (Henry, 14 Nov 2026) | OQ-84, AD09 |
| DL-84 | Refunds from a versioned refund rule set per brand-country; approval and deadline on the shared Case; approvers a brand-country setting | **Confirmed** (Henry, 15 Nov 2026) | DL-08, FB14, HB p.240–245, OQ-86 |
| DL-85 | Parents see and pay only accounts they pay or that a payer shared; other guardians see no finance; students never | **Confirmed** (Henry, 14 Nov 2026) | DL-37, DL-68, FB06 |
| DL-86 | Approved long leave pauses billing; billing after withdrawal follows the campus cut-off setting | **Confirmed** (Henry, 15 Nov 2026) | FB16, HB p.237, p.244 |
| DL-87 | GSG platform team keeps a scheme template per board; each brand-country adapts it into versioned assessment schemes; an Academic Supervisor approves each version; prefix `assessment` | **Confirmed** (Henry, 15 Nov 2026) | Arch § Principles (programme packs), § Tenancy, AS01/AS02, OQ-93 |
| DL-88 | Assessments are dated per grade and subject; marks entered per class on a mark sheet (Open → Submitted → Moderated → Locked); after lock only appeal, re-test or correction with reason, each a new version | **Confirmed** (Henry, 15 Nov 2026) | AS06–AS08, Arch § Security |
| DL-89 | Results and grades calculated by the year's scheme version; no manual grade override; descriptors entered as descriptors | **Confirmed** (Henry, 15 Nov 2026) | AS04, AS09 |
| DL-90 | Report card = released snapshot per student and period; coordinator releases per grade; corrections reissue a new version; fee status never checked | **Confirmed** (Henry, 15 Nov 2026) | AS10, DL-83, OQ-94, OQ-95 |
| DL-91 | One appeal round per mark: parent raises in the app within the brand-country window; teacher re-marks via HOD; Examination Board endorses; coordinator sends outcome | **Confirmed** (Henry, 15 Nov 2026) | AS11, HB p.88, p.127, OQ-97, OQ-98 |
| DL-92 | Promotion rule proposes outcomes from results and attendance %; judgment cases wait for a decision; confirmed outcomes go to the Classes rollover; re-tests are RETEST assessments | **Confirmed** (Henry, 15 Nov 2026) | AS05, AS12, DL-75, CL07, OQ-99 |
| DL-93 | Subject teachers: own subjects and classes; class teacher: all subjects of own class; parents: published marks and released report cards of own children; students: own released report cards where the campus allows (extends DL-68) | **Confirmed** (Henry, 15 Nov 2026) | DL-68, DL-73, OQ-96 |
| DL-94 | Predicted grades (IB DP, CBSE 12): teacher enters, coordinator releases, appeal on a Case to the Principal-led committee | **Confirmed** (Henry, 15 Nov 2026) | AS13, HB p.132–133 |
| DL-95 | Missing marks carry a code (ABSENT, APPROVED_ABSENCE, EXEMPT, NOT_ASSESSED); proration needs the Principal; reasons stay in Attendance or Wellbeing | **Confirmed** (Henry, 15 Nov 2026) | AS08, HB p.43, DL-66 |
| DL-96 | Academic year and term dates are set per campus × programme offering (a campus runs several curricula with different starts: GIIS SG CBSE, CLSP, IGCSE in April; IB DP in July); the brand-country keeps a default per curriculum that campuses copy; year-based records (classes, plans, rollover, billing periods, assessment schemes) key on the offering's year; rollover runs per campus × offering × year (narrows DL-75) | **Confirmed** (Henry, 15 Nov 2026) | MC-06, OQ-24, OQ-107, DL-54, DL-70, DL-75, HB p.68, p.109 |
| DL-97 | Attendance is its own module (capability prefix `attendance`); Conduct gets a separate dictionary; team key `attendance_conduct` stays until then | **Confirmed** (Henry, 21 Nov 2026) | AT01–AT10, DL-43, DL-53 |
| DL-98 | School days = weekdays in the term dates of a campus × offering × year minus a non-school-day list Attendance keeps until a calendar engine exists; the % denominator is school days | **Confirmed** (Henry, 21 Nov 2026) | AT01, AT02, DL-96 |
| DL-99 | One day mark per student per school day (PRESENT, LATE, LEFT_EARLY, ABSENT, ON_LEAVE, SCHOOL_ACTIVITY); period registers are a campus setting that derive the day mark | **Confirmed** (Henry, 21 Nov 2026) | AT03, AT04 |
| DL-100 | Registers lock at end of day; later changes are corrections with a reason approved by the coordinator, except changes from approved leave or the gate log | **Confirmed** (Henry, 21 Nov 2026) | AT05, S4 |
| DL-101 | Parents request leave in the app; 1–2 school days → class teacher, more than 2 → Principal with a Case; medical leave needs a certificate on return | **Confirmed** (Henry, 21 Nov 2026) | AT06, HB p.23, p.166 |
| DL-102 | Reception/security keep the gate log; late sign-in sets LATE, an approved out pass sets LEFT_EARLY; devices may feed it later | **Confirmed** (Henry, 21 Nov 2026) | AT07, HB p.23, p.174 |
| DL-103 | Attendance % = days attended ÷ school days from enrolment start; LATE, LEFT_EARLY, SCHOOL_ACTIVITY count as attended, ON_LEAVE (incl. approved leave) doesn't; calculated, never typed | **Confirmed** (Henry, 21 Nov 2026) | AT09 |
| DL-104 | Thresholds are campus rules per student group and period, no group default; projected % warns teacher, coordinator and parent | **Confirmed** (Henry, 21 Nov 2026) | AT08, AT10, DL-30, DL-59 |
| DL-105 | ICA trigger (Student Pass) opens a Tier 3 Case for the Admissions/registrar owner, who files and records the notice; never automatic; teachers never see it | **Confirmed** (Henry, 21 Nov 2026) | AT10, HB p.166–167, DL-30 |
| DL-106 | Other modules read only the attendance summary, never reasons or certificates; fee status never blocks attendance | **Confirmed** (Henry, 21 Nov 2026) | AT09, DL-83, DL-95 |
| DL-107 | Parents see own child's marks, times, leave and % the same day; same-day notice for an unexplained absence | **Confirmed** (Henry, 21 Nov 2026) | AT04, AT10 |
| DL-108 | The attendance minimum applies by student group, not one figure for all: GIIS SG Student Pass 90% per month, others Class 6+ 85% per semester, KG–5 75% per term (HB p.166, which wins over the p.23 "90% for all" wording); values stay campus settings (DL-104) | **Confirmed** (Henry, 21 Nov 2026) | OQ-108, AT08, DL-104 |
| DL-109 | Academic structure is its own dictionary (Academic structure domain, capability prefix `academic`): packs, grade levels, pack subjects, grade bands, year templates, offerings, years, terms, offered subjects; other modules reference it | **Confirmed** (Henry, 22 Nov 2026) | AC01–AC09, DL-43, DL-53 |
| DL-110 | GSG platform team keeps one programme pack template per board (grade levels, grade bands, subjects); each brand-country adapts it into its own versioned pack; campuses run offerings from that version | **Confirmed** (Henry, 22 Nov 2026) | OQ-20 (packs), AC01, DL-87 |
| DL-111 | Pack versions are read-only once published and valid from a named year; a year keeps its pack version | **Confirmed** (Henry, 22 Nov 2026) | AC01, Arch § Programme pack as data |
| DL-112 | Programme offering = campus × brand-country pack × grade range; PLANNED, ACTIVE, PHASING_OUT, CLOSED; one label spelling ("IB DP") | **Confirmed** (Henry, 22 Nov 2026) | AC06, MC-07, DL-65 |
| DL-113 | Academic year PLANNING → PUBLISHED → CURRENT → CLOSED; one CURRENT per offering; closes after rollover; date changes after publishing need a reason and notify Attendance, Fees and Assessment; changes to a published year's or term's dates are approved by the brand-country academic head | **Confirmed** (Henry, 22 Nov 2026) | AC07, DL-96, DL-75 |
| DL-114 | Terms are academic slices inside a year (in order, no overlap); fee billing periods are a Fees concept, not terms | **Confirmed** (Henry, 22 Nov 2026) | AC08, FB04, DL-108 |
| DL-115 | Grade levels are ordered per pack with a next level (possibly in another pack); grade bands are named groups of levels; display labels are a brand-country choice | **Confirmed** (Henry, 22 Nov 2026) | AC02, AC04, DL-75, DL-62 |
| DL-116 | Offered subjects per offering × grade × year with choice groups and min/max; ST03 choices must match; teaching groups and streams stay with Teaching | **Confirmed** (Henry, 22 Nov 2026) | AC09, ST03, OQ-77 |
| DL-117 | Screen terms: a programme pack is shown as **Curriculum** ("CBSE, GIIS Singapore version 2026.1"), a programme offering as **Programme** ("CBSE 1–12 at Punggol"); offering statuses read Opening soon, Open, No new students, Closed. Data names (`pack`, `programme_offering`) unchanged, like Data location vs cell (DL-47) | **Confirmed** (Henry, 22 Nov 2026) | DL-112, AC01, AC06, DL-47 |
| DL-118 | v1 design scope is the staff web app: Admin Platform plus campus modules, one dictionary at a time. Parent app, Student app and Leadership views come later | **Confirmed** (Henry, 22 Nov 2026) | supersedes DL-01; modules-and-services, 06-experience |
| DL-119 | Cases & Communications is one module (`communication_cases`, Engagement domain): Case engine, complaints and feedback, messages, announcements, notifications; capability prefixes `cases` and `comms`; PTM booking, surveys and consent later | **Confirmed** (Henry, 22 Nov 2026, decision card) | CC01–CC16, DL-43, DL-53 |
| DL-120 | One Case engine holds status, owner, deadlines, escalation, approvals and timeline; the owning module keeps the detail, shows its own case list on its own screens and applies the decision; links both ways | **Confirmed** (Henry, 24 Nov 2026: own lists per module, shared engine) | OBJ-10, DL-08, DL-84 |
| DL-121 | GSG defines case types; each brand-country publishes versioned case policies (deadline steps, routing, approvers, escalation); a case keeps the version it started with | **Confirmed** (Henry, 24 Nov 2026) | CC01, CC02, DL-84, DL-110 |
| DL-122 | Case deadlines count office working days (Mon–Fri minus the campus country's public holidays; school vacations count); day 0 = receipt; the clock pauses while waiting for the family | **Confirmed** (Henry, 24 Nov 2026) | CC04, CC09, OQ-130, OQ-131 |
| DL-123 | Complaints follow the brand-country ladder (GIIS SG 2 / 7 / 14 / 21 working days, then CPE, recorded only); a missed deadline moves the case up automatically; compliments and suggestions are feedback items, not cases | **Confirmed** (Henry, 24 Nov 2026) | CC08, HB p.249–250 |
| DL-124 | One case status list (NEW, IN_PROGRESS, WAITING, DECIDED + outcome, APPLIED, CLOSED, WITHDRAWN); Overdue and escalation step are flags beside it; replaces the Case row in rules-to-ui when confirmed | **Confirmed** (Henry, 24 Nov 2026) | OBJ-10, rules-to-ui |
| DL-125 | RESTRICTED case types (ICA review, Student Pass; later child protection, SEN) open only for people named (A15) or holding a type grant (A17); others who see the same queue or module list see a locked row (type, dates, no student or content); never on teacher, class or student screens (DL-30); dashboards show totals | **Confirmed** (Henry, 24 Nov 2026: "shown as a locked row", not hidden) | DL-19, DL-30, DL-69 |
| DL-126 | One shared case timeline, no staff-only notes: families see the whole timeline of family-visible cases; ICA, Student Pass and access types stay staff-only; v1 messages by email | **Confirmed** (Henry, 24 Nov 2026: "one shared timeline", chosen over separate internal notes) | CC07, DL-118 |
| DL-127 | Messages are staff ↔ guardian conversations about one student, within the staff member's data scope; no parent-to-parent; a message can become a case | **Confirmed** (Henry, 24 Nov 2026) | CC10, CC11, DL-73 |
| DL-128 | Announcements target an audience rule (campus, offering, grade, class, house, staff team); wider than own class needs approval; a read acknowledgement is not consent | **Confirmed** (Henry, 24 Nov 2026) | CC12, CC13, OBJ-17 |
| DL-129 | One notification service: modules publish events; templates per brand-country × language × channel; SAFETY / REQUIRED / OPTIONAL, only OPTIONAL can be muted; no Tier 3 in notification text; every send logged | **Confirmed** (Henry, 24 Nov 2026) | CC14–CC16, DL-30 |
| DL-130 | Cases, messages, announcements and the delivery log live in the campus data location; operating entity copied onto the case; group views see counts only; two-campus cases live at the originating campus | **Confirmed** (Henry, 24 Nov 2026) | DL-41, DL-47 |
| DL-131 | Teaching & Timetable is one module (`teaching_learning`, Teaching domain, prefix `teaching`): teaching groups, assignments, academic responsibilities, period plans, bell schedules, rooms (for now), timetables, dated lessons and cover; owns what Employee DD D01–D03 left "External"; homework, lesson plans, syllabus, LMS and automatic generation later | **Confirmed** (Henry, 24 Nov 2026, decision card "Allocation + timetable + cover") | TE01–TE13, DL-43, DL-53 |
| DL-132 | The teaching group is what gets taught: whole-grade subjects are class groups ("7B Mathematics"); chosen subjects get groups across classes ("Grade 7 Hindi (L2)"); streams are classes, electives in them are groups | **Confirmed** (Henry 24 Nov 2026, decision card "Groups as proposed") | TE04, AS07, OQ-77 |
| DL-133 | Group members follow class placement (CL04) and subject choice (ST03); the coordinator splits big choices and places students only into a matching group; history kept | **Confirmed** (Henry 24 Nov 2026, decision card "Automatic, coordinator splits") | TE05, ST03, DL-24 |
| DL-134 | One LEAD teacher per group (plus co-teachers, assistants), effective-dated; a CONFIRMED assignment sets the teacher's data scope to the group's students automatically (DL-73 pattern); no capability, no Tier 3 | **Confirmed** (Henry 24 Nov 2026, decision card "One lead, students automatically") | TE06, DL-73, DL-93, DL-127 |
| DL-135 | Academic responsibilities (level and programme coordinator, head of department, academic supervisor) with band or department route approvals in other modules; they suggest scope, never grant it | **Confirmed** (Henry 24 Nov 2026, decision card "Route approvals, suggest access") | TE07, DL-16 |
| DL-136 | Period plans per offered subject (periods per week, doubles, room type); teacher load = sum of assigned periods; maximum load a campus setting with no group default | **Confirmed** (Henry 24 Nov 2026, decision card "Each campus, no group default") | TE08, DL-59, OQ-149 |
| DL-137 | Bell schedules per campus × segment per year, with assembly-day variants; periods have kinds (teaching, registration, assembly, break, lunch, activity) | **Confirmed** (Henry 24 Nov 2026, decision card "Campus × segment, each year") | TE01, TE02, HB p.22, OQ-147 |
| DL-138 | A timetable is a versioned weekly (or N-day) pattern per campus over one or more programmes; built by hand or imported in v1 with live clash checks; published by the Principal from a school day; each publish a new version | **Confirmed** (Henry 24 Nov 2026, decision card "Versions, Principal publishes") | TE09, TE10, DL-96, OQ-150 |
| DL-139 | Hard clashes (teacher, room or student double-booked; non-teaching period; room out of use; block split) block publishing; soft clashes (load, plan, room type or size, no room, cross-campus gap) need a note | **Confirmed** (Henry 24 Nov 2026, decision card "Hard blocks, soft warns") | TE10 |
| DL-140 | Dated lessons generated from the published timetable for each school day (AT01); one-off changes on the dated lesson with a reason, never on the timetable; feed My day, period registers and cover | **Confirmed** (Henry 24 Nov 2026, decision card "Dated lessons, one-off changes") | TE11, DL-98, DL-99 |
| DL-141 | Teaching keeps a simple room list per campus until Campus Services owns rooms; CL01 `home_room` points at it | **Confirmed** (Henry 24 Nov 2026, decision card "Simple list in Teaching for now") | TE03, CL01 |
| DL-142 | Teachers see their own and any campus timetable; coordinators build within their band; parents and students see their own (apps later, DL-118); Tier 1, campus data location, group sees counts | **Confirmed** (Henry 25 Nov 2026, decision card "Campus-wide for teachers") | DL-47, DL-118 |
| DL-143 | A teacher absence records only that and when a teacher is away (never why); their lessons need cover; the arranger chooses cover, supervision, merge or cancel per lesson | **Confirmed** (Henry 25 Nov 2026, decision card "Never record why, four outcomes") | TE12, TE13, OQ-162 |
| DL-144 | Cover suggestions: free teachers at the campus, group or subject teachers first, then fewest covers this term; nobody at the weekly cover limit (setting); covers counted apart from load | **Confirmed** (Henry 25 Nov 2026, decision card "Fit first, then fairness, limit") | TE13, OQ-164 |
| DL-145 | A confirmed cover gives the cover teacher scope over the group's students for that school day only (to take the register); no capability, no Tier 3, no marks or cases; absent, cover and class teacher told, families only for cancellations | **Confirmed** (Henry 25 Nov 2026, decision card "That day only, register access") | TE13, DL-73, OQ-110, OQ-165 |
| DL-146 | Staff & HR is one module (`staff_hr`, Staff and HR domain, prefix `hr`): staff records and contracts, departments and positions, staff leave, compliance, recruitment, joining and leaving, appraisal and training. It is the home of Employee DD E01–E05, E07, E08 (IDs kept; E06 is OR04). Payroll stays outside | **Confirmed** (Henry, 25 Nov 2026, decision card "Full HR") | staff & HR dictionary; Arch module 12; Teaching's absence (DL-143) waits for leave; OBJ-05/06 still pointed at a Proposed source |
| DL-147 | Campus OS owns the whole staff record from each brand-country's go-live; existing HR systems stop editing staff data and are imported once at cutover; payroll receives changes from Campus OS (E08 feed or re-keyed); pay, bank and tax never enter Campus OS | **Confirmed** (Henry, 25 Nov 2026, decision card "Campus OS owns everything"; chosen over the recommended read-only payroll fields) | staff & HR dictionary; answers Employee DD D01; DL-45 |
| DL-148 | An employee is the Employee profile of a global Person (DL-42); `employee_id` never changes; an employment per legal employer with its own employee number and `operating_entity_id`; concurrent employments allowed | **Confirmed** (Henry, 26 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; Employee DD D02, D03; DL-41, DL-42 |
| DL-149 | One primary campus per active employment (none for group, brand and country office staff); more campuses allowed; a campus change makes the Access Registry grant the position's standard access at the new campus and end it at the old, logged, removable, never Tier 3 (amends BR-06 for campus assignments) | **Confirmed** (Henry, 27 Nov 2026, decision card \"Automatic through the Registry\") | staff & HR dictionary; Employee DD D04, D07, BR-06 |
| DL-150 | Departments per brand-country or campus; positions from a GSG job-family list, named by each brand; two managers per employment: line manager approves leave, appraisal reviewer runs appraisal (same person by default) | **Confirmed** (Henry, 27 Nov 2026, decision card \"Two managers\") | staff & HR dictionary; Employee DD boundaries; TE07 (DL-135) |
| DL-151 | Directory (T1) visible to colleagues at the campus; line manager sees team leave and compliance status, appraisal reviewer sees the appraisals they run; HR sees T2; T3 (identity, work pass, check results, medical certificates) needs an HR capability plus A17; staff edit their own contact details and emergency contacts directly, legal and identity changes need HR to verify | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; DL-11, DL-34, DL-69; Employee DD D13 |
| DL-152 | Contract terms are effective-dated (type, FTE, hours, probation, notice, work pattern); a change is a new term; alerts before fixed-term and probation ends (campus setting); no salary | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; DL-24; DL-59 |
| DL-153 | GSG keeps a leave template per country (types, policies per employee category, statutory minimums); each brand-country adopts it once as a copy and adjusts it, never below the statutory minimum; template updates offered, never automatic | **Confirmed** (Henry, 27 Nov 2026, decision card \"GSG template\") | staff & HR dictionary; DL-59 pattern; entitlements differ by country |
| DL-154 | Staff apply in the staff app (days, half days or periods); line manager approves; the Principal also approves long leave and teachers' leave on school days where the policy says so; delegates approve when the approver is away; sick leave can be reported the same morning | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; Arch Principal approvals; DL-36 delegation |
| DL-155 | Balances are calculated (entitlement pro-rated + carried + adjustments − taken − booked), never typed; HR adjustments need a reason | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; Audit; no spreadsheet balances |
| DL-156 | Approved leave or a sick report creates the Teaching absence (TE12, STAFF_LEAVE) with dates and periods only; the leave type stays with the employee, line manager, Principal and HR; colleagues see "Away" | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; DL-143; answers the "feed automatically" part of OQ-163 |
| DL-157 | A GSG catalogue of compliance item types and requirements per brand-country × position or category (before start or within N days, renewal) | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; Child protection (HB p.210–213); IB training; work passes for non-citizens |
| DL-158 | One compliance status per employee (Cleared, Due soon, Action needed, Not cleared); Not cleared blocks starting, new teaching assignments and cover suggestions and opens an HR case, never suspends or ends employment by itself; missing board qualification only warns; alerts at 90/60/30 days | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; Safety without silent HR actions; partly answers OQ-159 |
| DL-159 | Recruitment: approved vacancy → candidates matched to Persons (DL-58) → stages with independent interview feedback → approved offer → accepted offer creates the employment as PENDING with a joining checklist | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; One pipeline from request to first day |
| DL-160 | Joining and leaving checklists per brand-country × category; leaving lists every assignment, class, responsibility, open case and delegation to hand over; exit review and account disable after the last day | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; BR-10; DL-13 |
| DL-161 | Appraisal: an annual cycle per brand-country following the academic year, with goals, mid-year check-in, self-review, manager review, Principal moderation; rating scales per brand; Tier 2; not linked to pay in Campus OS | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; Arch module 12 "appraisal"; DL-96 |
| DL-162 | Training records (course, provider, hours, certificate) can clear a matching compliance item; staff request, line manager approves; hours targets a brand-country setting | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; Arch module 12 "training"; HB p.138 IB training at workshops |
| DL-163 | A concern about a staff member is a RESTRICTED STAFF_CONCERN case (Designated Person, Principal, named HR and the line manager unless conflicted); suspension shows no reason outside the case, suspends the account and makes the teacher "Away" | **Confirmed** (Henry, 27 Nov 2026, decision card \"Include the line manager\") | staff & HR dictionary; HB p.210–213; DL-120, DL-125; DL-13 |
| DL-164 | HR records live in the data location of the employing entity's country; two countries mean two profiles under one Person; group views counts only | **Confirmed** (Henry, 27 Nov 2026, decision card \"As proposed\") | staff & HR dictionary; DL-39, DL-42, DL-47 |
| DL-165 | Admin Platform scope: setup and go-live, module switch-on, legacy systems register, setting definitions, sign-in and accounts, roles and access, special access, access reviews, purposes, retention, notices; home of Person, A01–A18, R01–R03, F01; new PA01–PA10 | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-166 | Modules switched on per brand-country or campus (Planned, Pilot, Live, Paused, Off); members only where Live or Pilot | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-167 | A campus or brand-country goes live through a setup run (blocking and non-blocking tasks, most checked automatically); brand-country head signs off a CAMPUS_GO_LIVE case | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-168 | Legacy systems register (PA04) per brand × module × field group (changed from brand-country by Henry): system, direction, cutover date, conflict reviewer; brand-country or campus exceptions; a module is Live only when its rows are complete | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-169 | All staff sign in through one GSG-wide identity provider with SSO and MFA (changed from per-brand providers by Henry); brands move onto it (OQ-210); one account per Person, one GSG sign-in identity matched by provider subject, never email | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-170 | Account lifecycle: INVITED from the employment, invite N days before start (DL-13), ACTIVE on first sign-in, SUSPENDED with the employment, DISABLED after the last day; Dormant is a review flag; service accounts for integrations | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-171 | Access arrives three ways through the Registry (automatic from facts, ACCESS_REQUEST case, admin inside the ceiling) and every record keeps its route; scope grant puts a person on a node, module grant is the module ceiling | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-172 | GSG platform team keeps roles, templates and capabilities; published template versions never change; brands don't create roles in v1; overrides stay off (DL-14) | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-173 | Each brand keeps a position → standard template list for DL-149; brand HR proposes, platform team publishes; never Tier 3 | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-174 | Termly access review: one CAMPUS_ATTESTATION case per campus in week 1 of term, due in 10 working days; flagged rows first; undecided rows escalate, never auto-remove | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-175 | Operator sessions (A18): named GSG support engineer, one campus, named modules, purpose and ticket, read-only, max 4 hours, Tier 3 masked, every screen logged; Campus Leader approves (DL-52); break-glass for security only, notice within 24 hours | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-176 | Purposes, retention rules and privacy notices are edited in the Admin Platform with legal fields pending; new Data Protection Lead role per brand-country, no record access by default | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-177 | Setting definitions catalogue (PA06): each key once with owner module, allowed levels, default (empty = Not set) and override policy | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-178 | New Brand Admin role at a Brand node for setup, switch-on, grants and accounts in that brand; definitions stay with Global Admin; second Global Admin approves Brand or Global Admin grants (DL-09) | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-179 | Admin Platform navigation by task: Setup · People and access · Data protection · Audit; staff screens move to Staff & HR; definitions global, assignments and audit in the campus's data location | **Confirmed** (Henry, 28 Nov 2026) | admin platform dictionary |
| DL-180 | Governance scope (full): consent topics, requests and records (OBJ-17); campus transfers with handover lists and sharing records (OBJ-18); data requests, data incidents and legal holds (OBJ-37, OBJ-38); module `governance`, entities GV01–GV09; consent owner moves from Engagement to Governance | **Confirmed** (Henry, 5 Dec 2026, decision card "Full data governance") | governance dictionary, DL-44 |
| DL-181 | Consent is asked per topic: a brand-country catalogue linked to a purpose (PA07) with subject, who answers, standing or per event, yearly renewal and a restricted flag | **Confirmed** (Henry, 5 Dec 2026) | GV01, HB p.157, p.168, p.201 |
| DL-182 | No answer by the due date means not given; withdrawal works at once and keeps the record; the newest answer counts, nothing is overwritten | **Confirmed** (Henry, 5 Dec 2026) | GV03, HB p.168 |
| DL-183 | Consent asks go out through Communications; in v1 the campus office records answers with evidence; families answer in the Parent app later | **Confirmed** (Henry, 5 Dec 2026) | GV02, GV03, DL-118, DL-128 |
| DL-184 | Only the primary contact (contact priority 1, verified relationship) answers consent for a child; other guardians' answers are not recorded; student self-consent age is a country setting left empty (OQ-236) | **Confirmed** (Henry, 5 Dec 2026; changed from "any verified guardian, refusal wins") | GV03, ST05, DL-25, OQ-11 |
| DL-185 | Within-year campus transfers run on one CAMPUS_TRANSFER case; both principals approve; pending dues and short notice are warnings, not blocks; type A designed in full, types B–D stop at "Waiting for data sharing rules" | **Confirmed** (Henry, 5 Dec 2026; changed: dues warn instead of block) | GV04, HB p.234–236, gsg-landscape § 5, OQ-07 |
| DL-186 | Each transfer has a handover list: profile, guardians, documents, enrolment history and consents move; marks, attendance summary and fee account stay as readable history; cases stay; Tier 3 moves only when the holder releases it | **Confirmed** (Henry, 5 Dec 2026) | GV05, A17, DL-24 |
| DL-187 | Every disclosure outside the operating entity or data location writes a sharing record (transfers B–D, regulators, exam boards, insurers); authority empty until OQ-07 | **Confirmed** (Henry, 5 Dec 2026) | GV06, DL-44 |
| DL-188 | Data requests (access, correction, deletion, withdrawal, objection) run on a RESTRICTED DATA_REQUEST case for the brand-country Data Protection Lead; identity first; corrections routed to the owning module; deadlines pending (OQ-243) | **Confirmed** (Henry, 5 Dec 2026) | GV07, DL-43, DL-176 |
| DL-189 | Data incidents are RESTRICTED DATA_INCIDENT cases any staff member can open; the Data Protection Lead assesses and records notifications with a country clock (IN 72 h); legal holds pause retention only | **Confirmed** (Henry, 5 Dec 2026) | GV08, GV09, PA08 |
| DL-190 | One public holiday list per brand-country (OR03 `holiday_calendar_ref`); Attendance non-school days (AT02), the case working-day calendar (CC09) and staff leave days read it; campuses add only their own closures | **Confirmed** (Henry, 28 Nov 2026, "Ok all" on the cross-module review) | OQ-230; OR03, AT02, CC09, SR-HR-05 |
| DL-191 | Period registers key to the dated lesson (AT03 `dated_lesson_id` → TE11) and cover its teaching group, so a group drawn from several classes has one register; day registers stay by class | **Confirmed** (Henry, 28 Nov 2026) | OQ-231; AT03, TE04, TE11 |
| DL-192 | Student Directory v1.1: ST02 enrolment holds `grade_level_id` (FK:AC02) as its join key; `grade_level_code` stays as a display label | **Confirmed** (Henry, 28 Nov 2026) | OQ-232; ST02, AC02 |
| DL-193 | Key columns carry the target's key name with an optional role prefix (`grade_level_id`, `programme_offering_id`, `pack_subject_id`); Key cells name the entity ID | **Confirmed** (Henry, 28 Nov 2026) | OQ-233; CONVENTIONS § 3 |
| DL-194 | The Admin Platform dictionary is the home of Person (first defined there in PR #30); module `FK:Person` fields point at it | **Confirmed** (Henry, 28 Nov 2026) | OQ-234; admin platform dictionary |
| DL-200 | Conduct & Wellbeing scope (core): behaviour entries and merits, corrective ladder and actions, suspension and expulsion; referrals, counselling, SEN support profiles and plans, access arrangements, child protection; modules `attendance_conduct` (prefix `conduct`, CD01–CD06) and `wellbeing` (WB01–WB07); medical and sick bay later; house point totals in Activities | **Confirmed** (Henry, 5 Dec 2026, decision card "Conduct + wellbeing core") | conduct & wellbeing dictionary |
| DL-201 | Behaviour categories and a corrective ladder per brand-country (category × stage × occurrence → suggested actions, issuer, parent told); the screen suggests, staff decide; occurrences count per academic year | **Confirmed** (Henry, 5 Dec 2026) | CD01, CD02, HB p.174–183 |
| DL-202 | One behaviour entry per thing that happened, factual, with each student RESPONSIBLE, AFFECTED, WITNESS or RECOGNISED; actions on the responsible student's line; merits are positive entries with points; coordinator or VP confirms negative entries | Assumed | CD03–CD05 |
| DL-203 | Conduct is Tier 2 for the student's class teacher, coordinator, VP and Principal; subject teachers see what they wrote; other students' names never reach another family; parents told when the ladder step says so | Assumed | CD05, DL-129, HB p.174 |
| DL-204 | Suspension and expulsion on a RESTRICTED DISCIPLINE case; only the Principal decides; ISS-R/ISS-N by stage; OSS steps as a checklist; OSS over 5 days and expulsion need Country Director or Management approval; expulsion ends the enrolment via Student Records | Assumed | CD06, HB p.205–209, DL-19 |
| DL-205 | Referrals to Student Support from staff, parents (logged) or the student; counsellor accepts, redirects or closes; referrer sees status only; harm worries go to child protection | Assumed | WB01, HB p.157 |
| DL-206 | Counselling sessions are Tier 3 for the Student Support team (type grant A17); individual sessions need the primary contact's counselling consent, except a safeguarding first contact; nobody else sees sessions exist | Assumed | WB02, DL-181, DL-184, HB p.157 |
| DL-207 | Support profile (SEN register) is Tier 3; support plans have team-only goals and Tier 2 classroom strategies shared with the student's teachers, without diagnosis | Assumed | WB03, WB04, DL-60, HB p.157–164 |
| DL-208 | Access arrangements per student × exam body; counsellor applies, school or board approves; Assessment and invigilators see what, never why | Assumed | WB05, HB p.158–163 |
| DL-209 | Child protection concerns on a RESTRICTED CHILD_PROTECTION case hidden outside the CP team (exception to DL-125's locked row); any staff raise; DPCP and deputies per campus; parents-not-told needs a reason; staff-implicated concerns link a STAFF_CONCERN | Assumed | WB06, WB07, HB p.210–213, DL-163 |
| DL-210 | Conduct and wellbeing records stay in the student's data location; on transfer conduct is readable history, wellbeing Tier 3 is holder decides, child protection stays with the DPCP; never sent to AI; retention pending (OQ-261) | Assumed | DL-39, DL-186, Arch § Security |

---

### DL-01 — v1 design scope is the Admin Platform
- **Context.** The architecture describes the whole OS; the Data Dictionary and every existing screen describe employee and access management. Henry's personas are all staff/admin.
- **Decision.** Design Staff and HR + Global Admin + Team Management + Governance first, plus Campus Leader and Teacher self-service views.
- **Why.** Every campus module depends on people and access being right; this slice has the most complete data spec; it is self-contained for a case study.
- **Alternatives rejected.** Parent app first (matches roadmap Phase 1 "daily loop", but no data dictionary exists for it yet); one campus module end to end (would need to invent its access model anyway).
- **Confirm with.** Henry.
- **Status.** Superseded by DL-118 (Henry, 22 Nov 2026): v1 now covers the staff web app (Admin Platform plus campus modules); Parent app later.

### DL-02 — Personas map to GA/TM constructs
- **Context.** Architecture open question #9: how role-plus-scope maps to GA/TM.
- **Decision.** Architecture "role + scope" = GA campus grant (scope ceiling) + TM membership with access role and data scope. Personas are bundles of these; HR position and academic role never grant access.
- **Why.** Keeps the retained GA/TM architecture (Data Dictionary confirmed input) and gives architecture roles a concrete home.
- **Confirm with.** Data architect, Global Admin owner.

### DL-03 — Canonical sample data
- **Context.** Existing screens use Singapore/Hong Kong/Kuala Lumpur/Jakarta/Global HQ and Azure AD; the architecture uses Punggol, East Coast, Noida and Google Workspace.
- **Decision.** Use the set in [00 § Canonical sample data](../06-experience/admin-platform/README.md#canonical-sample-data); add a synthetic "Group Office" campus for group staff.
- **Why.** Matches the GIIS knowledge files and the architecture; avoids a designer or generator mixing two worlds.
- **Follow-up.** Update `screens/*.html` to this data set. Done 22 Nov 2026 for app, employee-add, employee-directory, employee-profile and hr-dashboard (Punggol, East Coast, Noida, Group Office, plus the real GIIS Kuala Lumpur campus; Google Workspace; canonical employers).
- **Evidence (25 Oct 2026).** Doesn't match scope: every sample campus is GIIS, and the scope is now all 12 brands (research §10; RES-F01; DL-22). Which other brand to add is open (OQ-33).
- **Status.** Confirmed by Henry, 22 Nov 2026, with OWIS Singapore as the second sample brand (answers OQ-33). GIIS stays canonical; OWIS values are synthetic unless sourced (DL-22).

### DL-04 — Module catalog
- **Decision.** R01 = 12 campus modules (Architecture) + `global_admin` + `governance`. Academic Allocation and Timetable are parts of `teaching_learning`, not modules.
- **Why.** GA grants and the sidebar need one list; Academic Allocation and Timetable are owned by teaching operations and are named in the dictionary as external owners, not as separate products.
- **Alternatives rejected.** Making every owner in the dictionary a module (too many grants per teacher).
- **Confirm with.** Henry; whoever owns Academic Allocation today.

### DL-05 — Admin inside the staff web app
- **Decision.** One staff web app; admin sections appear by role. No separate "Admin Portal" login. Existing mocks labelled "Admin Portal" become the admin sections of this app.
- **Why.** Campus Leaders and Module Admins are also everyday staff; a second app splits their work. The architecture already defines one "Staff app and web".

### DL-06 — Device targets
- **Decision.** Admin screens desktop-first (≥ 1280 px, usable at 1024 px). Self-service (SCR-ME-*), approvals (SCR-GOV-02) and sign-in work at 375 px.
- **Why.** Bulk tables and matrices don't fit phones; teachers and principals act on approvals between classes.

### DL-07 — Permission evaluation
- **Decision.** GA ceiling → membership → union of allows across bindings → any deny wins → scope groups (AND inside, OR across) → no scope = no data.
- **Why.** Fail-closed is the safest default for children's data (PDPA, DPDP) and is easy to explain in one chain.
- **Confirm with.** Data architect (Decision D08).

### DL-08 — Cases for access
- **Decision.** Add case types `ACCESS_REQUEST`, `ONBOARDING_ACCESS`, `AFFILIATION_REVIEW`, `EXIT_REVIEW`, `CAMPUS_ATTESTATION` to the architecture's shared Case object with line-level decisions and SLA timers.
- **Why.** The architecture already has one Case object with SLAs and a workflow engine; access approvals get the same inbox, timers and audit for free.

### DL-09 — Separation of duties
- **Decision.** HR Admin edits people, not access. Global Admin edits the access ceiling and catalogs, not people. Module Admin edits teams inside the ceiling. Granting `GLOBAL_ADMIN` needs a second Global Admin.
- **Why.** Prevents one person creating a fake employee and granting them access; easy to audit.
- **Evidence (25 Oct 2026).** Partial: covers HR, Global Admin and Module Admin; platform operator and vendor support are not mentioned (research §10; RES-F06; OQ-15).

### DL-10 — Status vocabulary
- **Decision.** Adopt the Data Dictionary's candidate enums and the colour table in [05 § Status vocabulary](../06-experience/admin-platform/rules-to-ui.md#status-vocabulary).
- **Why.** Designers need fixed labels now; changing an enum later changes one table.

### DL-11 — Sensitivity tiers
- **Decision.** Tier 1 = Internal, Tier 2 = Confidential, Tier 3 = Restricted; one lock treatment (P-LOCK) for anything above the viewer's level.
- **Evidence (25 Oct 2026).** Partial: PDPC treats children's data as generally sensitive, while product truth puts students' academic data in Tier 2 (research §10; OQ-13).

### DL-12 — Rename academic entities
- **Decision (proposed for Data Dictionary v1.1).** Entity D01/D02/D03 → X01/X02/X03, keeping Decision D01–D15 as is.
- **Why.** "D01" currently means two things.

### DL-13 — Account invite timing and suspension cascade
- **Decision.** Invite email sent 7 days before employment start (or at creation if start is sooner); account can't sign in before start date. Employment SUSPENDED → account SUSPENDED; account changes never change employment.
- **Confirm with.** HR and IT (Decision D10).

### DL-14 — Overrides off
- **Decision.** Per-member overrides (A11) hidden behind `tm.overrides.enabled = false`; designs include the tab so it can be turned on.
- **Why.** Feature existence is open (Decision D09); templates + scope cover the known cases.

### DL-15 — Language
- **Decision.** UI copy in English for all campuses in v1; dates, numbers and time zones follow the user's `preferred_locale` and the campus `time_zone`. Hindi or other UI languages are a later decision.
- **Why.** GIIS instruction and staff communication in the files are English; second languages (Hindi, Tamil, French, Mandarin, Sanskrit) are subjects, not staff UI requirements.
- **Evidence (25 Oct 2026).** Partial: DPDP gives parents a right to notices in scheduled Indian languages, and GSG has campuses in non-English-speaking countries (research §10; MC-12; OQ-25).
- **Status.** Confirmed (Henry, 3 Dec 2026), scoped to the staff web app (DL-118). Parent notices and the Parent app's languages stay Open (OQ-25, OQ-53).

---


### DL-16 — Derived scope is suggestion by default
- **Context.** Academic allocations (entity D02) and org assignments (E04) naturally define what a teacher or staff member should see. Problem #3: manual scope drifts from allocations every term.
- **Decision.** Derived scope sources (allocation, org unit) generate scope *suggestions* that Module Admin confirms. A per-module flag `tm.scope.auto_derive` enables auto-apply where confirmed safe.
- **Why.** Automatic scope keeps data access aligned with teaching assignments without removing human oversight. Auto-apply is opt-in because some modules (Finance, Governance) need manual control.
- **Alternatives rejected.** Fully automatic (no human check — risky for sensitive modules); fully manual only (status quo, known to drift).
- **Confirm with.** Module owners, data architect.

### DL-17 — Hierarchical grant ceiling
- **Context.** Problem #1 and #4: flat per-campus grants mean O(users × campuses) work for every new campus and every cross-campus role (Country Director, Group HR).
- **Decision.** Grants (A03/A04) gain a `scope_node` field: GROUP, COUNTRY, or CAMPUS. A grant at a parent node covers all descendants. Existing campus grants map to `scope_node_type = CAMPUS`.
- **Why.** Country Directors and Group staff get one grant instead of N. New campuses inherit grants automatically. The change is additive — campus-level grants still work unchanged.
- **Alternatives rejected.** "Wildcard campus" grant (ambiguous, no hierarchy for partial coverage); automatic grants from org assignment (conflates affiliation with access, violates BR-06).
- **Confirm with.** Data architect, Global Admin owner.
- **Evidence (25 Oct 2026).** Partial: covers Group, Country and Campus; there is no brand level, and a country grant can't tell brands or entities apart (research §08, §10; RES-F06; OQ-14, OQ-17).

### DL-18 — Relationship-based access for parents
- **Context.** Problem #4: parents need to see their child's data. GA/TM grants and memberships don't model "my child" — they model "this module at this campus".
- **Decision.** A new entity F01 Family Link (parent account → student enrolment) is the authorization. Parents get a fixed read-only capability set (R03) scoped to their linked children. No GA grant or TM membership is created.
- **Why.** Parent access is inherently relational ("my child"), not role-based. Forcing it into GA/TM would create phantom memberships, confuse Module Admins, and break separation of duties. Custody changes and withdrawals cleanly revoke access by ending the link.
- **Alternatives rejected.** Parent as a TM member with VIEWER role (membership explosion; Module Admin sees parents in their team); parent as a special GA grant (grant doesn't carry the child relationship).
- **Confirm with.** Admissions owner, legal (custody and data sharing).
- **Refined by DL-28 (30 Oct 2026).** Parents may also edit their child's profile as in MyGIIS Profile Update.

### DL-19 — Record-level ACL
- **Context.** Problem #5 and Tier 3 fields. A discipline case or a restricted HR field should be visible only to specific people, not everyone with the capability.
- **Decision.** New entity A15 Record ACL Entry. Cases can be marked `visibility = RESTRICTED`; only assignee, committee, and users with `gov.case.view_all` see content. Tier 3 field access requires an explicit ACL entry. Every Tier 3 read is logged.
- **Why.** Capabilities answer "can this role do this action?"; ACLs answer "on this specific record?". Children's sensitive data (PDPA, DPDP) needs both layers.
- **Confirm with.** Data architect, legal/compliance.

### DL-20 — BASE and MODULE template categories
- **Context.** Problem #2: 12 modules × multiple roles = many templates with duplicated capabilities (view profile, view directory, etc.).
- **Decision.** Templates (A08) gain a `category`: BASE (shared capabilities like profile view, directory search) or MODULE (module-specific). A role-template binding resolves both: union of allows from BASE + MODULE; deny in either wins.
- **Why.** A "Teacher base" template covers the 15–20 capabilities every teacher needs regardless of module. Module-specific templates add only the delta. Template count drops from O(modules × roles) to O(modules + roles).
- **Confirm with.** Data architect.

### DL-21 — Time-boxed delegation
- **Context.** Problem #6: a principal on leave can't delegate approval authority to the VP without giving them permanent grants.
- **Decision.** An acting grant: user A delegates capability set C to user B for a stated period and reason. The delegation is audited, capped at 90 days, and auto-expires. The delegator must hold the capabilities being delegated. Delegated actions are logged as "B acting for A".
- **Why.** Schools have well-defined leave and coverage patterns. Without delegation, either the VP gets permanent over-access or approvals stall during leave.
- **Alternatives rejected.** Shared accounts (violates audit trail); permanent dual grants (over-access); manual grant/revoke cycle (error-prone, often forgotten).
- **Confirm with.** HR, Global Admin owner.
- **Evidence (25 Oct 2026).** Consistent with cover and acting patterns; vendor support access isn't mentioned (research §10; OQ-15).

### DL-22 — Scope is every GSG brand; GSG operates Campus OS
- **Context.** Architecture v1, the sample data and the design layer describe one brand (GIIS), 3 campuses and 2 countries. GSG has 12 brands and claims 64 campuses in 11 countries (RES-F01), assembled largely by acquisition (RES-F02).
- **Decision.** Global Campus OS serves all GSG school brands, and Global Schools Group runs (operates) the platform. SmartLearn is out of scope for Campus OS product truth.
- **Why.** Stated by Henry on 25 Oct 2026.
- **What it changes now.** Product truth labels GIIS facts as GIIS examples, not as the whole scope. It does not decide how brands fit the hierarchy, access model or data-controller model; those are open (OQ-01…OQ-07, OQ-14…OQ-17, OQ-26, OQ-33).
- **Confirmed by.** Henry, 25 Oct 2026.

### DL-23 — Student identity key
- **Decision.** Every learner has one immutable, never-reused `student_id` (UUID). The Student ID people see (DL-31), board and national IDs and legacy portal IDs are separate attributes or mappings (ST10).
- **Why.** Same reasoning as BR-01 and E08 for staff; a transfer keeps one identity.
- **Confirm with.** Data architect.

### DL-24 — Effective-dated enrolment
- **Decision.** Enrolments, guardian relationships, addresses, documents and identifiers carry valid dates. A transfer or rollover ends the old enrolment and creates a new one linked by `previous_enrolment_id`.
- **Why.** Architecture's effective-dating rule; BR-03.
- **Confirm with.** Data architect, Admissions owners.

### DL-25 — Guardian relationship vs. family link
- **Decision.** The student–guardian relationship (ST05) records who a guardian is to a student. The Family Link (F01, DL-18) is created only from a VERIFIED relationship and ends when it ends.
- **Why.** Keeps "who is this person to the child" separate from "what can they see", as BR-06 does for staff.
- **Confirm with.** Admissions owners, legal (OQ-10, OQ-11).

### DL-26 — Student field tiers and visibility
- **Decision.** Use the tiers marked `T2*` and the Assumed cells of the field visibility matrix in [student-directory-data-dictionary](../03-domain/student-directory-data-dictionary.md#field-visibility-by-role).
- **Why.** Architecture classifies directory, academic, finance and identity data but not addresses, contacts or dates of birth.
- **Confirm with.** Admissions owners, DPOs. OQ-13 may raise tiers.

### DL-27 — Student directory enums
- **Decision.** Adopt the candidate enums in the student dictionary.
- **Why.** Designers need fixed labels now; same approach as DL-10.

### DL-28 — Parents edit the student profile as in MyGIIS
- **Context.** DL-18 gives parents a read-only capability set, but MyGIIS Profile Update lets parents update passport details, immigration status, addresses and contact details of the child and both parents (HB p.35), and MyGIIS parity is the Phase 1 gate.
- **Decision.** Follow MyGIIS: parents edit these fields for their own children. This adds profile edit to the parent capability set (R03); everything else in DL-18 stands.
- **Confirmed by.** Henry, 30 Oct 2026. Answers OQ-38.

### DL-29 — Class and Segment
- **Context.** Architecture uses "Section" for a school segment (tenancy table) and for a class (data model).
- **Decision.** **Class** is a group of students such as 7B. **Segment** is a school segment such as Pre-Primary, Primary, Middle or Higher. "Section" is not used as a product term.
- **Confirmed by.** Henry, 30 Oct 2026. Answers OQ-40 (the AEPP part is OQ-45).

### DL-30 — Attendance threshold without the Student Pass
- **Context.** Class teachers apply the 90% attendance rule for Student Pass holders, but immigration status is Tier 3.
- **Decision.** Teachers and coordinators see the student's attendance threshold (for example "Attendance threshold 90%") without the reason. Student Pass and immigration status stay Tier 3 for Admissions and other named roles with a record ACL.
- **Confirmed by.** Henry, 30 Oct 2026. Answers OQ-41.

### DL-31 — Student ID
- **Decision.** The student number is shown as **Student ID**. It is unique across Campus OS and stays the same when a student transfers between campuses. The format is still open (OQ-36).
- **Confirmed by.** Henry, 30 Oct 2026.

### DL-32 — Access Registry is the single source of truth for permissions
- **Context.** Permission rules were written in six places (Employee DD A01–A14, rbac-model, roles-personas, rules-to-ui, the student field matrix, role-catalogue) and none was canonical; the owners of A06, A08, A09, R02 and A14 were "TBD".
- **Decision.** One Access Registry, owned by the Identity and Roles core service, is the only writer of access **definitions** (R01, R02, field policy, A06, A08/A09, R03, R05, purpose catalogue) and **assignments** (A03/A04, A05/A07/A10, A12/A13, F01, A15, A16, A17, operator sessions). Inputs (scope tree, employment, allocations, guardian relationships, enrolments) stay with their owning domains and are read by ID; a change to them creates a review or a suggestion, never access (BR-06). One decision service per country cell evaluates every request; modules store no permissions.
- **Why.** Each new module would otherwise add another matrix that can disagree with the others.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-33 — Permission catalogue
- **Decision.** [`04-access/permission-catalogue.md`](../04-access/permission-catalogue.md) is the canonical product-truth list of capabilities, field policies and template contents. roles-personas, rules-to-ui and the student field matrix link to it and are views of it.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-34 — Field visibility by capability
- **Decision.** Each field group has a tier and the capabilities that view, edit or reveal it (for example `student.contact.view`, `student.identity.reveal`). Templates hand capabilities to access roles. School roles and personas are labels for design, not keys for visibility.
- **Why.** School roles never grant access (BR-06), so a matrix keyed by them can't be enforced.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-35 — Memberships on a scope node
- **Decision.** A05 gains `scope_node_type` and `scope_node_id`, like A03/A04 (DL-17). Campus remains the default. A membership at a parent node covers every descendant inside the grant ceiling.
- **Why.** With campus-only memberships a Country Director still needed one membership per campus per module.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-36 — Delegation and Tier 3 type grants as entities
- **Decision.** DL-21 delegation becomes registry entity A16 Delegation (delegator, delegate, capability set, scope node, reason, valid dates, at most 90 days). A Tier 3 type grant, A17 (grantee, record type, scope node, reason, approver, valid dates), lets named roles read a class of restricted records without one A15 row per record. Both are steps in the evaluation algorithm. Who approves an A17 grant is OQ-47.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-37 — Parent path is an alternative path
- **Decision.** Layer 4 (family link) is an alternative path evaluated beside the staff path, not a layer every request passes. Relationship is removed as a Layer 3 derived-scope source. R03 includes profile edit (DL-28).
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-38 — Explained decisions
- **Decision.** Every answer from the decision service carries the deciding layer and the source record (grant, membership, family link, ACL, delegation). This powers "Why can I see this?" (AP-07) and "Inherited from…" chips.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-39 — What the global layer holds
- **Decision.** The global layer holds Tier 1 only: Person and account, a directory index (name, role chips, cell pointer), the scope tree and legal entities, access definitions, and de-identified analytics. Everything else lives in the country cell that owns the record.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-40 — Scope tree with Brand
- **Decision.** The scope tree is Group › Brand › Brand-country › Campus, with Segment and Programme offering below campus. A Brand-country node (for example GIIS Singapore) holds the regulator pack, currency and holidays; its country code selects the data cell. Grants and memberships can sit at Group, Brand, Brand-country or Campus.
- **Why.** Answers OQ-14 (where brand sits) and OQ-17 (a country-level grant now stays inside one brand).
- **Refines.** DL-17.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-41 — Legal entity and campus operator
- **Decision.** Legal entities (GSG operator, school operating entities, franchise and JV partners, employers) sit beside the scope tree. Campus operator is an effective-dated link from campus to operating entity. Enrolment, employment and cases copy `operating_entity_id` at creation. That field is the controller slot; it is named as controller only after OQ-06 is answered.
- **Why.** Gives OQ-02 and OQ-04 a structure; the actual list of entities is still OQ-02.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-42 — One Person
- **Decision.** One Person per human (`person_id`, global, Tier 1) with Student (ST01), Guardian (ST04) and Employee (E01) profiles in cells, and one account (A01) linked to the Person. Domain keys (`student_id`, `employee_id`) stay and link to `person_id`. Possible duplicates go to a review queue and are never merged automatically.
- **Why.** Answers OQ-35 and Student DD D01: a parent who is also staff is one person with one login and a context switch.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-43 — One writer per entity
- **Decision.** Every entity has exactly one owning domain, listed in [`03-domain/objects/README.md`](../03-domain/objects/README.md). Other domains read by ID or through events and show the data read-only with a source chip.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-44 — Governance records
- **Decision.** Consent, purpose catalogue, sharing record and retention policy are first-class records. Their legal fields (lawful basis, controller) stay empty until counsel answers OQ-06 and the related questions.
- **Why.** Gives OQ-07, OQ-09, OQ-10 and OQ-43 a structure without inventing the legal answers.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-45 — Legacy authority per field
- **Decision.** During migration an authority register records, per field group and system, who is authoritative, from when and in which direction it syncs. Legacy systems (MyGIIS, other brands' SIS) stay authoritative until each field's cutover date; Campus OS shows those fields read-only with a source chip. Conflicts are quarantined for a named reviewer.
- **Why.** Answers the structure of OQ-44 and Student DD D09. Which systems and dates apply per brand stays open (OQ-27, OQ-28).
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-46 — Three-layer design workflow
- **Decision.** The AI design workflow loads, in order: Layer 0 architecture rules (AR) and patterns (AP) in [`03-domain/architecture.md`](../03-domain/architecture.md); Layer 1 design object cards (OBJ) in [`03-domain/objects/`](../03-domain/objects/README.md); Layer 2 design slices in `06-experience/`. Object cards are the design view of the data dictionaries and never a second truth.
- **Confirmed by.** Henry, 7 Nov 2026.

### DL-47 — "Data location" as the product term for a cell
- **Context.** Henry asked why the architecture says "cell" (9 Nov 2026). It is infrastructure jargon that designers and school staff don't use.
- **Decision.** Staff and parent UI both say **Data location**, shown as "Data location: Singapore". "Cell" stays in engineering docs. The entity is OR06 Data location. Replaces the earlier proposal of "data region" for staff and "data home" for parents (one term reads clearly in both).
- **Status.** Confirmed by Henry, 12 Nov 2026.

### DL-48 — Scope node record
- **Decision.** Each tree node is one Scope node (OR01) with a type and a materialised path; Brand, Brand-country, Campus and Segment are typed profiles. `campus_id` equals the campus node ID. Nodes are closed, never deleted or re-parented; a campus that changes brand gets a new node.
- **Why.** Grants (A03, A04), memberships (A05) and `tenant_path` all point at one key, and history survives brand moves.
- **Status.** Confirmed by Henry, 12 Nov 2026.

### DL-49 — Listed campuses are Campus nodes
- **Decision.** Every campus on GSG's public list is a Campus node, including stage campuses of one school such as Harrods Lower and Upper Primary in Phnom Penh.
- **Why.** The tree matches how GSG describes itself; a year-end move between stage campuses is a promotion, not a transfer (DL-54, DL-62; answers OQ-50).
- **Status.** Confirmed by Henry, 12 Nov 2026: each listed stage campus is a separate Campus node. The transfer question is answered by DL-54.

### DL-50 — Organisation candidate enums
- **Decision.** Use the candidate enums in the [Organisation dictionary](../03-domain/organisation-data-dictionary.md#candidate-enums--approved-dl-50) (node type and status, campus status, stages served, data location status, legal entity type and status, operator role, setting override policy).
- **Why.** Designers need fixed labels; same approach as DL-27.
- **Status.** Confirmed by Henry, 12 Nov 2026.

### DL-51 — Access Registry owner
- **Decision.** The GSG platform team owns the Identity and Roles service and the Access Registry, and approves changes to the permission catalogue.
- **Why.** Answers OQ-46; every access screen can name who to ask.
- **Status.** Confirmed by Henry, 12 Nov 2026.

### DL-52 — Support session approval
- **Decision.** A platform-operator or support session into a campus's data needs the Campus Leader's approval. Recommended shape, not yet confirmed: read-only, capped at 4 hours, with security break-glass as the only exception (school notified within 24 hours).
- **Why.** Answers OQ-48; no standing operator access to school data.
- **Status.** Approver confirmed by Henry, 12 Nov 2026; session limits Assumed.

### DL-53 — Capability naming
- **Decision.** Every capability code follows `module.object.action`. New module capabilities are reviewed by the registry owner (DL-51).
- **Why.** Answers OQ-49; names stay readable in templates and access reviews.
- **Status.** Naming confirmed by Henry, 12 Nov 2026; reviewer follows DL-51.

### DL-54 — Promotion or transfer: the academic year decides
- **Context.** Harrods Phnom Penh splits one school into stage campuses (DL-49), so a year-end move changes campus without being a transfer (OQ-50).
- **Decision.** Moving up a grade into a new academic year is a **promotion**, and the campus may change. Any campus move within the same academic year is a **transfer**. Enrolments end with PROMOTION_ROLLOVER or CAMPUS_TRANSFER accordingly (student dictionary SR-16). The transfer flow never offers a year-end stage move.
- **Why.** Answers OQ-50 with one rule that works for stage campuses and ordinary rollover alike.
- **Still open.** Approvals for a campus-changing promotion, and promotion into another brand or country (OQ-60).
- **Confirmed by.** Henry, 12 Nov 2026.

### DL-55 — Guardian per data location
- **Decision.** A guardian is one global Person with one login (DL-42). The global layer holds only the Person and directory index entry (DL-39). The guardian profile, relationship, addresses and contacts are held in the data location of each linked child, so a parent with children in two countries has two guardian profiles on one Person.
- **Why.** Answers OQ-39. Guardian data stays with the child's data, and the parent still has one login.
- **Still open.** Whether a contact change in one data location applies in the other (OQ-61).
- **Confirmed by.** Henry, 12 Nov 2026.

### DL-56 to DL-61 — Admissions pipeline
- **Context.** Second module, Admissions and Enrolment; scope approved by Henry 12 Nov 2026 (enquiry to enrolment handoff).
- **Decision.** See the table above and [admissions dictionary § Decisions proposed](../03-domain/admissions-data-dictionary.md#decisions-confirmed-by-henry-14-nov-2026).
- **Why.** Lets the pipeline be designed while the rules other than GIIS Singapore's are unknown.
- **Status.** All Confirmed by Henry, 14 Nov 2026. DL-59 was reworded at his question: GIIS Singapore values are not group defaults. DL-61 answers OQ-65.

### DL-62…DL-68 — Student Directory v1.0 lock answers
- **Context.** The lock list in the student directory spec (PR #13) gave a recommendation per open item; Henry accepted all of them on 13 Nov 2026, which locked the spec as v1.0.
- **DL-62.** A promotion between stage campuses of one school needs no extra approval. Any other campus change at year end needs both principals, like a transfer (SR-05).
- **DL-63.** A year-end move into another brand or country is a new admission with a new contract, not a promotion. Data moves still need OQ-07.
- **DL-64.** A guardian's own phone, email and address changes apply in every data location they have a profile in. Per-child flags (can-collect, emergency contact, priority, communications) stay per child.
- **DL-65.** AEPP is a placement inside a regular enrolment: class AEPP 1 or AEPP 2 plus a SUPPORT subject choice.
- **DL-66.** The student card shows a "Medical alert" flag, never the detail, to class teachers, transport and security. Detail stays Tier 3 in Wellbeing and Inclusion.
- **DL-67.** Student ID format: fixed prefix, year of first admission, global sequence (e.g. GS-2024-001842). No campus or brand code, so it never changes.
- **DL-68.** Students see their own Tier 1 profile and enrolment only. Partner staff access (rest of OQ-19) stays open.
- **Confirmed by.** Henry, 13 Nov 2026.

### DL-69 — Tier 3 type grant approver
- **Context.** A Tier 3 type grant (A17, DL-36) gives standing access to a whole class of restricted records on a campus, for example all counselling notes at Punggol (OQ-47).
- **Decision.** The Campus Leader of the scope node approves the grant on their own. There is no DPO countersign. Duration: valid until the end of the academic year, then renewed (Assumed; not stated by Henry).
- **Why.** The Campus Leader knows the person and the need, and one step keeps these rare requests fast.
- **Alternatives rejected.** Campus Leader + DPO countersign (Claude's recommendation; adds a privacy check); DPO alone (bottleneck far from the campus).
- **Watch.** When the Campus Leader is the grantee, the request needs another approver; not yet decided.
- **Status.** Approver confirmed by Henry, 14 Nov 2026; duration Assumed.

### DL-70…DL-76 — Classes
- **Context.** Third module, Classes (Henry asked for "Classes & Sections"; DL-29 rules out "Section"). Scope approved by Henry 14 Nov 2026: classes, class plan, class teacher, placement, rollover, houses.
- **Decision.** See the table above and [classes dictionary § Decisions proposed](../03-domain/classes-data-dictionary.md#decisions-proposed-assumed-pending-henry).
- **Why.** Gives DL-61's "classes × class size" one owner, keeps class history without new enrolments, and lets rollover be designed while promotion rules stay in Assessment.
- **DL-74.** Henry chose the support-subject option over AEPP placement classes. DL-65's "class AEPP 1 or AEPP 2" now means a teaching group for the SUPPORT subject; the student's class stays their regular class.
- **DL-73.** Henry asked for class-teacher access to be automatic. The Classes module records only the assignment; the Access Registry (DL-32, DL-51) turns it into data scope on the teacher's existing Class teacher membership for the same dates. This switches DL-16's auto-derive on for Classes. Capabilities are never added by the assignment; Tier 3 still needs A17 (DL-69).
- **DL-76.** Houses are a GIIS concept (HB p.169); other brands are undocumented, so each campus sets whether it uses houses and lists them. Points and events stay in Activities and Awards.
- **Status.** DL-70…DL-76 all Confirmed by Henry, 14 Nov 2026.

### DL-77…DL-86 — Fees & Billing
- **Context.** Fourth module, Fees & Billing. Scope approved by Henry 14 Nov 2026: fee catalogue and plans, payers, billing runs and invoices, discounts and scholarships, payments, reminders, refunds, long-leave pause, FPS, parent view. Admissions (AD09) already defers invoices and payments to this module.
- **DL-77.** Henry chose option A on 14 Nov 2026: Campus OS owns billing and sends journals to the ERP. Rejected: B, the ERP owns billing and Campus OS shows its status (less to build, but the parent app and Admissions would depend on each ERP's API, and the Architecture's "build, buy or hybrid?" question would have to be answered first). This answers that question for finance.
- **Decision.** See the table above and [fees & billing dictionary § Decisions](../03-domain/fees-billing-data-dictionary.md#decisions).
- **Why.** One writer for money owed and paid; live status for Admissions, withdrawal and parents; GIIS SG handbook rules become versioned settings (Arch § Principles).
- **DL-83, DL-85.** Henry chose option A for both (14 Nov 2026). DL-83: fee status is information only, with no automatic holds (rejected B: overdue automatically holds report cards or re-enrolment). DL-85: only payers, or guardians a payer shares with, see finance (rejected B: every verified guardian sees fees).
- **Status.** DL-77, DL-83 and DL-85 Confirmed by Henry, 14 Nov 2026; DL-78…82, DL-84 and DL-86 Confirmed by Henry ("All A"), 15 Nov 2026. All DL-77…DL-86 Confirmed.

### DL-87…DL-95 — Assessment & Report Cards
- **Context.** Fifth module, Assessment & Report Cards. Scope approved by Henry 15 Nov 2026: assessment schemes, dated assessments, marks entry, moderation and lock, grades, report cards, appeals, promotion outcomes and re-tests, predicted grades. DL-75 already says promotion outcomes come from Assessment; DL-83 says fees never block report cards.
- **DL-87.** Henry chose option A on 15 Nov 2026: GSG keeps a template per board, each brand-country adapts it, an Academic Supervisor approves each version. Rejected: B, fixed packs from GSG only, with no local weights or bands (simpler, but GIIS already layers its own weights and weak-pass rules on top of board rules, HB p.66–131, and every change would be a central release).
- **Decision.** See the table above and [assessment dictionary § Decisions](../03-domain/assessment-data-dictionary.md#decisions).
- **Why.** Board rules live once in a template; brand rules become versioned settings (Arch § Principles "policy as rules"); marks get one audited path to a released report card.
- **Status.** DL-87 Confirmed by Henry, 15 Nov 2026; DL-88…DL-95 Confirmed by Henry ("All A"), 15 Nov 2026. All DL-87…DL-95 Confirmed.

### DL-96 — Academic year per campus × curriculum
- **Context.** While drafting Assessment, the GIIS SG sources showed two year starts at one campus: CBSE, Cambridge CLSP and IGCSE run April to March (HB p.68 "Term 1 April - September"; 2026-27 exam schedule: Semester 1 in September, Semester 2 in March), while IB DP runs July to May (HB p.109: FA1 July, Semester 1 November, Semester 2 May). Samples had used one campus date (13 Jul 2026).
- **Decision.** Henry, 15 Nov 2026: "Campus will cover multiple curriculum, each curriculum have different start date." Academic year and term dates belong to the programme offering at a campus. The brand-country holds a default calendar per curriculum that each campus copies and may adjust. Everything keyed on an academic year (DL-54 promotion vs transfer, DL-56 applications, DL-70 classes, class plans, FB04 billing periods, AS02 schemes) uses the offering's year. The year-end rollover (DL-75) runs per campus × offering × year, so East Coast can roll CBSE over in March and IB DP in May.
- **Rejected.** B: one calendar per curriculum for the whole brand-country (campuses could not differ, e.g. Noida's staggered starts). C: one year per campus (contradicts the handbook).
- **Open.** PYP and KG (GMP) start dates, and whether staggered starts by grade band (Noida, 7-8 April) are separate years or one year with different first days: OQ-107. Group views across different years: OQ-24.
- **Status.** Confirmed by Henry, 15 Nov 2026.

### DL-97…DL-107 — Attendance
- **Context.** Sixth module. The architecture's module 5 is "Attendance and Conduct"; Henry approved an Attendance-only scope on 19 Nov 2026: school days, registers and marks, leave requests, gate log, thresholds and early warnings, ICA notices, the attendance % feed to Assessment. Conduct follows later.
- **Decision.** See the table above and [attendance dictionary § Decisions](../03-domain/attendance-data-dictionary.md#decisions-proposed-awaiting-henry).
- **Why.** Attendance is the Phase 1 daily loop (Arch § Roadmap). GIIS SG rules (HB p.23, p.166–167, p.174) become campus settings; one denominator (school days per offering, DL-96) for every %; Tier 3 stays with named roles (DL-30).
- **Status.** DL-99, DL-100, DL-103 and DL-105 Confirmed by Henry, 21 Nov 2026 ("All yes": one mark per day, registers lock at end of day, approved leave doesn't count as attended, ICA cases never sent automatically). DL-103 answers OQ-108 for leave. DL-97, DL-98, DL-101, DL-102, DL-104, DL-106 and DL-107 Confirmed by Henry ("Yes"), 21 Nov 2026. All DL-97…DL-107 Confirmed. DL-108 (Henry, 21 Nov 2026: "Attendance minimum apply by student group") closes the rest of OQ-108.

### DL-109…DL-116 — Academic structure
- **Context.** The 22 Nov 2026 repo review found 22 fields in seven dictionaries pointing at "Academic year", "Offering", "Grade", "Subject" or "Calendar" with no definition anywhere; DL-96 lived only inside module files. Henry asked to start on the Academic structure dictionary the same day.
- **Decision.** See the table above and [academic structure dictionary § Decisions](../03-domain/academic-structure-data-dictionary.md#decisions). DL-110 (pack ownership) was chosen by Henry on a decision card: GSG template per board, brand-country adapts, the same pattern as DL-87.
- **Why.** One definition for every year, term, offering, grade and subject reference; packs and assessment schemes follow the same template-and-adapt model; term vs billing period separated (GIIS SG: two semesters, three 4-month billing blocks).
- **Open.** OQ-122…OQ-129 (section Q), plus OQ-24, OQ-51, OQ-77, OQ-107.
- **Status.** DL-110 Confirmed by Henry, 22 Nov 2026 (answers OQ-20 for packs). DL-109, DL-111, DL-112, DL-114, DL-115 and DL-116 Confirmed by Henry, 22 Nov 2026; for DL-112 Henry asked for friendlier wording, chosen on a card as DL-117 (Curriculum and Programme). DL-113 Confirmed by Henry on a card, 22 Nov 2026: the brand-country academic head approves changes to published year and term dates (answers OQ-126 for dates). All DL-109…DL-117 Confirmed.

### DL-118 — v1 design scope: the staff web app
- **Context.** DL-01 (25 Oct) limited v1 to the Admin Platform. Since then seven domain dictionaries with staff-app prototypes have been designed. The architecture roadmap puts a parent + teacher daily loop in Phase 1.
- **Decision.** Henry, 22 Nov 2026 ("parent app later"): v1 design covers the staff web app: the Admin Platform plus campus modules, one dictionary at a time. Parent app, Student app and Leadership views are designed later; module dictionaries still record what parents will see so the Parent app can reuse them.
- **Supersedes.** DL-01.
- **Status.** Confirmed by Henry, 22 Nov 2026.

### DL-119…DL-130 — Cases & Communications
- **Context.** The 22 Nov 2026 repo review found 11 fields in six dictionaries pointing at a Case with only the OBJ-10 summary card behind them: ICA review, leave over 2 days, refunds, long leave, withdrawals, campus transfers, predicted grade appeals, retention requests, year-end campus changes, operator handovers and access requests (DL-08). Case types, the 2 / 7 / 14 / 21 working-day complaint deadlines and notifications were undefined. Henry asked to start on Cases & Communications the same day and chose the combined scope on a decision card.
- **Decision.** See the table above and [cases & communications dictionary § Decisions](../03-domain/cases-communications-data-dictionary.md#decisions-dl-119dl-130-confirmed).
- **Why.** One inbox, one deadline engine and one audit trail for every request (Arch § Data model "one shared object with SLA timers"); GIIS SG deadlines from the handbook (p.233–237, p.245, p.249–250) become versioned brand-country policies, the refund rule pattern (DL-84); one notification service so every module reaches families the same way.
- **Open.** OQ-130…OQ-146 (section R), plus OQ-25, OQ-109, OQ-112.
- **Status.** DL-119 Confirmed by Henry, 22 Nov 2026 (decision card "Cases + complaints + messaging"). DL-120 Confirmed by Henry, 24 Nov 2026: Henry first chose "each module runs its own cases"; asked about the conflict with DL-08, DL-62, DL-84, DL-94, DL-101 and DL-105, he chose "own lists, shared engine" (each module shows its cases on its own screens; one engine for deadlines, escalation and audit). DL-121…DL-130 Confirmed by Henry, 24 Nov 2026, one decision card each. DL-125 changed: a restricted case shows as a locked row (type and dates only) to others in the same queue, never on teacher, class or student screens (DL-30). DL-126 changed: one shared timeline the family sees on family-visible types, no staff-only notes. DL-130: data stays in the campus's data location (DL-39), group and brand-country see counts only; cross-country cases open under OQ-21.

### DL-131…DL-145 — Teaching & Timetable
- **Context.** After Cases & Communications, "who teaches what" and "timetable period" were the most-referenced gaps: 22 files point at them (Assessment mark entry DL-93 and AS07 `teaching_group_id`, Attendance AT03 `period_id` and cover teachers, Classes out-of-scope rows, messaging scope DL-127, OQ-77 streams), and Employee DD D01–D03 were marked "External — do not own". Arch Phase 1 includes "timetable".
- **Decision.** See the table above and [teaching & timetable dictionary § Decisions](../03-domain/teaching-timetable-data-dictionary.md).
- **Why.** Teaching groups give Assessment and Attendance one thing to point at; assignments give teachers their students the same way class teachers got theirs (DL-73); a versioned, clash-checked timetable and dated lessons give "My day", period registers and cover one source. GIIS SG timings (HB p.22) and language hours (HB p.141–142) are campus examples, not group rules.
- **Open.** OQ-147…OQ-165 (section S), plus OQ-77, OQ-110, OQ-129.
- **Status.** DL-131 Confirmed by Henry, 24 Nov 2026 (decision card "Allocation + timetable + cover"; he added cover to the recommended scope). Also Confirmed: DL-132, DL-133, DL-134, DL-135, DL-136, DL-137, DL-138, DL-139, DL-140, DL-141, DL-142, DL-143, DL-144, DL-145 (Henry, 24–25 Nov 2026, one decision card each).

### DL-146…DL-164 — Staff & HR
- **Context.** After Teaching & Timetable, Staff and HR was the biggest gap: Teaching's teacher absence (DL-143) waits on staff leave (OQ-163), OBJ-05 and OBJ-06 pointed at Employee DD v1 (E01–E08, all Proposed, source of truth unresolved, Decision D01), and about 20 files refer to Staff and HR. Arch module 12 lists "Staff records, allocation; cover, training, appraisal"; allocation and cover were designed in Teaching (DL-131). Henry chose "Full HR" on the scope card on 25 Nov 2026, over the recommended "Records + leave + compliance".
- **Decision.** See the table above and [staff & HR dictionary § Decisions](../03-domain/staff-hr-data-dictionary.md).
- **Why.** One staff record per Person (DL-42), leave that feeds cover without leaking why (DL-143), and one compliance status that keeps uncleared staff away from children without silent HR actions. The GIIS handbook is a student handbook, so almost every HR value is a candidate until HR owners answer section T.
- **Open.** OQ-166…OQ-191 (section T), plus OQ-159, OQ-163, OQ-134.
- **Status.** DL-146 Confirmed by Henry, 25 Nov 2026 (decision card "Full HR"). DL-147 Confirmed CHANGED, 25 Nov 2026 (decision card "Campus OS owns everything": one writer for all staff data from go-live; payroll receives a feed). Also Confirmed: DL-148, DL-149, DL-150, DL-151, DL-152, DL-153, DL-154, DL-155, DL-156, DL-157, DL-158, DL-159, DL-160, DL-161, DL-162, DL-163, DL-164 (one card each). All DL-146…DL-164 Confirmed.

### DL-165…DL-179 — Admin Platform
- **Context.** After ten campus modules, the Admin Platform (the backbone of the v1 staff web app, DL-118) still had no dictionary: its access entities sat in the Employee Data Dictionary v1 (Proposed) and the RBAC model, and brand and campus go-live, module switch-on, sign-in, purposes, retention and GSG support access had no entities. Henry asked to start on it on 28 Nov 2026, in parallel with a cross-module consistency review.
- **Decision.** See the table above and [admin platform dictionary § Decisions](../03-domain/admin-platform-data-dictionary.md#decisions-dl-165dl-179-assumed-awaiting-henry). The scope was proposed on a decision card (recommended "Setup, access and data protection").
- **Why.** One dictionary for everything an admin configures, so module dictionaries can point at accounts, roles, switch-on, settings and purposes instead of describing them; the RBAC decisions (DL-32…DL-38, DL-51…DL-53, DL-69) get entities and screens.
- **Builds on.** DL-02, DL-05, DL-08, DL-16…DL-20, DL-32…DL-53, DL-69, DL-73, DL-147, DL-149. Uses the held DL-09, DL-13, DL-14 and DL-21 as they stand; they stay Assumed until Henry discusses them.
- **Open.** OQ-194…OQ-210 (section V), plus OQ-06, OQ-09, OQ-15, OQ-27, OQ-43, OQ-58, OQ-192.
- **Status.** DL-165…DL-179 all Confirmed (Henry, 28 Nov 2026; OQ-196 answered: brand-country head signs off go-live; DL-168 changed to per brand; DL-169 changed to one GSG-wide identity provider, new OQ-210).

### DL-180…DL-189 — Governance
- **Context.** Admin Platform, Cases & Communications, Admissions and the Student Directory all pointed at Consent (OBJ-17) and Transfer (OBJ-18) as "Governance, later", and DL-44 confirmed consent and sharing records without fields. On 5 Dec 2026 Henry asked to keep completing v1 and chose Governance as the first gap, then the full width ("Full data governance").
- **Decision.** See the table above and [governance dictionary § Decisions](../03-domain/governance-data-dictionary.md#decisions-dl-180dl-189-all-confirmed-by-henry-5-dec-2026).
- **Why.** Gives consent, transfers, sharing, data requests, incidents and legal holds an entity and a screen before more modules (Activities, Wellbeing) depend on consent; DPDP core duties start ≈ May 2027 (regulatory-context).
- **Builds on.** DL-07, DL-24, DL-25, DL-31, DL-39…DL-47, DL-54, DL-62, DL-63, DL-118, DL-119, DL-128, DL-176. Legal slots (controller, authority, deadlines) stay empty (OQ-06, OQ-07, OQ-243, OQ-245).
- **Open.** OQ-235…OQ-248 (section W), plus OQ-02, OQ-06, OQ-07, OQ-10, OQ-11, OQ-21.
- **Status.** DL-180…DL-189 all Confirmed (Henry, 5 Dec 2026, one card each). DL-184 changed: only the primary contact answers consent. DL-185 changed: pending dues and short notice warn, never block.

### DL-190…DL-194 — Cross-module consistency review
- **Context.** The [28 Nov 2026 review](./reviews/2026-11-28-cross-module-review.md) of all ten module dictionaries fixed mechanical issues (keys, statuses, terms) and raised five items that needed a decision (OQ-230…OQ-234).
- **Decision.** See the table above. Henry accepted all five recommendations ("Ok all", 28 Nov 2026).
- **Why.** One source per fact (holidays), registers that work for choice groups, joins on keys instead of text, one name per key, and a home for Person.
- **Also agreed.** The held DL-09, DL-13, DL-14 and DL-21 stay Assumed and are settled as Admin Platform work; DL-15 gets its own card. DL-195…DL-199 stay unused.
- **Status.** DL-190…DL-194 Confirmed (Henry, 28 Nov 2026).

### DL-200…DL-210 — Conduct & Wellbeing
- **Context.** Attendance (DL-97) left Conduct for a separate dictionary, and Admissions (DL-60), the Student Directory (DL-66), Assessment (DL-95), Governance (DL-181, DL-186) and Staff & HR (DL-163) pointed at Wellbeing for Tier 3 records with no home. Second item on the v1 completion plan (5 Dec 2026); Henry chose "Conduct + wellbeing core".
- **Decision.** See the table above and [conduct & wellbeing dictionary § Decisions](../03-domain/conduct-wellbeing-data-dictionary.md#decisions-dl-200-confirmed-dl-201dl-210-assumed-awaiting-henry).
- **Why.** GIIS's handbook already sets the ladder, suspension and expulsion steps, SEN support and the child protection chain (HB p.155–213); the design follows it and keeps Tier 3 with the Student Support team and the DPCP.
- **Builds on.** DL-19, DL-36, DL-43, DL-60, DL-66, DL-69, DL-97, DL-106, DL-125, DL-129, DL-163, DL-181, DL-184, DL-186, DL-187.
- **Open.** OQ-249…OQ-264 (section X), plus OQ-190, OQ-236.
- **Status.** DL-200 Confirmed (Henry, 5 Dec 2026). DL-201…DL-210 Assumed, awaiting Henry (one card each).

### Review of DL-01…DL-21 (22 Nov 2026; policy items held)
- **Context.** DL-01…DL-21 were set on 25 Oct 2026 so Admin Platform design could start and are all still Assumed (DL-12 Proposed), although later Confirmed decisions build on most of them. The 22 Nov 2026 repo review flagged this.
- **Proposal.** Confirm 19 as written; supersede DL-01; withdraw DL-12. Statuses change only when Henry agrees.

| DL | Proposal | Why |
|---|---|---|
| DL-01 | **Superseded by DL-118** (done 22 Nov 2026) | Work since 30 Oct covers Student Directory, Admissions, Classes, Fees, Assessment, Attendance and Academic structure, not only the Admin Platform |
| DL-02 | Confirm | RBAC decisions DL-32…DL-38 (Confirmed) build on it |
| DL-03 | **Confirmed** 22 Nov 2026 with OWIS as second brand | GIIS canonical set used by every sample; old screens re-sampled 22 Nov 2026; OQ-33 answered |
| DL-04 | Confirm | Module list used by RBAC and every dictionary; `attendance_conduct` split noted in DL-97; Academic structure is a domain, not a module (DL-109) |
| DL-05, DL-06 | Confirm | Every prototype follows them |
| DL-07 | Confirm | Evaluation chain used by DL-32…DL-38 |
| DL-08 | Confirm | Case reused by access requests, ICA review, appeals, refunds (DL-69, DL-84, DL-91, DL-105) |
| DL-09 | Confirm | Platform operator and vendor support stay open (OQ-15) |
| DL-10, DL-11 | Confirm | Every dictionary uses the status colours and tiers; OQ-13 stays open |
| DL-12 | **Withdraw** | CONVENTIONS § 3 already separates "Decision D01" from "entity D01"; no Employee Data Dictionary v1.1 is planned |
| DL-13, DL-14, DL-15 | Confirm | Used by the Admin Platform screens; OQ-25 stays open for UI languages |
| DL-16 | Confirm | DL-73 turned auto-derive on for Classes under it |
| DL-17, DL-18 | Confirm | Already refined by Confirmed DL-35, DL-40 and DL-28, DL-37 |
| DL-19, DL-20, DL-21 | Confirm | Used by RBAC model and permission catalogue |

- **Outcome (Henry, 22 Nov 2026, decision card "Hold the policy items").** Confirmed: DL-02, DL-04 (with the note that a module is what access is granted to and a domain is who owns the data; Classes and Academic structure are feature areas, not modules, until access is designed per module), DL-05, DL-06 (widened: daily teacher tasks such as registers and mark entry are mobile-first too), DL-07, DL-08, DL-10, DL-11, DL-16, DL-17, DL-18, DL-19, DL-20. Withdrawn: DL-12. Held as Assumed for a later discussion: DL-09 (second Global Admin), DL-13 (7-day invite; proposed as a brand-country setting), DL-14 (overrides off), DL-15 (English UI; proposed for the staff app), DL-21 (90-day cap; proposed one renewal). DL-01 superseded by DL-118, DL-03 Confirmed earlier the same day.

## How design direction becomes architecture

The architecture records only what is decided. Design direction lives here, in `04-access/` and in `06-experience/` until it is confirmed.

1. **Assumed:** the choice lives in the design files and in this log. The architecture's open question (if any) links to it as "working design direction (not decided)".
2. **Changed:** don't rewrite the old entry. Add a new DL entry, mark the old one **Superseded by DL-xx** with the date and reason, then update the design files. The trail of superseded entries is the case-study story.
3. **Confirmed:** copy the decision into the architecture (close the open question or add it to the relevant section), mark the DL entry **Confirmed** with date and who confirmed it, and bump the architecture version (v1.0 → v1.1).

## How to add a decision

Add a row to the table and a section below with Context, Decision, Why, Alternatives rejected (if any) and Confirm with. When a stakeholder confirms, change the status and add the date and name.
