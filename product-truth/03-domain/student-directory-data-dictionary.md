# Global Campus OS — Student Directory Spec v1.0

**Status:** **Locked v1.0**, 13 Nov 2026 — the first Campus OS module spec (lock candidate 12 Nov; v0.2 merged 9 Nov). DL-23…DL-31, DL-41, DL-42, DL-45, DL-47, DL-49, DL-53…DL-55, DL-62…DL-68 Confirmed by Henry. Changes from here need a new DL entry. **v1.1**, 28 Nov 2026: ST02 `grade_level_id` (DL-192) and `pack_subject_id` naming (DL-193) · **Owner:** Henry
**Cites:** [Student Data Dictionary v1.0](../00-sources/Global_Campus_OS_Student_Data_Dictionary_v1.md) (1 Nov 2026, merged here) · [Organisation dictionary](./organisation-data-dictionary.md) OR04, OR08 · DL-39, DL-41, DL-42, DL-45 · [Architecture v1](../00-sources/Global_Campus_OS_Product_Architecture_v1.md) § Users and roles, § Domains and modules, § Key workflows (Admission to enrolment), § Multi-campus and tenancy model, § High-level data model, § Security · [Employee Data Dictionary v1](../00-sources/Global_Campus_OS_Employee_Data_Dictionary_v1.md) (format, BR-01, E08 pattern) · [rbac-model](../04-access/rbac-model.md) Layers 4–6 · [data-classification](../05-data-governance/data-classification.md) · [data-controller-model](../05-data-governance/data-controller-model.md) · [regulatory-context](../05-data-governance/regulatory-context.md) · GIIS Student Handbook 2025-26 (HB) · GIIS Noida Almanac 2025-26 · DL-11, DL-17, DL-18, DL-19, DL-22 · RES-F05, MC-08, MC-09, MC-10 · DL-23…DL-27 (Assumed), DL-28…DL-31 (Confirmed, Henry 30 Oct 2026) · DL-32…DL-38 (access), DL-47, DL-49, DL-53 · DL-54, DL-55 (Confirmed, Henry 12 Nov 2026) · DL-62…DL-68 (Confirmed, Henry 13 Nov 2026) · OQ-35…OQ-45, OQ-50, OQ-60, OQ-61
**Tóm tắt (VI):** Bản hợp nhất duy nhất của từ điển dữ liệu học sinh (gộp Student Data Dictionary v1.0 vào bản danh bạ học sinh; xem § Merge notes). Từ điển dữ liệu cho danh bạ học sinh (hồ sơ học sinh, ghi danh, phụ huynh/người giám hộ, giấy tờ, mã định danh) phục vụ thiết kế module Admissions and Enrolment. Mỗi trường có trạng thái Known / Assumed / Open, mức phân loại dữ liệu, quyền xem theo vai trò và ghi chú về bên kiểm soát dữ liệu.

> Drafted by Claude from product truth on 30 Oct 2026 and reviewed by Henry the same day. Henry confirmed DL-28…DL-31 on 30 Oct, DL-54…DL-55 on 12 Nov, and DL-23…DL-27 and DL-62…DL-68 on 13 Nov 2026, which locked v1.0. Remaining gaps are in [§ Readiness](#readiness-and-lock-list).
>
> **This is the one student dictionary.** On 9 Nov 2026 the [Student Data Dictionary v1.0](../00-sources/Global_Campus_OS_Student_Data_Dictionary_v1.md) (1 Nov 2026) was merged into it. The two had the same entities and attributes; what changed is listed in [§ Merge notes](#merge-notes-9-nov-2026). The v1.0 file stays in `00-sources/` as a source; when the two disagree, this file wins.

## How to read this file

- Same layout as the Employee Data Dictionary v1: entities, then one attribute table per entity, then cardinality, enums, rules, decisions and integration ownership.
- Every attribute carries a **Status** column (CONVENTIONS § 2):
  - **Known** — stated in a source. Cited as `Arch § …`, `HB p.N` (GIIS Handbook page), `ED` (Employee Data Dictionary), `RES-…`/`MC-…`.
  - **Assumed** — a design direction so work can start, cited by DL ID. Expect change.
  - **Open** — unknown, cited by OQ ID. Keep the field generic in designs; don't invent values.
- **Tier** is the data classification from Architecture § Security and DL-11: **T1** Internal (directory), **T2** Confidential (academic, finance), **T3** Restricted (identity documents, health, SEN, counselling, child protection; field-level encryption, named roles only, every read logged). A tier marked `T2*` is assigned by DL-26 (Confirmed) because Architecture does not name it. Whether children's data should sit higher across the board is open (OQ-13).
- `Y` = required, `N` = optional, `C` = conditionally required. Types and keys are proposals for data architect review (as in ED).
- Every row also carries `tenant_path` (group/brand/brand-country/campus, DL-40), `data_region` (DL-39; shown in the UI as **Data location**, never "cell", DL-47) and the shared common fields from ED § Shared common fields (`created_at`, `created_by_user_id`, `updated_at`, `updated_by_user_id`, `row_version`, `source_system_code`). They are not repeated per table.
- Scope is every GSG brand (DL-22). Facts from GIIS files are labelled GIIS examples. SmartLearn is excluded.

## Scope of "student directory"

The student directory is the record of **who a student is, where they are enrolled, and who acts for them**. In Architecture terms it spans the *Student Records* module (profiles, families, documents, transfers) and the parts of *Admissions and Enrolment* that create and end enrolments (Arch § Domains and modules).

| In this dictionary | Not in this dictionary (owner) |
|---|---|
| Student identity and profile | Enquiry, application, assessment, offer, contract, registration fee (Admissions pipeline; next dictionary) |
| Enrolment (campus × programme offering × year × class), subject choices, house | Health, sick bay, SEN profile, counselling, access arrangements (Wellbeing and Inclusion; Tier 3) |
| Guardians and the student–guardian relationship | Attendance, leave, conduct, house points (Attendance and Conduct) |
| Addresses and contact points | Fee plans, invoices, refunds, scholarships, insurance (Fees and Finance) |
| Identity documents and immigration status (Tier 3) | Bus subscriptions (Campus Services) |
| Board, national and legacy identifiers | Marks, grades, report cards, predicted grades (Assessment and Reporting) |
| Student account link | Consent records — Architecture names a *Consent* entity with no fields (OQ-10) |

## Modeling boundaries

- `student_id` is an immutable, never-reused global key for the learner. Student numbers, board IDs and legacy portal IDs are separate attributes or mappings (DL-23 Confirmed; mirrors ED BR-01 and E08).
- **Enrolment is not the student.** Enrolment links a student to a class and subject choices for a year (Arch § Data model). A campus transfer is a record move for the same student, not a new student or a new login (Arch § Multi-campus: "families span campuses").
- **Guardian relationship is not access.** The directory records who a guardian is to a student. Parent access comes from a Family Link (F01, DL-18), created from a verified relationship (DL-25 Confirmed).
- **Class and Segment (DL-29, Confirmed).** Architecture uses "Section" for two things. The product terms are **Class** for a group of students like 7B, and **Segment** for a school segment like Pre-Primary, Primary, Middle or Higher. Don't use "Section" in designs.
- **One Person (DL-42, Confirmed).** Each human has one global Person (`person_id`, Tier 1) with Student (ST01) and Guardian (ST04) profiles here and an Employee profile (E01) in HR, and one account. `student_id` and `guardian_id` stay as domain keys and point to `person_id`. Possible duplicates go to a review queue and are never merged automatically. Answers OQ-35 and v1.0 D01.
- **Promotion or transfer: the academic year decides (DL-54, Confirmed).** Moving up a grade into a new academic year is a **promotion**, even when the campus changes (for example a Harrods stage campus move, DL-49). Any campus move within the same academic year is a **transfer**. Promotions use `end_reason` PROMOTION_ROLLOVER; transfers use CAMPUS_TRANSFER. A promotion between stage campuses needs no extra approval; any other year-end campus change needs both principals, like a transfer (DL-62). A year-end move into another brand or country is a new admission with a new contract, not a promotion (DL-63).
- **Guardian per data location (DL-55, Confirmed).** A guardian is one global Person (DL-42). The global layer holds only the Person and directory index entry (DL-39). The guardian profile, relationship, addresses and contacts (ST04–ST07) are held in the data location of each child they are linked to, so a parent with children in Singapore and India has two guardian profiles on one Person and one login. A guardian's own phone, email and address changes apply in every data location; per-child flags (can-collect, emergency contact, priority) stay per child (DL-64).
- All example values are synthetic. Enums are approved (DL-27, Confirmed 13 Nov 2026).

## Entities

| ID | Entity | Module | Status |
|---|---|---|---|
| ST01 | Student | Student Records | Entity Known (Arch § Data model); fields mixed |
| ST02 | Student Enrolment | Admissions and Enrolment → Student Records | Entity Known (Arch § Data model); fields mixed |
| ST03 | Enrolment Subject Choice | Student Records | Known ("subject choices for a year", Arch § Data model) |
| ST04 | Guardian | Student Records | Entity Known (Arch § Data model "Guardian"); fields mixed |
| ST05 | Student Guardian Relationship | Student Records | Known need (Arch "Family link"; HB p.35, p.194); model Confirmed (DL-25) |
| F01 | Family Link (access) | Identity and roles | Assumed (DL-18, rbac-model Layer 4) — referenced, not redefined |
| ST06 | Address | Student Records | Known need (HB p.35) |
| ST07 | Contact Point | Student Records | Known need (HB p.35) |
| ST08 | Identity Document | Student Records | Known, Tier 3 (Arch § Data model "Identity documents") |
| ST09 | Immigration Status | Student Records | Known, Tier 3 (Arch § Data model; HB p.35, p.167) |
| ST10 | Student External Identifier | Student Records / Integration | Partly Known (MC-08, RES-F05); list Open (OQ-23) |
| ST11 | Student Account Link | Identity and roles | Known need (Arch § Admission to enrolment step 4); student self-access Confirmed (DL-68); login grade Open (OQ-19) |

## Detailed attribute dictionary

### ST01 — Student

**Purpose:** Durable identity of a learner across campuses, brands, enrolments and years.
**Data controller:** "[data controller — OQ-06]". Record lives in the student's country cell (Arch § System architecture: "everything about a student stays in that student's country cell"). Only the Person and the directory index entry sit in the global layer (DL-39, DL-55); everything else stays in the student's data location.

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| student_id | UUID | PK | Y | T1 | Confirmed (DL-23) | Immutable global key; never reused; survives transfer between campuses and countries. |
| person_id | UUID | FK:Person | Y | T1 | Confirmed (DL-42) | The learner's global Person. Never shown; matching uses IDs, never names or emails. |
| student_number | VARCHAR(64) | UK | Y | T1 | Confirmed (DL-31, DL-67) | Shown to people as **Student ID**. Format: prefix, year of first admission, global sequence, e.g. GS-2024-001842; no campus or brand code (DL-67). Unique across Campus OS and stays the same when the student transfers between campuses. Never reused. Separate from the internal `student_id` key, which is never shown. |
| legal_first_name | VARCHAR(120) | — | Y | T1 | Known (Arch Tier 1 "directory"; passport details HB p.35) | As on the identity document. Children's data sensitivity: OQ-13. |
| legal_last_name | VARCHAR(120) | — | C | T1 | Known field; rule Open (OQ-37) | Required where local naming has a family name (same rule as ED E01). |
| preferred_name | VARCHAR(160) | — | N | T1 | Confirmed (DL-23, mirrors ED E01) | Display name in class lists and apps; not a legal identifier. |
| date_of_birth | DATE | — | Y | T2* | Confirmed (DL-26); evidence: under-18 consent rules (regulatory-context) | Needed to tell when consent rules for children apply. Which identity attributes each country requires: OQ-37. |
| sex_or_gender | ENUM | — | ? | T2* | Open (OQ-37) | No source defines values, or legal vs. preferred. Don't design an enum. |
| nationality_codes | CHAR(2)[] | — | N | T3 | Known (passport details, HB p.35) | ISO 3166-1 alpha-2; derived from ST08 passports. Tier 3 because it comes from identity documents (Arch § Security). |
| photo_ref | VARCHAR(512) | — | N | T2* | Confirmed (DL-26); consent Open (OQ-10) | Secure asset reference. HB: parental consent is taken before photos are used in social media; consent for in-system use is open. |
| home_language | VARCHAR(35) | — | N | T2* | Open (OQ-37) | Possible input to AEPP placement (Arch § Admission to enrolment); not in any source as a field. |
| preferred_locale | VARCHAR(35) | — | N | T1 | Confirmed (DL-15) | BCP 47 for student-facing UI; UI copy English in v1. |
| has_medical_alert | BOOLEAN | — | N | T2 | Confirmed (DL-66) | Derived, read-only, from Wellbeing and Inclusion. Shows a "Medical alert" flag on the card; never the detail. |
| record_status | ENUM | — | Y | T1 | Confirmed (DL-27) | Master record state (ACTIVE, INACTIVE, ARCHIVED), independent of enrolment status. Retention after exit: OQ-43. |

### ST02 — Student Enrolment

**Purpose:** Effective-dated placement of a student in a campus, programme offering, year and class. One student has many over time.
**Data controller:** "[data controller — OQ-06]". The school operating entity that enrols the student is known to exist but not recorded (data-controller-model; OQ-02). A transfer between brands or countries moves data between entities (OQ-07).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| enrolment_id | UUID | PK | Y | T1 | Known entity (Arch § Data model) | F01 Family Link points here (`student_enrolment_id`, rbac-model Layer 4). |
| student_id | UUID | FK:ST01 | Y | T1 | Known | |
| campus_id | UUID | FK:OR04 | Y | T1 | Known (Arch § Tenancy); tree Confirmed (DL-40) | Campus node in the [Organisation dictionary](./organisation-data-dictionary.md) (extends ED E06). Brand and brand-country derive from it. |
| operating_entity_id | UUID | FK:OR07 | Y | T1 | Confirmed structure (DL-41); values Open (OQ-02) | Copied at creation from the campus operator (OR08) valid on `start_date`; never re-pointed. Not the data controller (AR-04, OQ-06). Show "[operating entity — OQ-02]". |
| academic_year_id | UUID | FK:AC07 | Y | T1 | Known (Arch § Data model "Enrolment … for a year") | From the calendar engine; years start in April (Noida) or mid-year (Singapore) (MC-06). |
| programme_offering_id | UUID | FK:AC06 | Y | T1 | Known (Arch § Tenancy) | e.g. CBSE 6–8 at Punggol, IGCSE 9–10 at East Coast. AEPP is a placement, not a programme offering (DL-65). |
| grade_level_code | VARCHAR(32) | — | Y | T1 | Known (Arch § Data model; levels from programme pack) | e.g. KG1, Grade 7, IB DP Year 1. Display label copied from AC02 `grade_code`; never hard-coded and never used to join (DL-192). |
| grade_level_id | UUID | FK:AC02 | Y | T1 | Confirmed (DL-192, v1.1) | The grade level, the key other modules join on (classes, fees, assessment, admissions). |
| segment_code | VARCHAR(32) | — | N | T1 | Known values (Noida Almanac: Pre-Primary, Primary, Middle, Higher); term Confirmed (DL-29) | Derived from grade level and campus settings. |
| class_id | UUID | FK:CL01 | C | T1 | Known (Arch § Data model "Section (class)"); term Confirmed (DL-29) | Required once ENROLLED; assigned on enrolment (Arch § Admission to enrolment step 4). |
| house_code | VARCHAR(32) | — | N | T1 | Known for GIIS SG ("one of four Houses", HB p.169); list per campus Open (OQ-20) | Campus reference list, not fixed to four. |
| enrolment_status | ENUM | — | Y | T1 | Confirmed (DL-27); terms Known (HB p.232) | See enums. Withdrawal, transfer and deferment are defined in HB p.232. |
| start_date | DATE | — | Y | T1 | Confirmed (DL-24) | First day of this enrolment. |
| end_date | DATE | — | N | T1 | Known rule for withdrawal (HB p.234: "withdrawal effective date is the last attendance date") | Inclusive; null = open. Must not precede start_date. |
| end_reason | ENUM | — | C | T2* | Confirmed (DL-27); terms Known (HB p.232–235) | Required when end_date is set: WITHDRAWAL, CAMPUS_TRANSFER, COURSE_CHANGE, PROMOTION_ROLLOVER, GRADUATION, NON_DELIVERY, EXPULSION, OTHER. |
| contract_id | UUID | FK:AD08 | C | T2 | Known (HB p.232: course change needs a new contract, campus change does not; Arch § Admission to enrolment step 2) | Admissions pipeline entity, next dictionary. |
| previous_enrolment_id | UUID | FK:ST02 | N | T1 | Confirmed (DL-24) | Links a transfer or rollover to the enrolment it replaced, so history is never overwritten. |
| approval_case_id | UUID | FK:CC03 | N | T2 | Known (Arch: one Case object; HB p.235: both principals approve campus transfers) | Transfer, withdrawal or Student Pass case behind this change. |

### ST03 — Enrolment Subject Choice

**Purpose:** Subjects, languages and options a student takes in one enrolment.

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| subject_choice_id | UUID | PK | Y | T1 | Known entity need (Arch § Data model) | |
| enrolment_id | UUID | FK:ST02 | Y | T1 | Known | |
| pack_subject_id | UUID | FK:AC03 | Y | T1 | Known (Arch: subjects come from the programme pack) | e.g. second language Hindi, Tamil, French, Mandarin; third language Sanskrit (GIIS, HB § Language policy). |
| choice_type | ENUM | — | Y | T1 | Confirmed (DL-27) | CORE, SECOND_LANGUAGE, THIRD_LANGUAGE, ELECTIVE, SUPPORT (e.g. English as a Second Language). |
| valid_from | DATE | — | Y | T1 | Confirmed (DL-24) | Subject changes mid-year keep history. |
| valid_to | DATE | — | N | T1 | Confirmed (DL-24) | |

### ST04 — Guardian

**Purpose:** A parent, legal guardian or local guardian who acts for one or more students, on any campus.
**Data controller:** "[data controller — OQ-06]". Guardians are data subjects (data-controller-model). Guardian records may span countries (Arch: "a parent account links to children on any campus or country"). One Person globally; one guardian profile in each child's data location (DL-55). Contact sync between those profiles: OQ-61.

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| guardian_id | UUID | PK | Y | T1 | Known entity (Arch § Data model) | |
| person_id | UUID | FK:Person | Y | T1 | Confirmed (DL-42) | A guardian who is also staff is one Person with one login and a context switch. |
| legal_first_name | VARCHAR(120) | — | Y | T1 | Known (HB p.35 "both parents") | |
| legal_last_name | VARCHAR(120) | — | C | T1 | Known field; rule Open (OQ-37) | |
| preferred_name | VARCHAR(160) | — | N | T1 | Confirmed (DL-23) | |
| nationality_codes | CHAR(2)[] | — | N | T3 | Known (passport details of parents, HB p.35) | From ST08. |
| preferred_language | VARCHAR(35) | — | N | T1 | Known need (Arch § Tech stack: "parent preferences per channel and language"); values Open (OQ-25) | Notices in scheduled Indian languages on request (DPDP s.5(3)). |
| record_status | ENUM | — | Y | T1 | Confirmed (DL-27) | ACTIVE, INACTIVE, ARCHIVED. |

### ST05 — Student Guardian Relationship

**Purpose:** Who a guardian is to a student, and what they may do for that student. The directory fact behind the Family Link.

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| relationship_id | UUID | PK | Y | T1 | Confirmed (DL-25) | |
| student_id | UUID | FK:ST01 | Y | T1 | Known | Links to the student, not the enrolment, so it survives transfers. |
| guardian_id | UUID | FK:ST04 | Y | T1 | Known | |
| relationship_type | ENUM | — | Y | T2* | Known types exist (HB p.194: "parents/legal/local guardians"); values Confirmed (DL-27) | MOTHER, FATHER, LEGAL_GUARDIAN, LOCAL_GUARDIAN, OTHER. |
| legal_authority | ENUM | — | ? | T3 | Open (OQ-11) | Custody, parental responsibility, court orders. Don't design until OQ-11 is answered. |
| can_collect_student | BOOLEAN | — | N | T2* | Known need (HB p.175: Nursery to Grade 5 sign out only with a parent or guardian in person) | Read by security/reception. |
| is_emergency_contact | BOOLEAN | — | Y | T2* | Confirmed (DL-25); evidence: nurse makes parent calls (Arch § Users and roles) | |
| contact_priority | SMALLINT | — | N | T2* | Confirmed (DL-25) | 1 = call first. |
| receives_communications | BOOLEAN | — | Y | T2* | Confirmed (DL-25) | Whether announcements and messages go to this guardian. |
| verification_status | ENUM | — | Y | T2* | Confirmed (DL-25) | PENDING, VERIFIED, REJECTED. A Family Link (F01) is created only from a VERIFIED relationship. How verification works per country (DPDP verifiable parental consent): OQ-10, OQ-11. |
| valid_from | DATE | — | Y | T1 | Confirmed (DL-24) | |
| valid_to | DATE | — | N | T1 | Confirmed (DL-24) | Ending it ends the F01 link (rbac-model Layer 4 "Revocation"). |

### F01 — Family Link (reference only)

Defined in [rbac-model Layer 4](../04-access/rbac-model.md#layer-4--relationship-based-access) (DL-18, Assumed): `family_link_id`, `parent_account_id`, `student_enrolment_id`, `relationship_type`, `status`, `valid_from`, `valid_to`. This dictionary adds one proposal: `relationship_id FK:ST05`, so every link traces to a verified directory relationship (DL-25). Through this path parents also edit their child's profile, documents, immigration status, addresses and contacts, as in MyGIIS Profile Update (DL-28, Confirmed). This adds profile edit to the parent capability set R03.

### ST06 — Address

**Purpose:** Current and international home addresses for students and guardians.

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| address_id | UUID | PK | Y | T2* | Confirmed (DL-26) | |
| owner_type | ENUM | — | Y | T1 | Confirmed (DL-27) | STUDENT, GUARDIAN. |
| owner_id | UUID | — | Y | T1 | Assumed | ST01 or ST04 key. |
| address_type | ENUM | — | Y | T2* | Known (HB p.35: "current address, international home address for student pass holders") | CURRENT, INTERNATIONAL_HOME, OTHER. |
| address_lines | VARCHAR(500) | — | Y | T2* | Known need (HB p.35) | Structured format per country is an implementation detail. |
| country_code | CHAR(2) | — | Y | T2* | Known need | ISO 3166-1 alpha-2. |
| postal_code | VARCHAR(20) | — | N | T2* | Assumed | |
| valid_from | DATE | — | Y | T1 | Confirmed (DL-24) | Changes kept as history (HB p.35 asks parents to update immediately). |
| valid_to | DATE | — | N | T1 | Confirmed (DL-24) | |

Conditional rule: a student with an ACTIVE Student Pass (ST09) needs an INTERNATIONAL_HOME address (Known, HB p.35; Singapore pack).

### ST07 — Contact Point

**Purpose:** Phone numbers and emails for guardians (and students where allowed).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| contact_point_id | UUID | PK | Y | T2* | Confirmed (DL-26) | |
| owner_type | ENUM | — | Y | T1 | Assumed | STUDENT, GUARDIAN. Students see no contact points (DL-68). |
| owner_id | UUID | — | Y | T1 | Assumed | |
| channel | ENUM | — | Y | T2* | Known (HB p.35 "all contact phone numbers and email ID of both parents"; Arch: push, email, SMS, WhatsApp) | PHONE, EMAIL, WHATSAPP. |
| value | VARCHAR(254) | — | Y | T2* | Known need | Phones keep country dialling format (ED E01 convention). Never used to join people (ED § guardrails). |
| is_primary | BOOLEAN | — | Y | T2* | Assumed | One primary per owner and channel. |
| verified_at | TIMESTAMPTZ | — | N | T2* | Assumed | Supports OTP login for parents (Arch § Security). |

### ST08 — Identity Document

**Purpose:** Passports and other identity documents for students and guardians.
**Tier 3.** Field-level encryption, named roles only, every read logged, record-level ACL (Arch § Security; DL-19). Never sent to an AI model. Names and passports never leave the country cell (Arch § System architecture).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| document_id | UUID | PK | Y | T3 | Known entity (Arch § Data model) | |
| owner_type | ENUM | — | Y | T3 | Known (HB p.35 "child and/or both parents") | STUDENT, GUARDIAN. |
| owner_id | UUID | — | Y | T3 | Known | |
| document_type | ENUM | — | Y | T3 | Known types: Passport, Student Pass, Medical certificate (Arch § Data model); full list per country Open (OQ-22, OQ-37) | Medical certificates are attendance evidence and belong to Attendance and Conduct; listed here only because Architecture groups them. |
| document_number | VARCHAR(64) | — | Y | T3 | Known need | Encrypted at field level. Masked by default (P-LOCK). |
| issuing_country_code | CHAR(2) | — | Y | T3 | Known need | |
| issue_date | DATE | — | N | T3 | Assumed | |
| expiry_date | DATE | — | C | T3 | Known need (HB p.167: parents must contact school before Student Pass expiry) | Drives renewal reminders via the rules engine. |
| file_ref | VARCHAR(512) | — | N | T3 | Assumed | Object store reference to the scan. |
| verified_by_user_id | UUID | FK:A01 | N | T3 | Assumed | |
| verified_at | TIMESTAMPTZ | — | N | T3 | Assumed | Changes logged (Arch § Data model "changes logged"). |

### ST09 — Immigration Status

**Purpose:** Residency and pass status of a student or guardian in the campus country. Drives attendance thresholds and ICA reporting in Singapore.
**Tier 3** (Arch § Data model "Immigration status"). Class teachers see only the resulting attendance threshold (for example "Attendance threshold 90%"), never the Student Pass or any immigration field (DL-30, Confirmed). The rules engine reads this table; the threshold is the only value that leaves Tier 3.

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| immigration_status_id | UUID | PK | Y | T3 | Known entity | |
| owner_type | ENUM | — | Y | T3 | Known (HB p.35 "child and/or both parents") | STUDENT, GUARDIAN. |
| owner_id | UUID | — | Y | T3 | Known | |
| country_code | CHAR(2) | — | Y | T3 | Known | Country the status applies to. |
| status_type | ENUM | — | Y | T3 | Known values for Singapore (HB p.35, p.167: citizen, Permanent Resident, Dependent Pass, Student Pass); other countries Open (OQ-22) | Country regulator pack supplies the list. |
| pass_document_id | UUID | FK:ST08 | C | T3 | Known | Required for pass types. |
| valid_from | DATE | — | Y | T3 | Known need (HB p.35: inform school on change, e.g. citizenship acquired) | |
| valid_to | DATE | — | N | T3 | Known need | |
| approval_case_id | UUID | FK:CC03 | N | T3 | Known (Arch: Student Pass or MOE approval case; HB p.235: Admissions coordinates issue and cancellation) | |

### ST10 — Student External Identifier

**Purpose:** Board, national, regulator and legacy-system identifiers, including recorded refusals.

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| external_identifier_id | UUID | PK | Y | T2 | Confirmed (DL-23, mirrors ED E08) | |
| student_id | UUID | FK:ST01 | Y | T2 | Known | |
| identifier_scheme | VARCHAR(64) | — | Y | T2 | Known examples: APAAR (CBSE, RES-F05), CBSE board registration, IB and Cambridge candidate registration (Arch § Integrations), MyGIIS legacy ID (Arch § Integrations); full list Open (OQ-23) | Managed catalog per country and programme pack. |
| identifier_value | VARCHAR(160) | — | C | T2 | Known | Null when status is REFUSED or NOT_GENERATED. National IDs may be Tier 3: OQ-23. |
| identifier_status | ENUM | — | Y | T2 | Known for APAAR (RES-F05: "refused" with copy kept, or "NOGEN") | ACTIVE, PENDING, REFUSED, NOT_GENERATED, RETIRED. |
| refusal_evidence_ref | VARCHAR(512) | — | C | T3 | Known (RES-F05: copy of parental refusal kept) | Required when REFUSED. |
| sync_status | ENUM | — | N | T1 | Assumed (ED E08 pattern) | For legacy mappings: PENDING, SYNCED, FAILED, CONFLICT. Conflicts quarantined, never overwritten (ED BR-20 pattern). Authority during migration: DL-45 authority register (systems per brand: OQ-27, OQ-28). |
| valid_from | DATE | — | Y | T1 | Assumed | |
| valid_to | DATE | — | N | T1 | Assumed | |

### ST11 — Student Account Link

**Purpose:** Links a student to their login. Students sign in with Google Workspace SSO (Arch § Tech stack, § Security). Logins are created on enrolment (Arch § Admission to enrolment step 4).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| student_account_link_id | UUID | PK | Y | T1 | Assumed (ED A02 pattern) | |
| student_id | UUID | FK:ST01 | Y | T1 | Known | |
| user_id | UUID | FK:A01 | Y | T1 | Known (ED A01) | |
| link_status | ENUM | — | Y | T1 | Assumed (ED A02 enum) | ACTIVE, ENDED. Ending all enrolments ends the link. |
| valid_from | DATE | — | Y | T1 | Assumed | |
| valid_to | DATE | — | N | T1 | Assumed | Students see their own Tier 1 profile and enrolment (DL-68). From which grade students get logins: OQ-19. |

## Field visibility by role

> **View of the [permission catalogue](../04-access/permission-catalogue.md) (DL-33).** Capabilities and field policies are defined there; if this table disagrees, the catalogue wins. Visibility is set by capability, not by school role (DL-34).

`E` edit · `V` view · `M` masked (P-LOCK, reveal logged) · `—` hidden · `?` open. Every cell is limited by scope first (rbac-model Layers 1–3: GA ceiling, TM membership, data scope); Tier 3 also needs a record ACL (Layer 5, DL-19). Roles are Architecture school roles; their access-role mapping for these modules is not set yet (role-catalogue: "Not mapped").

| Field group | Tier | Admissions (campus/country) | Principal / VP (campus) | Coordinator (programme band) | Class teacher (own class) | Subject teacher (own classes) | Nurse / counsellor | Transport / security | Parent (own child, F01) | Student (self) | Group leadership |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Name, preferred name, class, grade, house, programme | T1 | E | V | V | V | V | V | V | V | V | — (de-identified) |
| Enrolment status, dates, end reason, transfer history | T1 / T2* | E | V (approves transfers, HB p.235) | V | V (status) | — | — | — | V (own) | V (own, DL-68) | — |
| Photo | T2* | E | V | V | V | V | V | V | V | V | — |
| Date of birth | T2* | E | V | V | V | — | V | — | V | — (DL-68) | — |
| Guardians: names, relationship, can-collect, emergency flag | T2* | E | V | V | V | — | V | V (collection only) | V (own) | — (DL-68) | — |
| Guardian phone and email | T2* | E | V | V | V | M | V | V (transport only) | E (DL-28) | — | — |
| Addresses | T2* | E | V | M | M | — | — | V (transport, pickup point only) | E (DL-28) | — | — |
| Identity documents, nationality, immigration status | T3 | E (ACL; manages Student Pass cases) | M | — | — | — | — | — | E (DL-28; HB p.35 Profile Update) | — | — |
| Attendance threshold (derived; reason not shown) | T2 | V | V | V | V (DL-30) | V | — | — | V (own) | — (DL-68) | — |
| External identifiers (APAAR, board IDs) | T2 | E | V | V (exports) | — | — | — | — | V (own) | — | — |
| Medical alert flag (derived from Wellbeing; no detail) | T2 | V | V | V | V (DL-66) | — | V (detail in Wellbeing) | V (DL-66) | V (own) | — | — |
| Legal authority / custody | T3 | ? (OQ-11) | ? | — | ? | — | — | ? | — | — | — |

Basis for the cells:

- **Known:** Admissions owns enquiries, enrolment, Student Pass cases and parent logins (Arch § Users and roles); principals of both campuses approve transfers (HB p.235); nurses make parent calls; transport runs rider manifests; security handles sign-out by parent or guardian (HB p.175); least privilege by scope ("a Grade 4 class teacher sees their section"); Tier 3 named roles only; group analytics see no names, passports or health data (Arch § Security, § System architecture); parents see only their own children (DL-18).
- **Confirmed (DL-28):** parents edit their child's passport, immigration status, addresses and contacts, as in MyGIIS Profile Update (HB p.35).
- **Confirmed (DL-26, 13 Nov 2026):** every other V/M/— cell, set by the rule "the least each role needs for the workflows Architecture names". Admissions owners and DPOs may still raise tiers (OQ-13) through a new DL.
- **Confirmed (DL-66):** the medical alert flag shows that an alert exists, never what it is; detail stays Tier 3 in Wellbeing and Inclusion.
- **Confirmed (DL-68):** students see their own Tier 1 profile and enrolment only.
- **Open:** custody (OQ-11).
- **Confirmed (DL-30):** class teachers see the attendance threshold, not why it applies; Student Pass and immigration status stay Tier 3.

## Data controller and residency notes

| Entity | Controller | Residency | Leaves the cell? | Open |
|---|---|---|---|---|
| ST01–ST03 Student, enrolment, subjects | [data controller — OQ-06] | Student's data location (Known, Arch § System architecture) | Person and directory index entry only (DL-39, DL-55); de-identified events to group analytics (Known) | OQ-06, OQ-08 |
| ST04–ST07 Guardians, relationships, addresses, contacts | [data controller — OQ-06] | Data location of each linked child; one profile per data location (DL-55) | Parent identity for login lives in the global identity layer (Known: "thin global layer holds only identity, directory") | OQ-61 |
| ST08–ST09 Identity documents, immigration | [data controller — OQ-06] | Country cell; never in raw form outside (Known, rbac-model Layer 6) | Disclosed to ICA and other regulators by law (Known, Arch § Integrations) | OQ-22 |
| ST10 External identifiers | [data controller — OQ-06] | Country cell | Exported to CBSE, IB, Cambridge (Known, Arch § Integrations) | OQ-23 |
| ST02 on transfer or promotion between brands or countries | Two entities may be involved (MC-10) | Record moves to the receiving data location (Arch "a transfer is a record move") | Yes, under terms not yet defined | OQ-07, OQ-60 |

Don't name a controller, fiduciary or processor in any notice, consent or export screen until OQ-06 is answered (data-controller-model § For design). The operating entity on the enrolment is not the data controller.

## Cardinality and referential integrity

| Parent | Child | Cardinality | FK | Meaning | Status |
|---|---|---|---|---|---|
| ST01 | ST02 | 1 → 0..N | ST02.student_id | One learner, many enrolments over time and campuses | Known (Arch) |
| ST02 | ST02 | 1 → 0..1 | ST02.previous_enrolment_id | Transfer and rollover chain | Confirmed (DL-24) |
| ST02 | ST03 | 1 → 0..N | ST03.enrolment_id | Subject choices for the year | Known (Arch) |
| ST01 | ST05 | 1 → 0..N | ST05.student_id | A student can have several guardians | Known (HB "both parents", local guardians) |
| ST04 | ST05 | 1 → 0..N | ST05.guardian_id | A guardian can have children on several campuses and countries | Known (Arch "families span campuses") |
| ST05 | F01 | 1 → 0..N | F01.relationship_id | One link per active enrolment of the student | Confirmed (DL-25) |
| ST01/ST04 | ST06, ST07, ST08, ST09 | 1 → 0..N | owner_type + owner_id | Polymorphic owner; history kept | Assumed |
| ST01 | ST10 | 1 → 0..N | ST10.student_id | One per scheme (active) | Assumed |
| ST01 | ST11 | 1 → 0..N | ST11.student_id | At most one ACTIVE link | Assumed (ED D05 pattern) |

## Candidate enums — require approval (DL-27)

| Entity | Field | Values | Source of terms |
|---|---|---|---|
| ST01, ST04 | record_status | ACTIVE, INACTIVE, ARCHIVED | ED E01 |
| ST02 | enrolment_status | OFFERED, CONFIRMED, ENROLLED, DEFERRED, TRANSFERRED_OUT, WITHDRAWN, COMPLETED, CANCELLED | HB p.232 (withdrawal, transfer, deferment); Arch § Admission to enrolment (offer, contract) |
| ST02 | end_reason | WITHDRAWAL, CAMPUS_TRANSFER, COURSE_CHANGE, PROMOTION_ROLLOVER, GRADUATION, NON_DELIVERY, EXPULSION, OTHER | HB p.232–235 |
| ST03 | choice_type | CORE, SECOND_LANGUAGE, THIRD_LANGUAGE, ELECTIVE, SUPPORT | HB language policy |
| ST05 | relationship_type | MOTHER, FATHER, LEGAL_GUARDIAN, LOCAL_GUARDIAN, OTHER | HB p.194 |
| ST05 | verification_status | PENDING, VERIFIED, REJECTED | DL-25 |
| ST06 | address_type | CURRENT, INTERNATIONAL_HOME, OTHER | HB p.35 |
| ST07 | channel | PHONE, EMAIL, WHATSAPP | HB p.35; Arch § Tech stack |
| ST08 | document_type | PASSPORT, STUDENT_PASS, MEDICAL_CERTIFICATE, OTHER (country pack extends) | Arch § Data model |
| ST09 | status_type (SG pack) | CITIZEN, PERMANENT_RESIDENT, DEPENDENT_PASS, STUDENT_PASS, OTHER | HB p.35, p.167 |
| ST10 | identifier_status | ACTIVE, PENDING, REFUSED, NOT_GENERATED, RETIRED | RES-F05 (APAAR) |

## Business rules

- **SR-01 (Confirmed, DL-23):** Each learner has one immutable, never-reused `student_id`, kept across campuses, brands and countries.
- **SR-01a (Confirmed, DL-31):** Each learner has one Student ID (`student_number`), unique across Campus OS, that stays the same when they transfer between campuses.
- **SR-02 (Known, Arch):** An enrolment links one student to one class and its subject choices for one academic year at one campus.
- **SR-03 (Confirmed, DL-24):** A new enrolment period never overwrites a past one. Transfers and rollovers end the old enrolment and create a new one linked by `previous_enrolment_id`.
- **SR-04 (Known, HB p.232):** A course change ends the student contract and needs a new one; a campus change with the same course does not.
- **SR-05 (Known, HB p.235):** A campus transfer is accepted only when both principals approve; decision within three weeks; profile updated within three working days.
- **SR-06 (Known, HB p.234):** Withdrawal effective date is the last attendance date and becomes `end_date`.
- **SR-07 (Known, Arch § Admission to enrolment):** On enrolment the student gets a class, timetable, bus route and logins for parent and student apps.
- **SR-08 (Known, HB p.35, Singapore pack):** A Student Pass holder needs an international home address.
- **SR-09 (Known, HB p.167; Arch § Absence and leave):** Immigration status sets the attendance threshold (90% monthly for Student Pass holders) and the ICA notice after 7 consecutive days of absence.
- **SR-10 (Known, Arch § Security; DL-19):** Identity documents and immigration status are Tier 3: field-level encryption, named roles, record ACL, every read logged, never sent to AI.
- **SR-11 (Confirmed, DL-25):** A Family Link (F01) is created only from a VERIFIED student–guardian relationship; ending the relationship ends the link.
- **SR-12 (Known, BR-06 principle):** Enrolment, guardianship or campus affiliation never grants staff access. Staff see students only through GA/TM grants, scope and ACL.
- **SR-13 (Known, ED § guardrails):** Never join people by name, email, phone or student number; use `student_id`, `guardian_id` and explicit mappings.
- **SR-14 (Known, ED BR-20 pattern):** Data from MyGIIS or another brand's SIS that conflicts with the directory is quarantined, never silently overwritten.
- **SR-15 (Known, Arch § Security):** Changes to enrolment, guardianship, identity documents and immigration status produce immutable audit events.
- **SR-16 (Confirmed, DL-54):** Moving up a grade into a new academic year is a promotion (PROMOTION_ROLLOVER), even when the campus changes. A campus move within one academic year is a transfer (CAMPUS_TRANSFER) and follows SR-05. The transfer flow never offers a year-end stage move.
- **SR-18 (Confirmed, DL-62, DL-63):** A campus-changing promotion within a school's stage campuses needs no extra approval; any other year-end campus change needs both principals. A year-end move into another brand or country is a new admission, not a promotion.
- **SR-19 (Confirmed, DL-64):** A guardian's own contact and address changes apply in every data location; per-child relationship flags stay per child.
- **SR-17 (Confirmed, DL-55):** A guardian has one Person and one login, and one guardian profile (ST04–ST07) in the data location of each linked child. A Family Link (F01) is created in the child's data location.

## Decisions (Confirmed 13 Nov 2026, were Assumed)

| ID | Decision | Why |
|---|---|---|
| DL-23 | `student_id` is an immutable UUID, separate from student numbers, board IDs and legacy IDs (ST10 holds those) | Same reasoning as ED BR-01 and E08; transfers keep one identity |
| DL-24 | Enrolment and directory sub-records are effective-dated; history is never overwritten | Architecture effective-dating rule; ED BR-03 |
| DL-25 | The student–guardian relationship (ST05) is the directory record; the Family Link (F01) is the access grant created from a verified relationship | Keeps "who is this person to the child" separate from "what can they see", like BR-06 for staff |
| DL-26 | Tiers and role visibility for fields Architecture doesn't classify (marked `T2*` and Assumed cells in the matrix) | Lets design start; to confirm with Admissions owners and DPOs. OQ-13 may raise tiers |
| DL-27 | Candidate enums above | Designers need fixed labels; same approach as DL-10 |

## Decisions (Confirmed)

| ID | Decision | Confirmed by |
|---|---|---|
| DL-28 | Parents edit their child's profile the way MyGIIS Profile Update works today: passport details, immigration status, addresses and contact details of the child and both parents (HB p.35). This extends the read-only parent capability set in DL-18. Answers OQ-38. | Henry, 30 Oct 2026 |
| DL-29 | **Class** means a group of students like 7B. **Segment** means a school segment like Pre-Primary, Primary, Middle or Higher. "Section" is not used as a product term. Answers OQ-40 (AEPP part moved to OQ-45). | Henry, 30 Oct 2026 |
| DL-30 | Teachers and coordinators see a student's attendance threshold (for example 90%) without the reason. Student Pass and immigration status stay Tier 3, visible only to Admissions and other named roles with a record ACL. Answers OQ-41. | Henry, 30 Oct 2026 |
| DL-31 | The student number is called **Student ID** in the product. It is unique across Campus OS and stays the same when a student transfers between campuses. Answers OQ-36 except the format. | Henry, 30 Oct 2026 |
| DL-54 | The academic year decides: moving up a grade into a new academic year is a promotion (the campus may change); any campus move within the same academic year is a transfer. Answers OQ-50. | Henry, 12 Nov 2026 |
| DL-55 | One global Person for a guardian (DL-42); the guardian profile is held in the data location of each child. The global layer holds only the Person and directory index entry (DL-39). Answers OQ-39. | Henry, 12 Nov 2026 |
| DL-62 | A promotion between stage campuses of one school needs no extra approval. Any other campus change at year end needs both principals, like a transfer (SR-05). Answers OQ-60 (approvals). | Henry, 13 Nov 2026 |
| DL-63 | A year-end move into another brand or country is a new admission with a new contract, not a promotion. Answers OQ-60 (cross-brand/country). | Henry, 13 Nov 2026 |
| DL-64 | A guardian's own phone, email and address changes apply in every data location they have a profile in; per-child flags (can-collect, emergency contact, priority, communications) stay per child. Answers OQ-61. | Henry, 13 Nov 2026 |
| DL-65 | AEPP is a placement inside a regular enrolment: class AEPP 1 or AEPP 2 plus a SUPPORT subject choice, not a separate programme offering or enrolment. Answers OQ-45. | Henry, 13 Nov 2026 |
| DL-66 | The student card shows a "Medical alert" flag only, with no detail, to class teachers, transport and security (and Admissions, principals, coordinators, parents). Detail stays Tier 3 in Wellbeing and Inclusion. Answers OQ-42. | Henry, 13 Nov 2026 |
| DL-67 | Student ID format is a fixed prefix, the year of first admission and a global sequence (e.g. GS-2024-001842), with no campus or brand code, so it never changes on transfer or promotion. Answers the rest of OQ-36. | Henry, 13 Nov 2026 |
| DL-68 | Students see only their own Tier 1 profile and enrolment (name, class, grade, house, programme, enrolment status). Answers the student part of OQ-19; partner staff stays open. | Henry, 13 Nov 2026 |

Decisions made elsewhere that this spec applies: DL-32…DL-38 (access registry; field visibility as capabilities, § Field visibility), DL-47 (UI says **Data location**, never "cell"), DL-49 (stage campuses are separate Campus nodes), DL-53 (capabilities named `module.object.action`, e.g. `student.guardian_contact.view`).

## Open questions (added to the register)

| ID | Question | Why it matters for design | Evidence | Status |
|---|---|---|---|---|
| OQ-35 | Is there one shared Person record across students, guardians and staff, or separate identities per role? | Decides whether a parent who is also staff has one profile or two | Arch § Data model "Person"; ED uses `employee_id`; rbac-model Layer 4 | **Answered → DL-42** |
| OQ-36 | What is the format and uniqueness scope of the student (admission) number, and does it change on transfer between campuses, brands or countries? | Directory search, ID cards and exports show it | No source defines it; ED Decision D02 is the staff equivalent | **Answered → DL-31, DL-67** (unique, kept on transfer; format DL-67) |
| OQ-37 | Which identity attributes must a student record hold in each country (date of birth, sex or gender values, name structure, nationality, home language)? | Form fields and validation differ by country | Not in Architecture or HB; MC-05 | Open |
| OQ-38 | Can parents edit the student profile, identity documents and contacts themselves (as in MyGIIS Profile Update), and does the school verify edits before they apply? | DL-18 gives parents a read-only set, but MyGIIS parity is the Phase 1 gate | HB p.35; Arch § Roadmap Phase 1; DL-18 | **Answered → DL-28** |
| OQ-39 | Do any student or guardian fields sit in the global identity and directory layer, and which cell holds a guardian whose children are in two countries? | Search across campuses, and transfers | Arch § System architecture ("staff and family directory" at the edge vs. "everything about a student stays in that student's country cell") | **Answered → DL-55** |
| OQ-40 | Architecture uses "Section" for both a segment (Pre-Primary…Higher) and a class (7B). Which product term means which? Is AEPP a programme offering? | Labels on every enrolment and class screen | Arch § Tenancy vs. § Data model; Noida Almanac; HB AEPP | **Answered → DL-29** (AEPP part → OQ-45) |
| OQ-41 | Can teachers see that a student holds a Student Pass (to apply the 90% threshold) without seeing Tier 3 immigration data? | Attendance warnings show the threshold to class teachers | Arch § Absence and leave step 4; Arch § Security | **Answered → DL-30** |
| OQ-42 | Which health alerts (allergies, medical conditions), if any, appear on the student directory card for teachers, transport and security? | Tier 3 health data vs. safety on trips and buses | HB medical conditions; Arch § Security | **Answered → DL-66** |
| OQ-43 | How long are student and guardian records kept after withdrawal or graduation, per country, and what is deleted or anonymised? | Archive and delete states in the directory | regulatory-context (retention not defined); ED Decision D12 | Open |
| OQ-44 | During migration, which system is authoritative for student data: MyGIIS, other brands' SIS, or Campus OS? | Which fields are read-only with a source chip | Arch § Integrations (MyGIIS two-way sync); OQ-27, OQ-28 | **Answered → DL-45** (systems per brand: OQ-27, OQ-28) |
| OQ-45 | Is AEPP (Academic English Preparatory Program) a programme offering with its own enrolment, or a placement inside another programme? | Decides whether an AEPP student has an AEPP enrolment or a flag on a regular one | Arch § Admission to enrolment (AEPP placement); HB § AEPP (six-month course, placement test, classes AEPP 1 and 2) | **Answered → DL-65** |
| OQ-50 | When a student moves between stage campuses of one school, is that a promotion or a campus transfer? | Transfer flow and enrolment history | Harrods Phnom Penh stage campuses (gsg-landscape) | **Answered → DL-54** |
| OQ-60 | When a promotion changes campus, does it need the approvals a campus transfer needs (both principals, SR-05), and does a promotion into another brand or country count as a promotion or as a new admission? | Year-end rollover screens and approval steps; cross-entity data moves (OQ-07) | DL-54; HB p.235; DL-49 | **Answered → DL-62, DL-63** |
| OQ-61 | When a guardian with profiles in two data locations changes their phone, email or address in one, does the change apply in the other? | Parent profile edit (DL-28) and staff guardian screens | DL-55; DL-28 | **Answered → DL-64** |

Existing questions this dictionary depends on: OQ-02, OQ-06, OQ-07, OQ-08, OQ-10, OQ-11, OQ-13, OQ-14, OQ-19, OQ-20, OQ-22, OQ-23, OQ-25.

## Source of truth and integration ownership

| Domain | Entities | Proposed authority | Consumers | Contract |
|---|---|---|---|---|
| Student identity | ST01 | Student Records (legacy authoritative per field until cutover, DL-45) | All modules, apps | Canonical `student_id`, change events |
| Enrolment | ST02, ST03 | Admissions and Enrolment creates; Student Records holds | Teaching and Learning, Attendance, Assessment, Fees, Campus Services | Enrolment events; never grants staff access |
| Guardians and family | ST04–ST07 | Student Records | Identity and roles (F01), Communication and Cases, Notifications | Verified relationship → family link |
| Identity documents, immigration | ST08, ST09 | Student Records (Admissions manages Student Pass cases) | Rules engine (thresholds), Cases (ICA) | Tier 3; only the threshold leaves (DL-30) |
| External identifiers | ST10 | Student Records | Integration hub (CBSE, IB, Cambridge, MyGIIS) | Scheme catalog per pack |
| Student login | ST11 | Identity and roles | Student app | Google Workspace SSO |
| Audit events | A14 (OBJ-11) | Platform services | Security, support, compliance | Immutable, redacted (v1.0 called this "ST15") |

## Change event candidates

| Event | Entity | Payload | Consumers | Risk policy |
|---|---|---|---|---|
| StudentCreated | ST01 | student_id | Directory, search | No PII in payload beyond IDs |
| StudentEnrolled | ST02 | enrolment_id, student_id, campus_id, class_id, academic_year_id | Timetable, Attendance, Fees, Transport, Identity (logins) | Creates logins and F01 links (SR-07, SR-11) |
| EnrolmentEnded | ST02 | enrolment_id, end_date, end_reason | Fees (refund case), Identity (end links), Attendance | Ends F01 links; history kept |
| StudentTransferred | ST02 | old and new enrolment_id, campuses | Both campuses, Identity | Cross-cell move needs OQ-07 |
| ProfileEditedByParent | ST01, ST06, ST07, ST08 | student_id, guardian_id, changed field groups | Student Records, Audit | From v1.0. DL-28 doesn't say whether the school verifies an edit before it applies; keep the verify step generic |
| GuardianRelationshipChanged | ST05 | relationship_id, student_id, status | Identity (F01), Notifications | Fail closed on unverified |
| ImmigrationStatusChanged | ST09 | owner_id, resulting attendance threshold only (DL-30) | Rules engine, Cases | Tier 3 values never in payload |
| ExternalIdentifierChanged | ST10 | student_id, scheme, status | Integration hub | Refusals recorded, not hidden |

## Implementation guardrails

From v1.0, aligned with the rules above.

- Enforce `valid_to >= valid_from`; no overlapping active records of the same kind unless an approved exception applies; every grant and link is time-bound.
- Never infer immigration status from anything but ST09. The attendance threshold is the only ST09 output that leaves Tier 3 (DL-30).
- Identity documents and Student Pass data never leave the student's data location in raw form (Arch § System architecture).
- Never name a data controller, fiduciary or processor in a screen, consent flow or notice until OQ-06 is answered.
- Passwords, tokens and full audit snapshots don't belong in this dictionary.
- Review PDPA, DPDP and other country rules, residency and retention before any schema is frozen (OQ-21, OQ-43).

## Merge notes (9 Nov 2026)

The [Student Data Dictionary v1.0](../00-sources/Global_Campus_OS_Student_Data_Dictionary_v1.md) and this file describe the same entities (ST01–ST11, F01) with the same attributes, types, keys and enums. This file keeps its tiers, status column, role visibility and DL/OQ IDs. Changes made in the merge:

| Change | Was | Now | Basis |
|---|---|---|---|
| Person | `person_id` conditional (OQ-35; v1.0 D01) | Required on ST01 and ST04 | DL-42 (Confirmed) |
| Campus key | `campus_id` FK:E06 | FK:OR04 Campus node | DL-40; Organisation dictionary |
| Operating entity | `operating_entity_id` FK:Org Catalog, requirement "?" | FK:OR07, required, copied from OR08 at creation; values still OQ-02 | DL-41 (Confirmed) |
| Tenancy | `tenant_path` group/country/campus | group/brand/brand-country/campus, plus `data_region` | DL-39, DL-40 |
| Migration authority | OQ-44 Open (v1.0 D09) | Authority register per field until cutover | DL-45 (Confirmed) |
| Name tier | v1.0 marks legal names Confidential (T2) | Kept T1 | DL-39: the global directory index holds names |
| Sensitivity labels | v1.0 Internal / Confidential / Restricted | T1 / T2 / T3, same meaning (DL-11) | DL-11 |
| Added from v1.0 | — | `ProfileEditedByParent` event, audit row in ownership, implementation guardrails | v1.0 |

v1.0's unresolved decisions map to the register; cite the OQ or DL, not the D number (which clashes with the Employee dictionary's Decision D01–D15):

| v1.0 | Topic | Now |
|---|---|---|
| D01 | Person model | DL-42 |
| D02 | Student ID format | DL-31, DL-67 |
| D03 | Country identity fields | OQ-37 |
| D04 | Parent edits, photo consent | DL-28; photo consent OQ-10 |
| D05 | Operating entity | DL-41; values OQ-02 |
| D06 | Guardian languages | OQ-25, OQ-53 |
| D07 | Custody and legal authority | OQ-11 |
| D08 | Student access | DL-68 |
| D09 | Migration authority | DL-45; systems OQ-27, OQ-28 |
| D10 | AEPP | DL-65 |
| D11 | Guardian across countries | DL-55, DL-64 |
| D12 | Retention | OQ-43 |
| D13 | Health alerts on the card | DL-66 |
| D14 | Data controller | OQ-06 |

## Readiness and lock list

**What v1.0 locks.** Entities ST01–ST11 and F01, their attributes, tiers, field groups and capabilities, business rules SR-01…SR-19, and the Confirmed decisions above. After the lock, a change needs a new DL entry (decision-log § How design direction becomes architecture), not an edit here.

**Lock answers (Henry, 13 Nov 2026).** Every item on the lock list was accepted as recommended: OQ-60 → DL-62, DL-63 · OQ-61 → DL-64 · OQ-45 → DL-65 · OQ-42 → DL-66 · OQ-36 → DL-67 · OQ-19 (students) → DL-68 · DL-23…DL-27 Confirmed.

**Stays open after the lock, with a Pending treatment in designs (AP-13):** OQ-06 controller, OQ-07 cross-entity sharing, OQ-10 consent, OQ-11 custody, OQ-13 children's data tier, OQ-37 country identity fields (ST08–ST09 stay generic), OQ-43 retention, OQ-47 Tier 3 grant approver, OQ-53 native-script names, OQ-54 adult learners. These need counsel, DPOs or brand owners, not a product call.

Not a database schema: types and keys are still proposals for data architect review. Legal authority (OQ-11) and consent (OQ-10) stay out of designs.
