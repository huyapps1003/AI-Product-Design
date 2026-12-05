# Global Campus OS — Governance Data Dictionary v0.1 (draft)

**Status:** Proposed draft, 5 Dec 2026. DL-180…DL-189 all Confirmed by Henry 5 Dec 2026 (DL-184 changed to "primary contact only", DL-185 changed to dues as warning); OQ-235…OQ-248 Open · **Owner:** Henry
**Cites:** [Architecture v1](../00-sources/Global_Campus_OS_Product_Architecture_v1.md) § High-level data model (Consent in Engagement; "a transfer is a record move"), § Security, privacy and compliance, § Integrations (regulators and boards) · GIIS Student Handbook 2025–26 (HB) p.157 (counselling after parental consent), p.168 (external events consent form; no form, no participation), p.201 (photo consent for social media), p.212 (child protection), p.234–236 (transfer policy, conditions, timelines) · [data-controller-model](../05-data-governance/data-controller-model.md) · [regulatory-context](../05-data-governance/regulatory-context.md) · [data-classification](../05-data-governance/data-classification.md) · [gsg-landscape § 5 Campus transfer matrix](../01-context/gsg-landscape.md#5-campus-transfer-matrix) · [student directory](./student-directory-data-dictionary.md) ST01, ST02, ST04, ST05, ST08, ST10 · [admin platform dictionary](./admin-platform-data-dictionary.md) PA07–PA09, A14, A17 · [cases & communications](./cases-communications-data-dictionary.md) CC01–CC07, CC12, CC15 · [organisation dictionary](./organisation-data-dictionary.md) OR03, OR04, OR06–OR08 · [fees & billing](./fees-billing-data-dictionary.md) FB05 billing account · DL-04, DL-07, DL-11, DL-18, DL-24, DL-25, DL-27, DL-31, DL-39…DL-47, DL-54, DL-62, DL-63, DL-118, DL-119, DL-128, DL-165, DL-176 · OQ-02, OQ-03, OQ-06, OQ-07, OQ-09, OQ-10, OQ-11, OQ-21, OQ-22, OQ-25, OQ-43, OQ-200…OQ-202
**Tóm tắt (VI):** Từ điển dữ liệu cho Governance (module `governance`): đồng ý (danh mục chủ đề đồng ý, yêu cầu đồng ý, bản ghi đồng ý, OBJ-17), chuyển campus và hồ sơ chia sẻ dữ liệu (OBJ-18), yêu cầu của chủ thể dữ liệu, sự cố dữ liệu và lệnh giữ dữ liệu. Các ô pháp lý (bên kiểm soát, cơ sở pháp lý, thời hạn) vẫn để trống đến khi luật sư trả lời. Henry đã xác nhận toàn bộ DL-180…DL-189 ngày 5/12/2026 (DL-184 và DL-185 có thay đổi).

> Drafted by Claude from product truth on 5 Dec 2026 for Henry's review (Henry chose "Governance: consent + transfers" as the first v1 gap on 5 Dec 2026). Admin Platform, Cases & Communications, Admissions and the Student Directory all point at "Consent (OBJ-17) and Transfer (OBJ-18), Governance, later", and DL-44 confirmed the records without fields. This file covers **what a family has agreed to, how a student moves between campuses and what data goes with them, every disclosure outside the school, and the data protection work a school must be able to show**: people's requests about their data, data incidents and legal holds. The settings these records read (purposes, retention rules, privacy notices) stay in the [admin platform dictionary](./admin-platform-data-dictionary.md) (PA07–PA09).

## How to read this file

Same layout and rules as the [Student Directory Spec](./student-directory-data-dictionary.md#how-to-read-this-file): **Known** (cited), **Confirmed** (DL by Henry), **Assumed** (DL, expect change), **Open** (OQ; keep generic in designs); tiers T1/T2/T3 (DL-11); `Y`/`N`/`C` required. Rows carry the shared common fields (`created_at`, `created_by_user_id`, `updated_at`, `updated_by_user_id`, `row_version`, `source_system_code`). Global entities (DL-39) hold no personal data; cell entities also carry `tenant_path` and `data_region` (UI term **Data location**, DL-47). GIIS facts are GIIS examples, not group rules (DL-22). People in samples are synthetic. Legal words (controller, fiduciary, lawful basis) never appear as settled; screens show "[data controller — OQ-06]" (AP-09).

## Scope

Henry chose this module on 5 Dec 2026 ("Governance: consent + transfers") and then the full width on a second card ("Full data governance", DL-180 **Confirmed**, 5 Dec 2026).

| In this dictionary | Not in this dictionary (owner) |
|---|---|
| Consent topics: what a school asks families (photos for social media, external events, counselling sessions, marketing), per brand-country | Purposes, retention rules, privacy notices (Admin Platform PA07–PA09) |
| Consent requests: a per-event or yearly ask sent to an audience | Announcements, notification sending, read acknowledgements (Cases & Communications CC12–CC16); an acknowledgement is not consent (DL-128) |
| Consent records: given, refused, withdrawn, no answer, not required, with evidence (OBJ-17) | Who is a verified guardian (Student Records ST05, DL-25) |
| Campus transfers within one academic year: request, both principals' decision, handover of data, enrolment move (OBJ-18) | Enrolment records themselves (ST02, DL-24); course changes on one campus (Student Records, new contract AD08); year-end campus changes (Classes CL06, DL-62); moves into another brand or country at year end (new admission, DL-63) |
| Sharing records: every disclosure outside the operating entity or data location (transfers B–D, regulators, boards, insurers) | Regulator export formats (each module and country pack); who may authorise sharing (OQ-07) |
| Data requests from people about their own data: access, correction, withdrawal of consent, deletion, objection | Corrections themselves (the module that owns the field, DL-43) |
| Data incidents: report, assessment, notification decisions, regulator and people notified | Security tooling and incident response (Platform services); the restricted Case engine (CC03) |
| Legal holds that pause retention for a person or record set | Retention rule definitions (PA08) and the deletion job (Platform services) |

## Modeling boundaries

- **Governance is a platform module (DL-04, DL-180).** Module `governance` already holds access review and audit (DL-165). This dictionary adds its data protection records. Capability prefix `gov` (DL-53). Entities use the prefix **GV**. The writer is the **Governance** domain for consent, sharing, requests, incidents and holds; the campus transfer (GV04, GV05) is written by **Student Records**, which also ends and starts the enrolments (DL-43). OBJ-17's owner moves from Engagement to Governance; Engagement keeps sending the asks (DL-183).
- **Consent is asked per topic, recorded per child and topic (DL-181).** A topic (GV01) names a purpose (PA07), who it is about (student, guardian, staff), whether it is standing (valid for the year) or per event, and whether it is restricted (counselling is visible only to the counsellor's team, HB p.157). A record (GV03) holds one answer for one subject and topic, with evidence. Old answers are kept; the newest one counts.
- **No answer means no (DL-182).** Known for GIIS external events: a student whose consent form isn't in by the due date is not included (HB p.168). Every screen that depends on consent shows the chip (AP-10): Consent given · Refused · Withdrawn · No answer · Not required. No answer is treated like Refused for processing, and counted separately for follow-up.
- **The primary contact answers for a child (DL-184, Henry 5 Dec 2026).** Only the guardian with contact priority 1 on the child's verified relationships (ST05 `contact_priority` = 1, `verification_status` VERIFIED, DL-25) can answer. Other guardians' messages are passed to the primary contact; they aren't recorded as answers. When the primary contact changes, answers already given stay valid until the new primary contact answers. Whether and from what age a student may answer for themselves is a country setting left empty until counsel answers (OQ-236; SG teenagers may consent if they understand the notice, IN needs verifiable parental consent under 18, regulatory-context). Disputes between guardians about custody stay with OQ-11.
- **In v1, staff record answers; families answer in the Parent app later (DL-183, DL-118).** The campus office records paper, email or MyGIIS answers with evidence (scan, email reference). The ask itself goes out through Communications (CC15 notification, optional announcement CC12). When the Parent app comes, guardians answer there and the same record is written with channel `PARENT_APP`.
- **Withdrawal applies from the moment it is recorded (DL-182).** It never deletes what was already done lawfully (a published photo needs a separate takedown task, OQ-239). The withdrawn record stays as evidence.
- **A campus transfer is a record move, not a new student (Arch; DL-24, DL-31, DL-185).** One transfer (GV04) runs on one CAMPUS_TRANSFER case (CC01): the family asks, the origin Principal holds the exit interview, both Principals decide, the old enrolment ends `CAMPUS_TRANSFER`, a new one starts linked by `previous_enrolment_id`, and the Student ID stays. Known GIIS SG timelines: acknowledge in 2 working days, decide within 3 weeks, profile updated within 3 working days; conditions: one month's notice, no pending dues (HB p.234–236); in Campus OS both are warnings to the principals, not blocks (DL-185, Henry 5 Dec 2026).
- **The transfer type decides what can be designed (DL-185, gsg-landscape § 5).** Type A (same operating entity, same data location) is designed in full. Types B (other entity, same data location), C (other country) and D (other brand) are recorded with a sharing record and stop at "Waiting for data sharing rules · OQ-07" before any data moves. Within-year moves across brands or countries are new admissions at the receiving school until OQ-07 is answered (as DL-63 does at year end).
- **What moves on a transfer is a handover list (DL-186).** The profile, guardians, contacts, documents and enrolment history are the student's and follow them (same data location). Module history (marks, attendance summary, cases, fee account) stays with the origin enrolment and is readable by the receiving campus as history. Tier 3 records (medical, SEN outcome, child protection, immigration) never move by default: each one is a handover item the holder releases or holds, with a reason (DL-186, A17).
- **Every disclosure outside the operating entity or data location writes a sharing record (DL-187).** Transfers of type B–D, regulator and board submissions (ICA, CBSE, IB, Cambridge), insurers and any one-off disclosure. The record names recipient, data set, purpose (PA07) and the authority slot, which stays empty with a pending marker (OQ-07). Module exports to regulators write it automatically.
- **People's requests about their own data run on a Case (DL-188).** A DATA_REQUEST case (family GOVERNANCE) goes to the brand-country Data Protection Lead (DL-176), who checks identity, routes corrections to the module that owns the field (DL-43), assembles access copies (Tier 3 included only with the holder's release) and closes with a dated reply. Deadlines per country are empty until counsel sets them (OQ-243).
- **Data incidents are restricted cases with a clock (DL-189).** Anyone can report a suspected incident. The Data Protection Lead assesses it, records whether it must be notified and to whom, and the times regulator and people were told. Known for India: notify affected people at once and the Board with a full report within 72 hours (regulatory-context). Singapore timings stay pending (OQ-245).
- **A legal hold pauses deletion, nothing else (DL-189).** A hold on a person or record set stops retention rules (PA08 `legal_hold_allowed`) until it is lifted, with a reason and a linked case. It never hides or changes the records.
- **Cell, not global.** Consent topics are global definitions per brand-country (T1). Requests, records, transfers, sharing records, data requests, incidents and holds live in the subject's data location (DL-39). A type C transfer writes a sharing record on both sides.

## Entities

| ID | Entity | Home | Status |
|---|---|---|---|
| GV01 | Consent Topic | Global | Structure Confirmed (DL-44 consent fields); entity Confirmed (DL-181); list Open (OQ-235) |
| GV02 | Consent Request | Cell | Known need (HB p.168 per-event forms); model Confirmed (DL-183) |
| GV03 | Consent Record | Cell | Structure Confirmed (DL-44: subject, given by, purpose, status, evidence, valid dates); rules Confirmed (DL-182, DL-184) |
| GV04 | Campus Transfer | Cell | Known (HB p.234–236; Arch "a transfer is a record move"); model Confirmed (DL-185) |
| GV05 | Transfer Handover Item | Cell | Confirmed (DL-186) |
| GV06 | Sharing Record | Cell | Structure Confirmed (DL-44); entity Confirmed (DL-187); authority Open (OQ-07) |
| GV07 | Data Request | Cell | Known need (regulatory-context: rights under PDPA and DPDP); model Confirmed (DL-188) |
| GV08 | Data Incident | Cell | Known need (regulatory-context breach notification; PowerSchool breach); model Confirmed (DL-189) |
| GV09 | Legal Hold | Cell | Known need (PA08 `legal_hold_allowed`); model Confirmed (DL-189) |

Referenced, not redefined: Person, A14, A17, PA07, PA08, PA09 (admin platform); ST01, ST02, ST04, ST05, ST08 (student directory); OR03, OR04, OR06, OR07 (organisation); CC01, CC03, CC06, CC12, CC15 (cases & communications); AC02, AC06, AC07 (academic structure); CL02, CL04, CL06 (classes); FB05 (fees).

## Detailed attribute dictionary

### GV01 — Consent Topic

**Purpose:** One thing a school asks permission for, per brand-country, versioned (DL-181).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| consent_topic_id | UUID | PK | Y | T1 | Assumed | One row per version. |
| topic_code | VARCHAR(40) | — | Y | T1 | Assumed; list Open (OQ-235) | GIIS examples (Known): `PHOTO_SOCIAL_MEDIA` (HB p.201), `EXTERNAL_EVENT` (HB p.168), `COUNSELLING_SESSIONS` (HB p.157). Candidates: `MARKETING_CONTACT` (AD01, OQ-69), `APAAR_ID` (IN, RES-F05), `PHOTO_IN_SYSTEM` (ST01 `photo_ref`, OQ-10). |
| brand_country_node_id | UUID | FK:OR03 | Y | T1 | Assumed | Group templates copied per brand-country, like case policies (DL-121). |
| purpose_code | VARCHAR(40) | FK:PA07 | Y | T1 | Confirmed (DL-44) | Links the topic to the purpose catalogue. |
| label, family_text_ref | VARCHAR(120), UUID | — | Y | T1 | Assumed | Plain wording shown to families; languages OQ-25. |
| subject_type | ENUM | — | Y | T1 | Assumed | STUDENT, GUARDIAN, STAFF. |
| answered_by | ENUM | — | Y | T1 | Confirmed (DL-184); student age rule Open (OQ-236) | GUARDIAN (the primary contact, DL-184), GUARDIAN_OR_STUDENT_FROM_AGE (age from country setting `governance.student_consent_age`, empty until OQ-236), SELF (adults). |
| consent_mode | ENUM | — | Y | T1 | Confirmed (DL-181) | STANDING (valid until `valid_to` or withdrawn), PER_EVENT (one GV02 request per event). |
| renews | ENUM | — | Y | T1 | Assumed; Open (OQ-237) | NEVER, EACH_ACADEMIC_YEAR. Standing topics renewing each year are re-asked at rollover. |
| default_without_answer | ENUM | — | Y | T1 | Known for events (HB p.168); Assumed for others (DL-182) | Always NOT_GIVEN in v1. Field kept so counsel can mark a topic NOT_REQUIRED. |
| restricted | BOOLEAN | — | Y | T1 | Confirmed (DL-181) | True for COUNSELLING_SESSIONS: records visible only to the named team (Wellbeing, later) and the Data Protection Lead. |
| evidence_required | ENUM[] | — | Y | T1 | Assumed; DPDP method Open (OQ-238) | SIGNED_FORM, EMAIL, PARENT_APP, MYGIIS, VERBAL_NOTED. India topics need a verifiable method (regulatory-context). |
| notice_id | UUID | FK:PA09 | N | T1 | Assumed | The notice the family is pointed to. |
| topic_status | ENUM | — | Y | T1 | Assumed | DRAFT, ACTIVE, RETIRED. Activating needs the brand-country Data Protection Lead (DL-176). |

### GV02 — Consent Request

**Purpose:** An ask sent to an audience for one topic, with a due date: an external event, the yearly photo consent (DL-183).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| consent_request_id | UUID | PK | Y | T1 | Assumed | |
| consent_topic_id | UUID | FK:GV01 | Y | T1 | Assumed | |
| campus_id | UUID | FK:OR04 | Y | T1 | Assumed | |
| title, event_date, event_details | VARCHAR, DATE, TEXT | — | Y / C / N | T1 | Known need (HB p.168 "external competitions/events") | `event_date` required for PER_EVENT topics. |
| audience_rule | JSON | — | Y | T1 | Confirmed pattern (DL-128) | Campus, programme offering, grade, class, house or a named student list (team selections, HB p.168). |
| due_date | DATE | — | Y | T1 | Known (HB p.168 "by the due date") | After it, no answer counts as NOT_GIVEN. |
| announcement_id | UUID | FK:CC12 | N | T1 | Confirmed (DL-183) | The message families receive. |
| request_status | ENUM | — | Y | T1 | Assumed | DRAFT, SENT, CLOSED, CANCELLED. |
| counts | derived | — | — | T1 | Assumed | Given, refused, no answer, not required. Shown to the teacher in charge. |

### GV03 — Consent Record (OBJ-17)

**Purpose:** One answer for one subject and topic (DL-44 structure).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| consent_record_id | UUID | PK | Y | T1 | Confirmed (DL-44) | |
| consent_topic_id | UUID | FK:GV01 | Y | T1 | Confirmed (DL-44 "purpose") | |
| consent_request_id | UUID | FK:GV02 | C | T1 | Assumed | Required for PER_EVENT topics. |
| subject_person_id | UUID | FK:Person | Y | T1 | Confirmed (DL-44 "subject") | Usually the student. |
| student_id | UUID | FK:ST01 | C | T1 | Assumed | When the subject is a student. |
| given_by_person_id | UUID | FK:Person | C | T2 | Confirmed (DL-44 "given by") | The primary-contact guardian (DL-184) or the student. Empty for NOT_GIVEN and NOT_REQUIRED. |
| relationship_id | UUID | FK:ST05 | C | T2 | Confirmed (DL-184) | The verified relationship with contact priority 1 at the time of the answer. |
| consent_status | ENUM | — | Y | T1 | Confirmed values (DL-44, AP-10) plus NOT_GIVEN (DL-182) | GIVEN, REFUSED, WITHDRAWN, NOT_GIVEN (no answer by the due date), NOT_REQUIRED. |
| channel | ENUM | — | C | T2 | Confirmed (DL-183) | SIGNED_FORM, EMAIL, MYGIIS, PARENT_APP (later), VERBAL_NOTED, SYSTEM (NOT_GIVEN at due date). |
| evidence_ref | UUID | — | C | T2 | Confirmed (DL-44 "evidence") | Scan or email in the document store. Required unless channel is PARENT_APP or SYSTEM. |
| verification_method | VARCHAR(60) | — | N | T2 | Open (OQ-238) | India: reliable ID or DigiLocker (regulatory-context); empty elsewhere. |
| notice_version | INTEGER | — | N | T1 | Assumed | Version of PA09 shown when answered. |
| answered_at | TIMESTAMPTZ | — | C | T1 | Assumed | |
| valid_from, valid_to | DATE | — | Y / N | T1 | Confirmed (DL-44 "valid dates") | `valid_to` = end of the academic year (AC07) for EACH_ACADEMIC_YEAR topics; event date for PER_EVENT. |
| recorded_by_user_id | UUID | FK:A01 | Y | T1 | Confirmed (DL-183) | Campus office in v1. |
| superseded_by_id | UUID | FK:GV03 | N | T1 | Confirmed (DL-182) | A newer answer supersedes; nothing is overwritten. |

The **current status** of a subject × topic is the newest non-superseded record whose dates cover today (DL-182). Only the primary contact's answers are records (DL-184). No record = NOT_GIVEN.

### GV04 — Campus Transfer (OBJ-18)

**Purpose:** One student's move from one campus to another inside an academic year (DL-54, DL-185).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| transfer_id | UUID | PK | Y | T1 | Assumed | Shown as "TR-{year}-{seq}". |
| student_id | UUID | FK:ST01 | Y | T1 | Known | |
| from_enrolment_id | UUID | FK:ST02 | Y | T1 | Known (DL-24) | Must be ENROLLED. |
| to_campus_id | UUID | FK:OR04 | Y | T1 | Known (HB p.235) | Never a stage campus of the same school at year end: that is a promotion (DL-54, DL-62). |
| to_programme_offering_id | UUID | FK:AC06 | Y | T1 | Assumed | Same curriculum; a change of course is a course change, not a transfer (HB p.234). |
| to_grade_level_id | UUID | FK:AC02 | Y | T1 | Assumed | Same grade level. |
| transfer_type | ENUM | — | Y | T1 | Known types (gsg-landscape § 5); derived (DL-185) | A_SAME_ENTITY, B_OTHER_ENTITY, C_OTHER_COUNTRY, D_OTHER_BRAND. From OR08 operator and OR06 data location of both campuses; an unknown operator (OQ-02) shows "Type pending · OQ-02". |
| requested_on, requested_via | DATE, ENUM | — | Y | T1 | Known (HB p.235 "applied online in myGIIS") | MYGIIS, PARENT_APP (later), IN_PERSON (recorded by the office). |
| requested_start_date | DATE | — | Y | T1 | Known (HB p.235 one month's notice) | Warning, not block, if under one month (`governance.transfer_notice_days`, GIIS SG 30). |
| reason | VARCHAR(400) | — | N | T2 | Assumed | Family's words. |
| case_id | UUID | FK:CC03 | Y | T1 | Known (CC01 CAMPUS_TRANSFER) | Acknowledge 2 working days; decide in 3 weeks; profile in 3 working days (HB p.235–236). |
| exit_interview_on | DATE | — | N | T2 | Known (HB p.235) | Origin Principal. |
| dues_check | ENUM | — | Y | T1 | Known (HB p.235 "no pending dues"); read from Fees (FB05) | CLEAR, DUES_PENDING, NOT_CHECKED. DUES_PENDING is a warning to both principals, never a block (DL-185, Henry 5 Dec 2026, overriding the HB p.235 condition in the product); the Transfer Certificate still waits for dues (HB p.236, Finance). |
| seat_check | ENUM | — | Y | T1 | Known (HB p.235 "criteria and vacancies") | AVAILABLE, WAITLIST, NOT_AVAILABLE, from the receiving class plan (CL02). |
| origin_decision, receiving_decision | ENUM | — | C | T1 | Known (HB p.235 both principals) | APPROVE, REJECT. From CC06 lines. |
| sharing_record_id | UUID | FK:GV06 | C | T1 | Confirmed (DL-187) | Required for types B–D. |
| new_enrolment_id | UUID | FK:ST02 | C | T1 | Known (DL-24) | Set when applied. |
| transfer_status | ENUM | — | Y | T1 | Confirmed (DL-185) | REQUESTED, IN_REVIEW, APPROVED, REJECTED, WAITING_FOR_SHARING_RULES (types B–D), APPLIED, CANCELLED. |
| applied_at | TIMESTAMPTZ | — | C | T1 | Known (HB p.236 profile within 3 working days) | |

### GV05 — Transfer Handover Item

**Purpose:** One record set and what happens to it on a transfer (DL-186).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| handover_item_id | UUID | PK | Y | T1 | Assumed | |
| transfer_id | UUID | FK:GV04 | Y | T1 | Assumed | |
| record_group | ENUM | — | Y | T1 | Confirmed (DL-186) | PROFILE, GUARDIANS_CONTACTS, DOCUMENTS, ENROLMENT_HISTORY, ASSESSMENT_HISTORY, ATTENDANCE_SUMMARY, CASES, FEE_ACCOUNT, MEDICAL, SEN_OUTCOME, CHILD_PROTECTION, IMMIGRATION, CONSENTS. |
| tier | ENUM | — | Y | T1 | Known (DL-11) | T1, T2, T3. |
| handling | ENUM | — | Y | T1 | Confirmed (DL-186) | MOVES (follows the student), HISTORY_READ (stays at origin, readable by receiving campus), STAYS (not visible to receiving campus), HOLDER_DECIDES (T3). |
| holder_user_id | UUID | FK:A01 | C | T1 | Assumed | For HOLDER_DECIDES: the Tier 3 holder at origin (nurse, counsellor, Designated Person, registrar). |
| holder_decision | ENUM | — | C | T1 | Assumed | RELEASE, HOLD. HOLD needs a reason; a released item grants the receiving holder an A17 type grant for this student only. |
| decided_at, reason | TIMESTAMPTZ, VARCHAR(400) | — | C | T2 | Assumed | |

Default handling (DL-186): PROFILE, GUARDIANS_CONTACTS, DOCUMENTS, ENROLMENT_HISTORY, CONSENTS → MOVES (consents restart per campus for PER_EVENT topics; standing ones are re-asked, OQ-241); ASSESSMENT_HISTORY, ATTENDANCE_SUMMARY, FEE_ACCOUNT → HISTORY_READ; CASES → STAYS (family-visible case headers HISTORY_READ); MEDICAL, SEN_OUTCOME, CHILD_PROTECTION, IMMIGRATION → HOLDER_DECIDES. For types B–D nothing moves until the sharing record has an authority (OQ-07).

### GV06 — Sharing Record

**Purpose:** Proof of every disclosure outside the operating entity or data location (DL-44, DL-187).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| sharing_record_id | UUID | PK | Y | T1 | Confirmed (DL-44) | |
| sharing_kind | ENUM | — | Y | T1 | Confirmed (DL-187) | TRANSFER, REGULATOR, EXAM_BOARD, INSURER, LAW_ENFORCEMENT, OTHER. |
| from_entity_id | UUID | FK:OR07 | C | T1 | Confirmed slot (DL-41); value Open (OQ-02) | Shows "[operating entity — OQ-02]" when unknown. |
| from_data_region | VARCHAR(20) | FK:OR06 | Y | T1 | Confirmed (DL-39) | |
| recipient_name, recipient_entity_id | VARCHAR(200), UUID | FK:OR07 | Y / N | T1 | Assumed | E.g. "ICA", "CBSE", "IB Organization", receiving school's entity. |
| to_data_region | VARCHAR(20) | — | N | T1 | Assumed | Outside GSG for external recipients. |
| subject_scope | JSON | — | Y | T1 | Assumed | One student, a list, or a cohort rule (CBSE list of candidates). |
| data_set | ENUM[] | — | Y | T1 | Assumed | Record groups as GV05. |
| purpose_code | VARCHAR(40) | FK:PA07 | Y | T1 | Confirmed (DL-44) | |
| authority_basis | VARCHAR(200) | — | N | T1 | Open (OQ-07, OQ-09) | Empty shows "Authority pending · OQ-07". |
| source_ref | VARCHAR(80) | — | Y | T1 | Assumed | Transfer ID, export job, case number. |
| shared_at, shared_by_user_id | TIMESTAMPTZ, UUID | FK:A01 | C | T1 | Assumed | Empty while WAITING. |
| sharing_status | ENUM | — | Y | T1 | Assumed | DRAFT, WAITING_FOR_AUTHORITY, SHARED, CANCELLED. |

### GV07 — Data Request

**Purpose:** A person's request about their own data, or a child's data by a guardian (DL-188).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| data_request_id | UUID | PK | Y | T1 | Assumed | |
| request_type | ENUM | — | Y | T1 | Known need (regulatory-context); list Confirmed (DL-188); per country Open (OQ-242) | ACCESS_COPY, CORRECTION, WITHDRAW_CONSENT, DELETION, OBJECTION, COMPLAINT_TO_DPO. |
| subject_person_id | UUID | FK:Person | Y | T1 | Assumed | |
| requester_person_id | UUID | FK:Person | Y | T2 | Assumed | Subject or a verified guardian (DL-25). Requests by others (lawyers, former staff) are recorded as OTHER requester with name only. |
| identity_checked | ENUM | — | Y | T1 | Assumed | NOT_YET, VERIFIED, FAILED. Nothing is released before VERIFIED. |
| case_id | UUID | FK:CC03 | Y | T1 | Confirmed (DL-188) | Case type DATA_REQUEST (family GOVERNANCE, RESTRICTED). |
| brand_country_node_id | UUID | FK:OR03 | Y | T1 | Assumed | Routes to that Data Protection Lead (DL-176). |
| due_date | DATE | — | C | T1 | Open (OQ-243) | From country setting `governance.data_request_due_days`; empty shows "Deadline pending · OQ-243". |
| routed_items | JSON | — | N | T1 | Assumed (DL-43) | One line per module asked to correct, copy or delete, with its owner and status. |
| outcome | ENUM | — | C | T1 | Assumed | COMPLETED, PARTLY_COMPLETED, REFUSED_WITH_REASON, WITHDRAWN. |
| reply_ref | UUID | — | C | T2 | Assumed | The dated reply sent. |

### GV08 — Data Incident

**Purpose:** A suspected or confirmed breach of personal data and what was done about it (DL-189).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| incident_id | UUID | PK | Y | T1 | Assumed | "DI-{year}-{seq}". |
| reported_by_user_id, reported_at | UUID, TIMESTAMPTZ | FK:A01 | Y | T2 | Assumed | Any staff member can report. |
| detected_at | TIMESTAMPTZ | — | Y | T2 | Assumed | Starts the clock. |
| campus_ids | UUID[] | FK:OR04 | Y | T1 | Assumed | |
| incident_kind | ENUM | — | Y | T2 | Assumed | WRONG_RECIPIENT, LOST_DEVICE_OR_PAPER, UNAUTHORISED_ACCESS, SUPPORT_CREDENTIAL, VENDOR, OTHER. SUPPORT_CREDENTIAL: research §08 (PowerSchool). |
| data_tiers_involved | ENUM[] | — | Y | T2 | Assumed | T1, T2, T3. |
| people_affected_count | INTEGER | — | N | T2 | Assumed | Estimate allowed. |
| case_id | UUID | FK:CC03 | Y | T1 | Confirmed (DL-189) | Case type DATA_INCIDENT (RESTRICTED). |
| assessment | ENUM | — | C | T2 | Assumed | NOT_A_BREACH, BREACH_NOT_NOTIFIABLE, BREACH_NOTIFIABLE. Who decides "notifiable" per country: OQ-244. |
| regulator_deadline_at | TIMESTAMPTZ | — | C | T2 | Known for IN (72 h full report, regulatory-context); SG Open (OQ-245) | From country setting `governance.breach_report_hours`. |
| regulator_notified_at, people_notified_at | TIMESTAMPTZ | — | C | T2 | Known need (regulatory-context) | |
| sharing_record_id | UUID | FK:GV06 | N | T1 | Assumed | When notifying a regulator discloses data. |
| incident_status | ENUM | — | Y | T1 | Assumed | REPORTED, ASSESSING, CONTAINED, NOTIFIED, CLOSED. |

### GV09 — Legal Hold

**Purpose:** Stops retention deletion for a person or record set while a dispute, investigation or regulator request is open (DL-189).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| legal_hold_id | UUID | PK | Y | T1 | Assumed | |
| hold_scope | JSON | — | Y | T1 | Assumed | Person, student, case, or record type × campus. |
| reason, case_id | VARCHAR(400), UUID | FK:CC03 | Y / N | T2 | Assumed | |
| placed_by_user_id, placed_at | UUID, TIMESTAMPTZ | FK:A01 | Y | T1 | Assumed | Data Protection Lead; who else may place one: OQ-246. |
| review_on | DATE | — | Y | T1 | Assumed | Reminder only; a hold never lifts itself. |
| lifted_at, lifted_by_user_id | TIMESTAMPTZ, UUID | FK:A01 | C | T1 | Assumed | |
| hold_status | ENUM | — | Y | T1 | Assumed | ACTIVE, LIFTED. |

## Cardinality and referential integrity

| Parent | Child | Cardinality | FK | Meaning | Status |
|---|---|---|---|---|---|
| PA07 | GV01 | 1 → 0..N | purpose_code | Topics serve a purpose | Confirmed (DL-44) |
| OR03 | GV01 | 1 → 0..N | brand_country_node_id | Topics per brand-country | Confirmed (DL-181) |
| GV01 | GV02 | 1 → 0..N | consent_topic_id | Per-event asks | Assumed |
| GV01 | GV03 | 1 → 0..N | consent_topic_id | Answers | Confirmed (DL-44) |
| GV02 | GV03 | 1 → 0..N | consent_request_id | One answer per child per request | Assumed |
| ST05 | GV03 | 1 → 0..N | relationship_id | Answer given by the primary contact (contact priority 1, verified) | Confirmed (DL-184) |
| ST02 | GV04 | 1 → 0..1 open | from_enrolment_id | One open transfer per enrolment | Assumed |
| GV04 | ST02 | 1 → 0..1 | new_enrolment_id | Linked by `previous_enrolment_id` | Confirmed (DL-24) |
| GV04 | CC03 | 1 → 1 | case_id | CAMPUS_TRANSFER case | Known (CC01) |
| GV04 | GV05 | 1 → 1..N | transfer_id | Handover list | Confirmed (DL-186) |
| GV04 | GV06 | 1 → 0..1 | sharing_record_id | Types B–D | Confirmed (DL-187) |
| GV07, GV08 | CC03 | 1 → 1 | case_id | DATA_REQUEST, DATA_INCIDENT cases | Assumed |
| GV09 | PA08 | pauses | hold_scope | Retention skips held records | Known need (PA08) |

## Field visibility by role

`M` manage, `A` approve, `V` view, `C` counts only, `S` status chip only, `O` own, `—` none. Cells follow DL-181…DL-189 (Confirmed 5 Dec 2026); individual cells not otherwise cited are Assumed.

| Record | Campus office / Admissions | Class teacher, teacher in charge | Principal | Receiving Principal | Tier 3 holder (nurse, counsellor, DPCP) | Data Protection Lead | Global Admin | Guardian (Parent app, later) |
|---|---|---|---|---|---|---|---|---|
| Consent topics | V | V | V | — | V | M (own country) | M (group templates) | V (text) |
| Consent requests | M | M (own event) | V | — | — | V | — | O |
| Consent status (chip) | V | S (own class or event) | V | V after transfer | S | V | — | O |
| Consent evidence, given by | M | — | V | — | — | V | — | O |
| Restricted topics (counselling) | — | — | — | — | M (own team) | V | — | O |
| Transfer request, checks | M | — | A (origin) | A (receiving) | — | V | — | O |
| Handover list | V | — | V | V | A (own T3 items) | V | — | — |
| Sharing records | V (own campus) | — | V | V (own transfers) | — | M | V | — |
| Data requests | create on behalf | — | V (own campus) | — | routed lines | M | V | O (later) |
| Data incidents | report | report | V (own campus) | — | report | M | V | — |
| Legal holds | — | — | V | — | — | M | V | — |

## Enumerations (candidates, DL-27 rule)

| Entity | Field | Values |
|---|---|---|
| GV01 | subject_type | STUDENT, GUARDIAN, STAFF |
| GV01 | answered_by | GUARDIAN, GUARDIAN_OR_STUDENT_FROM_AGE, SELF |
| GV01 | consent_mode | STANDING, PER_EVENT |
| GV01 | renews | NEVER, EACH_ACADEMIC_YEAR |
| GV01 | topic_status | DRAFT, ACTIVE, RETIRED |
| GV02 | request_status | DRAFT, SENT, CLOSED, CANCELLED |
| GV03 | consent_status | GIVEN, REFUSED, WITHDRAWN, NOT_GIVEN, NOT_REQUIRED |
| GV03 | channel | SIGNED_FORM, EMAIL, MYGIIS, PARENT_APP, VERBAL_NOTED, SYSTEM |
| GV04 | transfer_type | A_SAME_ENTITY, B_OTHER_ENTITY, C_OTHER_COUNTRY, D_OTHER_BRAND |
| GV04 | transfer_status | REQUESTED, IN_REVIEW, APPROVED, REJECTED, WAITING_FOR_SHARING_RULES, APPLIED, CANCELLED |
| GV04 | dues_check | CLEAR, DUES_PENDING, NOT_CHECKED |
| GV04 | seat_check | AVAILABLE, WAITLIST, NOT_AVAILABLE |
| GV05 | handling | MOVES, HISTORY_READ, STAYS, HOLDER_DECIDES |
| GV05 | holder_decision | RELEASE, HOLD |
| GV06 | sharing_kind | TRANSFER, REGULATOR, EXAM_BOARD, INSURER, LAW_ENFORCEMENT, OTHER |
| GV06 | sharing_status | DRAFT, WAITING_FOR_AUTHORITY, SHARED, CANCELLED |
| GV07 | request_type | ACCESS_COPY, CORRECTION, WITHDRAW_CONSENT, DELETION, OBJECTION, COMPLAINT_TO_DPO |
| GV07 | outcome | COMPLETED, PARTLY_COMPLETED, REFUSED_WITH_REASON, WITHDRAWN |
| GV08 | incident_kind | WRONG_RECIPIENT, LOST_DEVICE_OR_PAPER, UNAUTHORISED_ACCESS, SUPPORT_CREDENTIAL, VENDOR, OTHER |
| GV08 | assessment | NOT_A_BREACH, BREACH_NOT_NOTIFIABLE, BREACH_NOTIFIABLE |
| GV08 | incident_status | REPORTED, ASSESSING, CONTAINED, NOTIFIED, CLOSED |
| GV09 | hold_status | ACTIVE, LIFTED |
| CC01 | case type (new) | DATA_REQUEST, DATA_INCIDENT (family GOVERNANCE, RESTRICTED); CAMPUS_TRANSFER existing |

### Status chips (proposed, AP-14)

| List | Value → screen label → chip |
|---|---|
| Consent (AP-10) | GIVEN → Consent given → success · REFUSED → Refused → error · WITHDRAWN → Withdrawn → error (outlined) · NOT_GIVEN → No answer → warning · NOT_REQUIRED → Not required → default |
| Consent request | SENT → {n} of {m} answered · due {date} → info · CLOSED → Closed → default |
| Transfer | REQUESTED → Requested → info · IN_REVIEW → With principals · day {n} of 15 → info · APPROVED → Approved → success · WAITING_FOR_SHARING_RULES → Pending · OQ-07 → pending · APPLIED → Moved {date} → success · REJECTED → Not approved → error |
| Transfer type | A → Same school group entity → default · B/C/D → Other entity / Other country / Other brand → warning |
| Handover item | MOVES → Moves → success · HISTORY_READ → History only → info · STAYS → Stays → default · HOLDER_DECIDES → Holder decides → warning · HOLD → Held → error |
| Sharing record | SHARED → Shared {date} → success · WAITING_FOR_AUTHORITY → Authority pending · OQ-07 → pending |
| Data request | open → Due {date} or Deadline pending · OQ-243 → info/pending · COMPLETED → Completed → success |
| Incident | REPORTED, ASSESSING → Assessing · {h} h left → error · NOTIFIED → Notified → warning · CLOSED → Closed → default |
| Legal hold | ACTIVE → On hold → warning · LIFTED → Lifted → default |

## Business rules

- **GV-R01 (Assumed, DL-182; Known HB p.168):** A student without a GIVEN record for a PER_EVENT topic by the due date is NOT_GIVEN and is not included in the event list. The event list shows them under "No answer".
- **GV-R02 (Confirmed, DL-184):** Only the guardian with contact priority 1 and a VERIFIED relationship can answer for a child; the record dialog offers no one else. If the child has no verified primary contact, the screen says "No primary contact to answer · fix in Guardians" and the status stays NOT_GIVEN. A change of primary contact keeps existing answers until the new primary contact answers.
- **GV-R03 (Assumed, DL-182):** Recording WITHDRAWN takes effect at once; screens and exports that depend on the topic update the same day; already published material gets a takedown task (OQ-239).
- **GV-R04 (Assumed, DL-181):** Restricted topics (counselling) show their status only to the named team and the Data Protection Lead; others see nothing, not even that a record exists.
- **GV-R05 (Assumed, DL-183):** EACH_ACADEMIC_YEAR topics are re-asked at rollover (CL06) and old answers end at the year's end date (AC07).
- **GV-R06 (Known HB p.235; Confirmed DL-185):** A transfer can be approved only when both principals approve. Pending dues and less than one month's notice are warnings shown to both principals, not blocks (Henry, 5 Dec 2026). The case clock is acknowledge 2 working days, decide in 3 weeks.
- **GV-R07 (Known DL-24, DL-31):** Applying a transfer ends the old enrolment `CAMPUS_TRANSFER` (status TRANSFERRED_OUT) the day before the start date and creates a new ENROLLED one with `previous_enrolment_id`; Student ID, Person and guardians stay. Class placement at the receiving campus follows Classes (CL04).
- **GV-R08 (Assumed, DL-185):** Types B–D stop at WAITING_FOR_SHARING_RULES with a sharing record in WAITING_FOR_AUTHORITY; no data moves and no new enrolment is created until OQ-07 is answered.
- **GV-R09 (Assumed, DL-186):** Tier 3 handover items stay HOLDER_DECIDES until the origin holder releases or holds them; a release grants the receiving holder access to that student only (A17), logged with purpose (AR-10).
- **GV-R10 (Assumed, DL-187):** Every export to a regulator, exam board or insurer writes a sharing record automatically; a manual disclosure can't be marked done without one.
- **GV-R11 (Assumed, DL-188):** No copy is sent and no deletion is run until identity is VERIFIED. A deletion request never deletes records under a legal hold or a retention rule that requires keeping them; the reply says which.
- **GV-R12 (Assumed, DL-189):** A DATA_INCIDENT case is RESTRICTED from creation; the Data Protection Lead and Campus Leader are told at once; the regulator clock shows only where the country setting exists.
- **GV-R13 (Assumed, DL-189):** Retention (PA08) skips any record covered by an ACTIVE legal hold.
- **GV-R14 (AR-04, DL-176):** No consent text, reply, notice or export names a controller; show "[data controller — OQ-06]".

## Events

ConsentRequested, ConsentRecorded, ConsentWithdrawn (dependent modules refresh lists), ConsentExpired (year end), TransferRequested, TransferDecided, TransferApplied (Student Records ends and creates enrolments; Classes, Attendance, Fees, Assessment re-read the enrolment), HandoverItemReleased, SharingRecorded, DataRequestOpened/Closed, IncidentReported (Data Protection Lead, Campus Leader), IncidentNotified, LegalHoldPlaced/Lifted (retention job). Payloads carry IDs and `tenant_path` only (DL-45).

## Capabilities (DL-53 naming)

Existing: `gov.purpose.manage`, `gov.retention.manage`, `gov.notice.manage`, `gov.audit.view`, `gov.case.view_all`, `admissions.enrolment.transfer`. New, added to the [permission catalogue](../04-access/permission-catalogue.md): `gov.consent_topic.manage` · `gov.consent.view`, `gov.consent.record`, `gov.consent.request`, `gov.consent.view_restricted` · `student.transfer.request`, `student.transfer.approve`, `student.transfer.handover` · `gov.sharing.view`, `gov.sharing.record` · `gov.data_request.manage` · `gov.incident.report`, `gov.incident.manage` · `gov.legal_hold.manage`.

## Decisions (DL-180…DL-189, all Confirmed by Henry 5 Dec 2026)

| ID | Decision | Why |
|---|---|---|
| DL-180 | **Confirmed** (Henry, 5 Dec 2026, decision card "Full data governance"). Governance scope: consent topics, requests and records (OBJ-17); campus transfers with handover lists and sharing records (OBJ-18); data requests, data incidents and legal holds (OBJ-37, OBJ-38). Module `governance`, entities GV01–GV09, capability prefix `gov` (transfers `student`). Consent owner moves from Engagement to Governance | Henry chose this gap and the full width on 5 Dec 2026. Merged modules already point at OBJ-17 and OBJ-18; DPDP core duties (consent, rights, breach) start ≈ May 2027 |
| DL-181 | **Confirmed** (Henry, 5 Dec 2026, decision card "As proposed"). Consent is asked per topic: a brand-country catalogue linked to a purpose (PA07), with subject, who answers, standing or per event, yearly renewal and a restricted flag | Matches the three GIIS consents in the handbook (photos, events, counselling) and DL-44's structure |
| DL-182 | **Confirmed** (Henry, 5 Dec 2026, decision card "As proposed"). No answer by the due date means not given; withdrawal works at once and keeps the record; newest answer counts, nothing is overwritten | Known for events (HB p.168); safe default for children's data (PDPC, DPDP) |
| DL-183 | **Confirmed** (Henry, 5 Dec 2026, decision card "As proposed"). Asks go out through Communications; in v1 the campus office records answers with evidence; families answer in the Parent app later, writing the same record | v1 is the staff web app (DL-118); MyGIIS forms today |
| DL-184 | **Confirmed CHANGED** (Henry, 5 Dec 2026, decision card "Primary contact only"; proposed was "any verified guardian, refusal wins"). Only the guardian with contact priority 1 on a verified relationship answers for a child; other guardians' answers are not recorded; answers stay valid when the primary contact changes until the new one answers; student self-consent age is a country setting left empty (OQ-236) | One clear answerer per child, matching how schools already send forms to the primary contact; custody disputes stay with OQ-11 |
| DL-185 | **Confirmed CHANGED** (Henry, 5 Dec 2026, decision card "Dues as warning only"). A campus transfer (within a year) runs on one CAMPUS_TRANSFER case; both principals approve; pending dues and short notice warn the principals but never block approval; type A is designed in full, types B–D stop at "Waiting for data sharing rules" | HB p.234–236 (the "no pending dues" condition becomes a warning; TC still waits for dues, HB p.236); gsg-landscape § 5; OQ-07 blocks B–D |
| DL-186 | **Confirmed** (Henry, 5 Dec 2026, decision card "As proposed"). Each transfer has a handover list: profile, guardians, documents, enrolment history and consents move; marks, attendance summary and fee account stay as history the receiving campus can read; cases stay; Tier 3 items move only when the holder releases them | Keeps "a transfer is a record move" (Arch) without moving Tier 3 silently |
| DL-187 | **Confirmed** (Henry, 5 Dec 2026, decision card "As proposed"). Every disclosure outside the operating entity or data location writes a sharing record (transfers B–D, regulators, exam boards, insurers); authority stays empty until OQ-07 | Gives DL-44's sharing record an entity and a log the Data Protection Lead can show |
| DL-188 | **Confirmed** (Henry, 5 Dec 2026, decision card "As proposed"). People's data requests run on a RESTRICTED DATA_REQUEST case routed to the brand-country Data Protection Lead; identity checked first; corrections routed to the owning module; deadlines per country pending | DPDP and PDPA rights; one writer per field (DL-43) |
| DL-189 | **Confirmed** (Henry, 5 Dec 2026, decision card "As proposed"). Data incidents are RESTRICTED DATA_INCIDENT cases any staff member can open; the Data Protection Lead assesses and records notifications with a country clock (IN 72 h); legal holds pause retention only | Breach duties (regulatory-context); PA08 needs a hold record |

## Open questions (new)

| ID | Question | Why it matters for design | Evidence | Affects | Who can answer | Status |
|---|---|---|---|---|---|---|
| OQ-235 | Which consent topics does each brand ask today (photos, events, counselling, trips, marketing, biometrics, CCTV), and which are standing or per event? | Topic catalogue (GV01), samples | HB p.157, p.168, p.201; OQ-10 | GV01, OBJ-17 | Brand admissions and principals, Group DPO | Open |
| OQ-236 | From what age, per country, may a student answer a consent topic themselves? | `answered_by`, `governance.student_consent_age` | PDPC 28 Mar 2024 (teenagers); DPDP (under 18 parental) | GV01, GV03 | Counsel per country | Open |
| OQ-237 | Do standing consents (photos) renew every academic year or stay until withdrawn? | `renews`, rollover re-asks | HB p.201 (no period stated) | GV01 | Brand marketing, counsel | Open |
| OQ-238 | How is parental consent verified in India (DigiLocker, ID check) and elsewhere? | `verification_method`, evidence rules | DPDP Rules (14 Nov 2025) | GV03 | Counsel (IN), GIIS India admissions | Open |
| OQ-239 | When a guardian withdraws photo consent, what must be taken down (website, social media, yearbook) and by whom? | Takedown task after withdrawal | HB p.201 | GV03, Communications | Brand marketing, counsel | Open |
| OQ-240 | What does the receiving campus need to see of the origin campus's marks, attendance and cases after a transfer, and for how long? | Handover defaults (GV05) | DL-186; HB p.235 | GV05 | Principals, academic heads | Open |
| OQ-241 | Do consents given at the origin campus carry over after a transfer, or are they asked again? | GV05 CONSENTS handling | DL-186 | GV03, GV05 | Group DPO, admissions | Open |
| OQ-242 | Which data rights apply per country (access, correction, deletion, portability, nomination under DPDP), and which can a guardian exercise for a child? | GV07 request types | regulatory-context; OQ-21 | GV07 | Counsel per country | Open |
| OQ-243 | What is the deadline to answer each type of data request per country? | GV07 `due_date`, case clock | regulatory-context | GV07 | Counsel per country | Open |
| OQ-244 | Who decides that an incident is notifiable (Data Protection Lead, counsel, GSG security), and who signs the regulator notice? | GV08 assessment, approver | regulatory-context | GV08 | Group DPO, counsel, GSG IT security | Open |
| OQ-245 | What are the breach notification deadlines and recipients outside India (Singapore PDPC and others)? | `governance.breach_report_hours` per country | regulatory-context (IN 72 h known); OQ-21 | GV08 | Counsel per country | Open |
| OQ-246 | Who besides the Data Protection Lead may place a legal hold (counsel, Principal, HR), and how often must holds be reviewed? | GV09 | PA08 | GV09 | Group legal | Open |
| OQ-247 | Which regulator, board and insurer disclosures happen per country, and which need a sharing record per student versus per cohort? | GV06 automatic writes | data-controller-model (ICA, CBSE, IB, Cambridge, insurers); OQ-22 | GV06 | Brand registrars, counsel | Open |
| OQ-248 | Does any campus pair today share one operating entity and data location (true type A), for example GIIS SMART Campus and East Coast? | Which transfers are designable now | gsg-landscape § 5; OQ-02, OQ-57 | GV04 | GSG legal, finance | Open |

Existing questions this dictionary depends on: OQ-02, OQ-03, OQ-06, OQ-07, OQ-09, OQ-10, OQ-11, OQ-21, OQ-22, OQ-25, OQ-43, OQ-57, OQ-69, OQ-200, OQ-201, OQ-202.

## Source of truth and integration ownership

| Domain | Entities | Authority | Consumers | Contract |
|---|---|---|---|---|
| Governance | GV01–GV03, GV06–GV09 | Data Protection Lead per brand-country (DL-176); Global Admin for group topic templates | Every module that depends on consent (Communications, Activities later, website), retention job, audit | `consent_status(subject, topic, date)` answer; events with IDs only |
| Student Records | GV04, GV05, ST02 | Admissions/registrar at origin; principals approve (HB p.235) | Classes, Attendance, Assessment, Fees, Teaching (re-read enrolment) | TransferApplied |
| Cases & Communications | CC03 cases, CC12/CC15 asks | Engagement (DL-119) | Transfers, data requests, incidents | Case types CAMPUS_TRANSFER, DATA_REQUEST, DATA_INCIDENT |
| Fees | FB05 billing account balance | Fees and finance (DL-77) | Transfer dues check | Balance status only, no amounts |
| Legacy (GIIS: MyGIIS) | Current consent forms and transfer requests | Per the authority register (PA04, DL-168) until cutover | Import of existing answers as SIGNED_FORM or MYGIIS | One-time import |

## Readiness

Design can start on: the consent topic catalogue, consent requests for an event with the "No answer" list, a student's Consent tab with history, the campus transfer flow for type A (request, checks, both principals, handover list, apply), the sharing log, data requests and the incident register in the Admin Platform's Data protection section. Show the controller as "[data controller — OQ-06]", sharing authority as "Authority pending · OQ-07", student self-consent age as pending (OQ-236), data request deadlines as "Deadline pending · OQ-243" and Singapore breach timings as pending (OQ-245). Don't design transfers of type B–D past "Waiting for data sharing rules", parent answers in an app (later, DL-118) or a student answering their own consent.
