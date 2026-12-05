# Global Campus OS — Conduct & Wellbeing Data Dictionary v0.1 (draft)

**Status:** Proposed draft, 5 Dec 2026. DL-200, DL-201 Confirmed (Henry 5 Dec 2026); DL-202…DL-210 Assumed, awaiting Henry; OQ-249…OQ-264 Open · **Owner:** Henry
**Cites:** [Architecture v1](../00-sources/Global_Campus_OS_Product_Architecture_v1.md) § Domains and modules (module 5 "Attendance and Conduct: incidents, sanctions, houses"; module 6 "Wellbeing and Inclusion: sick bay, counselling, SEN; access arrangements, safety"), § High-level data model (Incident, Sanction; Counselling note, SEN profile, Access arrangement, "most restricted tier"), § Users and roles (Counsellor; Discipline committee), § Security ("child protection and discipline cases are restricted to the designated officers and committees"; Tier 3 never sent to AI) · GIIS Student Handbook 2025–26 (HB) p.155–164 (SEN and inclusion, Student Support Department, documentation), p.169 (houses), p.170–172 (Policy on Discipline), p.173 (Code of Conduct), p.174–183 (corrective measures by stage), p.196 (mobile phones), p.205–209 (suspension and expulsion), p.210–213 (Child Protection Policy) · [student directory](./student-directory-data-dictionary.md) ST01, ST02, ST05, ST08 · [classes](./classes-data-dictionary.md) CL01, CL03, CL05 · [attendance](./attendance-data-dictionary.md) AT03, AT10 · [assessment](./assessment-data-dictionary.md) AS06, AS08 · [admissions](./admissions-data-dictionary.md) AD05 · [cases & communications](./cases-communications-data-dictionary.md) CC01–CC07, CC15 · [staff & HR](./staff-hr-data-dictionary.md) E04, STAFF_CONCERN · [governance](./governance-data-dictionary.md) GV01, GV03, GV05 · [admin platform](./admin-platform-data-dictionary.md) A15, A17 · DL-04, DL-11, DL-19, DL-30, DL-36, DL-43, DL-53, DL-60, DL-66, DL-69, DL-95, DL-97, DL-106, DL-118, DL-120, DL-125, DL-126, DL-129, DL-163, DL-181, DL-186 · OQ-11, OQ-20, OQ-190, OQ-236
**Tóm tắt (VI):** Từ điển dữ liệu cho Hạnh kiểm (module `attendance_conduct`, phần Conduct) và Phúc lợi học sinh (module `wellbeing`): danh mục hành vi và thang biện pháp khắc phục, ghi nhận sự việc và khen thưởng (OBJ-21), đình chỉ và đuổi học trên hồ sơ kỷ luật hạn chế, giới thiệu đến bộ phận hỗ trợ học sinh, buổi tư vấn, hồ sơ và kế hoạch hỗ trợ SEN, điều chỉnh thi cử (OBJ-22), và mối lo ngại bảo vệ trẻ em (OBJ-39). Y tế và phòng y tế để sau. Henry đã chọn phạm vi ngày 5/12/2026 (DL-200); DL-201…DL-210 đang chờ Henry duyệt.

> Drafted by Claude from product truth on 5 Dec 2026 for Henry's review (Henry chose "Conduct + wellbeing core" on the scope card, 5 Dec 2026). Attendance (DL-97) left Conduct for "a separate dictionary"; Admissions (DL-60), the Student Directory (DL-66), Assessment (DL-95), Governance (DL-181, DL-186) and Staff & HR (DL-163) all point at Wellbeing for Tier 3 records that have no home yet. This file covers **how a school records behaviour and acts on it, and how it supports a student who needs help**: behaviour and merits, corrective actions, suspension and expulsion, referrals, counselling, special educational needs support, exam access arrangements and child protection concerns. Medical records and the sick bay come later (DL-200).

## How to read this file

Same layout and rules as the [Student Directory Spec](./student-directory-data-dictionary.md#how-to-read-this-file): **Known** (cited), **Confirmed** (DL by Henry), **Assumed** (DL, expect change), **Open** (OQ; keep generic in designs); tiers T1/T2/T3 (DL-11); `Y`/`N`/`C` required. Rows carry the shared common fields (`created_at`, `created_by_user_id`, `updated_at`, `updated_by_user_id`, `row_version`, `source_system_code`). Global entities (DL-39) hold no personal data; cell entities also carry `tenant_path` and `data_region` (UI term **Data location**, DL-47). GIIS facts are GIIS examples, not group rules (DL-22). People in samples are synthetic.

## Scope

Henry chose this scope on 5 Dec 2026 ("Conduct + wellbeing core", DL-200 **Confirmed**).

| In this dictionary | Not in this dictionary (owner) |
|---|---|
| Behaviour categories and the corrective ladder per brand-country (late arrival, uniform, transport, academic slackness, disrespect, bullying, vandalism, devices) | Late marks themselves and the REPEATED_LATE alert (Attendance AT03, AT10, DL-106) |
| Behaviour entries: incidents and merits, the students involved and their role (OBJ-21) | House lists and allocation (Classes CL05); house point totals, competitions and awards (Activities and Awards, later) |
| Corrective actions: warnings, notes and meetings with parents, warning letters, digital badges, incident slips, device confiscation, community service, detention, fines | Fine billing (Fees, if fines are billed: OQ-252) |
| Suspension (in-school, out-of-school) and expulsion on a restricted DISCIPLINE case | The case engine, timeline and deadlines (Cases CC03–CC07); ending the enrolment (Student Records ST02, `EXPULSION`) |
| Referrals to the Student Support team; counselling sessions and notes | Counselling consent records (Governance GV03, topic `COUNSELLING_SESSIONS`, DL-181) |
| Support profile (SEN register) and support plans (behaviour modification, learning support) | SEN pre-admission outcome (Admissions AD05, DL-60) |
| Exam access arrangements (board and internal) | Marks, exam timetables and seating (Assessment) |
| Child protection concerns on a restricted CHILD_PROTECTION case; the campus's designated persons | Concerns about a staff member (STAFF_CONCERN, Staff & HR DL-163), linked when staff are implicated |
| — | Medical records, sick bay visits, medication, the medical alert detail (Wellbeing, later; the student card flag is DL-66) |

## Modeling boundaries

- **Two modules, one dictionary (DL-200).** Conduct belongs to `attendance_conduct` (DL-04, DL-97: Attendance took the capability prefix `attendance`; Conduct takes `conduct`). Wellbeing is module `wellbeing`, capability prefix `wellbeing` (DL-53). Entities use the prefixes **CD** (Conduct) and **WB** (Wellbeing). Writers: the **Conduct** domain writes CD01–CD06; the **Wellbeing** domain (Student Support team) writes WB01–WB07 (DL-43).
- **A brand-country catalogue suggests the next step; staff decide (DL-201).** Known for GIIS: corrective measures depend on the category, the stage (Nursery/KG, Primary 1–5, Secondary 6–12) and how many times it has happened ("excused for the first three times… the fourth time, a note will be sent", HB p.174). Each category (CD01) has ladder steps (CD02); when a teacher records an entry the screen shows "3rd time this year · suggested: warning letter". It never issues anything by itself. Occurrences count per student × category × academic year.
- **One entry for something that happened, many students in it (DL-202).** A behaviour entry (CD03) records what happened, when and where, written factually. Each student involved is a line (CD04) with a role: RESPONSIBLE, AFFECTED, WITNESS, or RECOGNISED for a merit. Corrective actions (CD05) hang on a responsible student's line. Merits use the same entry with polarity POSITIVE and optional points; Activities and Awards totals house points from them later.
- **Conduct is Tier 2 and seen by the student's own people (DL-203).** Class teacher, Level Coordinator, Vice Principal and Principal see a student's conduct record; a subject teacher sees entries they wrote. Another student's name on an entry (AFFECTED, WITNESS) is never shown to that student's own family. Parents are told when the ladder step says so (HB "a note will be sent to the parent"), as a REQUIRED notification (DL-129); merits can be sent as OPTIONAL. Known: "the warning letter will be recorded in the Class Teacher's file" (HB p.174); in Campus OS that file is the student's conduct record.
- **Suspension and expulsion run on a restricted DISCIPLINE case (DL-204).** Known for GIIS (HB p.205–209): only the Principal suspends; the Discipline Committee meets; in-school suspension is recorded (ISS-R) for Classes 6–12 and not recorded (ISS-N) for primary; out-of-school suspension needs a letter, a parent conference with the counsellor and the student present, and a hearing; an initial OSS is up to 5 days and extending it needs the Country Director and Management; expulsion needs Country Director or Management approval, a parent conference, a Board hearing on challenge and a written record. The decision (CD06) holds those steps as a checklist; the Case holds the timeline and the committee (CC05, record ACL, DL-19).
- **Referrals open the door to Student Support (DL-205).** Any staff member, a parent (logged by staff in v1, DL-118) or the student can refer. Known path: "students referred to the counsellor with recurrent behavioural problems via the academic supervisors" (HB p.157). The counsellor accepts, redirects or closes. A referral that suggests harm is moved to a child protection concern at once (DL-209). The referrer sees only the referral's status.
- **Counselling notes are the counsellor's alone (DL-206).** Sessions (WB02) are Tier 3, open to the Student Support team with a Tier 3 type grant (A17, DL-36). Known: "After parental consent, individual sessions with the child" (HB p.157): an individual session needs a GIVEN `COUNSELLING_SESSIONS` consent (GV03, primary contact, DL-184), except a first safeguarding conversation. Others see nothing, not even that sessions exist (DL-181).
- **A support profile is Tier 3; the plan's classroom strategies are Tier 2 (DL-207).** The SEN profile (WB03: needs, diagnosis, external reports, HB p.164 documentation) is Tier 3 for the Student Support team. A support plan (WB04: behaviour modification, learning support) has goals and review dates for the team and **classroom strategies** shared with the student's teachers ("regular support and psychoeducation with the class teacher for classroom management strategies", HB p.157), without the diagnosis. Teachers see a "Support plan" chip and the strategies.
- **Access arrangements say what, not why (DL-208).** An arrangement (WB05) is per student × exam body (CBSE, Cambridge, IB, internal), applied for by the counsellor with the coordinator, approved by the board or, for internal exams, by the coordinator or Principal (HB p.158–163). Assessment and invigilators read approved arrangements ("25% extra time, separate room") never the reason.
- **Child protection concerns are hidden from everyone outside the child protection team (DL-209).** Known for GIIS (HB p.210–213): staff report to the Level Coordinator, who informs the Designated Person for Child Protection (DPCP: the Principal, then the Vice Principal, then the senior-most committee member); the counsellor keeps the records; suspected sexual abuse goes to CPS or the Police; the "paramountcy principle… may mean not disclosing information to parents". A concern (WB06) runs on a RESTRICTED CHILD_PROTECTION case. Unlike other restricted cases (DL-125, locked row), its existence is not shown at all outside the team. Anyone can raise one and it goes straight to the DPCP; the raiser's Level Coordinator is told that a concern was sent, without name or content (the handbook routes it through them, HB p.211). Once sent, the person who raised it sees only "Sent to the DPCP". Staff-implicated concerns are also opened as a linked STAFF_CONCERN (DL-163). Designated persons per campus (WB07) are dated records.
- **History stays where it was made (DL-210).** All records live in the student's data location (DL-39). On a campus transfer (DL-186), conduct entries and actions are HISTORY_READ for the receiving campus; suspension and expulsion decisions are HISTORY_READ; wellbeing Tier 3 records (counselling, SEN profile, plans) are HOLDER_DECIDES; child protection concerns stay with the DPCP and the holder decides what to tell. Nothing in this file is ever sent to AI (Arch § Security; AR-04). Retention per record type is pending (OQ-261).

## Entities

| ID | Entity | Home | Status |
|---|---|---|---|
| CD01 | Behaviour Category | Global (per brand-country) | Known (HB p.173–183, p.196); entity Confirmed (DL-201); list Open (OQ-249) |
| CD02 | Corrective Ladder Step | Global (per brand-country) | Known (HB p.174–183 by stage and occurrence); entity Confirmed (DL-201) |
| CD03 | Behaviour Entry (OBJ-21) | Cell | Known need (Arch: Incident); model Assumed (DL-202) |
| CD04 | Entry Student | Cell | Assumed (DL-202) |
| CD05 | Corrective Action | Cell | Known (HB p.174–183 measures); model Assumed (DL-202, DL-203) |
| CD06 | Suspension or Expulsion Decision | Cell | Known (HB p.205–209); model Assumed (DL-204) |
| WB01 | Support Referral | Cell | Known (HB p.157 referrals via academic supervisors); model Assumed (DL-205) |
| WB02 | Counselling Session (OBJ-22) | Cell | Known (Arch: Counselling note; HB p.157, p.164); model Assumed (DL-206) |
| WB03 | Support Profile (OBJ-22) | Cell | Known (Arch: SEN profile; HB p.164 documentation); model Assumed (DL-207) |
| WB04 | Support Plan (OBJ-22) | Cell | Known (HB p.157 behaviour modification plan); model Assumed (DL-207) |
| WB05 | Access Arrangement (OBJ-22) | Cell | Known (Arch: Access arrangement; HB p.158–163); model Assumed (DL-208) |
| WB06 | Child Protection Concern (OBJ-39) | Cell | Known (HB p.210–213); model Assumed (DL-209) |
| WB07 | Safeguarding Designation | Cell | Known (HB p.211 DPCP and deputies); model Assumed (DL-209); Open (OQ-190, OQ-260) |

Referenced, not redefined: Person, A01, A15, A17 (admin platform); ST01, ST02, ST04, ST05, ST08 (student directory); OR03, OR04 (organisation); AC02, AC07 (academic structure); CL01, CL03, CL05 (classes); AT03, AT10 (attendance); AS06 (assessment); AD05 (admissions); CC01, CC03, CC05, CC07, CC15 (cases & communications); E04 (staff & HR); GV01, GV03, GV05 (governance).

## Detailed attribute dictionary

### CD01 — Behaviour Category

**Purpose:** One kind of behaviour a brand-country records, negative or positive, versioned (DL-201).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| behaviour_category_id | UUID | PK | Y | T1 | Assumed | One row per version. |
| category_code | VARCHAR(40) | — | Y | T1 | Known for GIIS (HB p.174–183, p.196); list Open (OQ-249) | GIIS: `LATE_ARRIVAL`, `SIGN_OUT`, `UNIFORM`, `TRANSPORT`, `ACADEMIC_SLACKNESS`, `DISRESPECT`, `BULLYING`, `FIGHTING`, `VANDALISM`, `DEVICE_MISUSE`. Positive examples (Assumed; OQ-255): `HELPING_OTHERS`, `LEADERSHIP`, `EFFORT`. |
| brand_country_node_id | UUID | FK:OR03 | Y | T1 | Assumed | GSG template copied per brand-country (as DL-121). |
| polarity | ENUM | — | Y | T1 | Assumed (DL-202) | NEGATIVE, POSITIVE. |
| severity | ENUM | — | C | T1 | Assumed | MINOR, MODERATE, SERIOUS. Required for NEGATIVE. SERIOUS categories (fighting, vandalism, bullying) prompt "Tell the Level Coordinator today". |
| label, description | VARCHAR(120), TEXT | — | Y | T1 | Known wording (HB) | Shown to staff when choosing. |
| stage_bands | ENUM[] | — | Y | T1 | Known (HB p.174) | NURSERY_KG, PRIMARY, SECONDARY. Maps to grades via AC02 per brand-country. |
| late_from_attendance | BOOLEAN | — | Y | T1 | Assumed (DL-106) | True for LATE_ARRIVAL: occurrences are counted from Attendance LATE marks (AT03), not re-entered. |
| default_points | SMALLINT | — | N | T1 | Assumed; Open (OQ-255) | POSITIVE only: merit points suggested. |
| category_status | ENUM | — | Y | T1 | Assumed | DRAFT, ACTIVE, RETIRED. |

### CD02 — Corrective Ladder Step

**Purpose:** What the handbook says to do the nth time, per category and stage. Suggests; never issues (DL-201).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| ladder_step_id | UUID | PK | Y | T1 | Assumed | |
| behaviour_category_id | UUID | FK:CD01 | Y | T1 | Assumed | |
| stage_band | ENUM | — | Y | T1 | Known (HB p.174) | NURSERY_KG, PRIMARY, SECONDARY. |
| occurrence_from, occurrence_to | SMALLINT | — | Y, N | T1 | Known (HB p.174: "first three times", "fourth time") | Empty `occurrence_to` = and above. |
| suggested_actions | ENUM[] | — | Y | T1 | Known (HB p.174–183) | Values of CD05 `action_type`. GIIS Secondary late arrival: 1 → EXCUSED; 2 → WARNING_LETTER + DIGITAL_BADGE; 3 → WARNING_LETTER; 4+ → PARENT_MEETING. |
| issued_by_role | VARCHAR(40) | — | Y | T1 | Known (HB: "by the Level Coordinator / Vice Principal") | CLASS_TEACHER, LEVEL_COORDINATOR, VICE_PRINCIPAL, DISCIPLINE_COMMITTEE, PRINCIPAL. |
| notify_parent | BOOLEAN | — | Y | T1 | Known (HB "a note will be sent to the parent") | Sends a REQUIRED notification (CC15, DL-129) when the action is issued. |
| refers_to_committee | BOOLEAN | — | Y | T1 | Known (HB "at the discretion of the Discipline Committee in consultation with the Principal") | Suggests opening a DISCIPLINE case. |

### CD03 — Behaviour Entry (OBJ-21)

**Purpose:** Something that happened, written factually, with the students involved (DL-202).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| behaviour_entry_id | UUID | PK | Y | T2 | Assumed | Shown as BE-yyyy-nnnn. |
| campus_node_id | UUID | FK:OR04 | Y | T1 | Assumed | Where it happened (or the students' campus for off-site events). |
| behaviour_category_id | UUID | FK:CD01 | Y | T2 | Assumed | Version at the time of the entry. |
| polarity | ENUM | — | Y | T2 | Assumed | Copied from CD01. |
| occurred_at | TIMESTAMPTZ | — | Y | T2 | Assumed | |
| location | VARCHAR(80) | — | N | T2 | Assumed | Classroom, bus, canteen, online, off-site event. |
| description | TEXT | — | Y | T2 | Assumed (DL-202) | Factual: what was seen or heard, by whom. The form says "Write what happened, not what you think of the student". Never a medical, SEN or child protection detail (those go to WB records). |
| reported_by_user_id | UUID | FK:A01 | Y | T2 | Assumed | Any teacher or staff member with `conduct.entry.record`. |
| entry_status | ENUM | — | Y | T2 | Assumed; Open (OQ-250) | DRAFT, SUBMITTED, CONFIRMED (Level Coordinator or VP), VOIDED (with reason, kept). Merits go straight to CONFIRMED. |
| confirmed_by_user_id | UUID | FK:A01 | C | T2 | Assumed | Required when CONFIRMED. |
| case_id | UUID | FK:CC03 | N | T2 | Assumed (DL-204) | Set when the entry is taken to the Discipline Committee. |
| incident_slip_ref | UUID | — | N | T2 | Known (HB p.173 "Student Incident Slip") | Scan of the slip the student filled in. |
| academic_year_id | UUID | FK:AC07 | Y | T1 | Assumed | Occurrence counting resets per year (DL-201). |

### CD04 — Entry Student

**Purpose:** One student on an entry, with their role and occurrence count (DL-202).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| entry_student_id | UUID | PK | Y | T2 | Assumed | |
| behaviour_entry_id | UUID | FK:CD03 | Y | T2 | Assumed | |
| enrolment_id | UUID | FK:ST02 | Y | T2 | Assumed | The enrolment at the time; gives class and stage. |
| role | ENUM | — | Y | T2 | Assumed (DL-202) | RESPONSIBLE, AFFECTED, WITNESS, RECOGNISED. |
| occurrence_number | SMALLINT | — | C | T2 | Confirmed (DL-201) | RESPONSIBLE only: how many CONFIRMED entries of this category this year, including this one. Derived. |
| suggested_step_id | UUID | FK:CD02 | N | T2 | Assumed | The ladder step matched; shown, never applied. |
| merit_points | SMALLINT | — | N | T2 | Assumed; Open (OQ-255) | RECOGNISED only. Activities and Awards totals points per house (CL05) later. |

### CD05 — Corrective Action

**Purpose:** What the school did about a responsible student's behaviour (DL-202, DL-203).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| corrective_action_id | UUID | PK | Y | T2 | Assumed | |
| entry_student_id | UUID | FK:CD04 | Y | T2 | Assumed | RESPONSIBLE lines only. |
| action_type | ENUM | — | Y | T2 | Known measures (HB p.173–183, p.196) | EXCUSED, VERBAL_WARNING, PARENT_NOTE, PARENT_MEETING, FORMAL_COUNSELLING, WARNING_LETTER, DIGITAL_BADGE, INCIDENT_SLIP, DEVICE_CONFISCATED, COMMUNITY_SERVICE, PRIVILEGES_SUSPENDED, DETENTION, FINE, REFERRED_TO_COMMITTEE. |
| issued_by_user_id | UUID | FK:A01 | Y | T2 | Assumed | Must hold the ladder step's `issued_by_role` or above. |
| issued_on | DATE | — | Y | T2 | Assumed | |
| details | VARCHAR(400) | — | N | T2 | Assumed | e.g. detention date, community service task, device returned on. |
| return_due_on | DATE | — | C | T2 | Known (HB p.196: 24 hours first time, 7 days second time, non-returnable after) | DEVICE_CONFISCATED only. |
| fine_amount | DECIMAL(10,2) | — | C | T2 | Known (HB vandalism fines); billing Open (OQ-252) | FINE only. |
| letter_document_ref | UUID | — | C | T2 | Known (HB "recorded in the Class Teacher's file") | WARNING_LETTER: the letter as sent. |
| parent_notified_at | TIMESTAMPTZ | — | C | T2 | Assumed (DL-203) | Set when the REQUIRED notification (CC15) is sent; required when the step's `notify_parent` is true. |
| referral_id | UUID | FK:WB01 | C | T2 | Assumed (DL-205) | FORMAL_COUNSELLING creates a referral to Student Support. The action shows "Referred"; nothing from WB02 shows here. |
| action_status | ENUM | — | Y | T2 | Assumed | PLANNED, DONE, CANCELLED. |

### CD06 — Suspension or Expulsion Decision

**Purpose:** The Principal's decision on a DISCIPLINE case, with the steps the handbook requires (DL-204).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| discipline_decision_id | UUID | PK | Y | T2 | Assumed | |
| case_id | UUID | FK:CC03 | Y | T2 | Assumed (DL-204) | Case type DISCIPLINE (RESTRICTED). Committee members are case participants (CC05) with record ACL (A15, DL-19). |
| enrolment_id | UUID | FK:ST02 | Y | T2 | Assumed | |
| behaviour_entry_ids | UUID[] | FK:CD03 | Y | T2 | Assumed | The entries that led here. |
| decision_kind | ENUM | — | Y | T2 | Known (HB p.207–209) | ISS, OSS, OSS_EXTENSION, EXPULSION, NO_SUSPENSION. |
| iss_recorded | ENUM | — | C | T2 | Known (HB p.207) | ISS only: RECORDED (ISS-R, Classes 6–12), NOT_RECORDED (ISS-N, primary). Set from stage; NOT_RECORDED entries are kept for the case but hidden from the student's conduct record and history (OQ-251). |
| start_date, end_date | DATE | — | C | T2 | Known (HB p.208: initial up to 5 days) | Suspensions only. More than the setting `conduct.oss_max_days` (GIIS 5) needs OSS_EXTENSION. |
| decided_by_user_id | UUID | FK:A01 | Y | T2 | Known (HB p.205 "Only the Principal has the authority to suspend") | Principal (Campus Leader) only. |
| committee_met_on | DATE | — | C | T2 | Known (HB p.207, p.209) | Required for OSS and EXPULSION. |
| approval_by_user_id | UUID | FK:A01 | C | T2 | Known (HB p.208–209: Country Director and/or Management) | Required for OSS_EXTENSION and EXPULSION. |
| letter_document_ref | UUID | — | C | T2 | Known (HB p.207, p.209: letter states period and reason) | |
| parent_conference_on | DATE | — | C | T2 | Known (HB p.207, p.209) | Required for OSS and EXPULSION. |
| counsellor_present, student_present | BOOLEAN | — | C | T2 | Known (HB p.207, p.209) | |
| student_heard_on | DATE | — | C | T2 | Known (HB p.207 hearing; p.209 Board hearing on challenge) | |
| board_hearing | ENUM | — | C | T2 | Known (HB p.209) | EXPULSION: NOT_REQUESTED, REQUESTED, UPHELD, OVERTURNED. |
| future_education_note | TEXT | — | C | T2 | Known (HB p.209 "the student's future education is a part of the discussion") | EXPULSION only. |
| decision_status | ENUM | — | Y | T2 | Assumed | PROPOSED, WAITING_FOR_APPROVAL, DECIDED, APPLIED, WITHDRAWN. An APPLIED EXPULSION ends the enrolment (ST02 `end_reason` EXPULSION) through Student Records (DL-43). |

### WB01 — Support Referral

**Purpose:** A request for the Student Support team to look at a student (DL-205).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| referral_id | UUID | PK | Y | T2 | Assumed | Shown as RF-yyyy-nnnn. |
| enrolment_id | UUID | FK:ST02 | Y | T2 | Assumed | |
| referred_by_kind | ENUM | — | Y | T2 | Known (HB p.157) | STAFF, ACADEMIC_SUPERVISOR, PARENT, STUDENT_SELF, CONDUCT_ACTION. |
| referred_by_user_id | UUID | FK:A01 | C | T2 | Assumed | Staff who made or logged it. |
| reason_area | ENUM[] | — | Y | T2 | Known areas (HB p.157–158) | BEHAVIOUR, EMOTIONAL, SOCIAL, LEARNING, ATTENTION, FAMILY, CAREER_NOT_HERE (career counselling is Careers, later), OTHER. |
| referrer_note | TEXT | — | Y | T3 | Assumed (DL-205) | What the referrer saw. Tier 3 from the moment it is sent: the referrer can't edit it after sending. |
| urgency | ENUM | — | Y | T2 | Assumed | ROUTINE, SOON, URGENT. "I'm worried this child may be harmed" is not an urgency: the form sends that to a child protection concern instead (DL-209). |
| assigned_to_user_id | UUID | FK:A01 | N | T2 | Assumed | Counsellor or SEN teacher who takes it. |
| referral_status | ENUM | — | Y | T2 | Assumed (DL-205) | SENT, ACCEPTED, REDIRECTED, CLOSED. The referrer sees only this status and the date (Sent · Accepted · Closed). |
| redirected_to | ENUM | — | C | T2 | Assumed | CHILD_PROTECTION, EXTERNAL_AGENCY, OTHER_TEAM. |
| corrective_action_id | UUID | FK:CD05 | N | T2 | Assumed | When it came from a FORMAL_COUNSELLING action. |

### WB02 — Counselling Session (OBJ-22)

**Purpose:** A record of one counselling contact, for the Student Support team only (DL-206).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| session_id | UUID | PK | Y | T3 | Assumed | |
| enrolment_id | UUID | FK:ST02 | Y | T3 | Assumed | |
| counsellor_user_id | UUID | FK:A01 | Y | T3 | Assumed | Holds a Tier 3 type grant for counselling at the campus (A17, DL-36, DL-69). |
| session_kind | ENUM | — | Y | T3 | Known (HB p.157–164) | INDIVIDUAL, GROUP, PARENT_MEETING, CLASSROOM_OBSERVATION, TEACHER_CONSULTATION, EXTERNAL_LIAISON. |
| held_at | TIMESTAMPTZ | — | Y | T3 | Assumed | |
| consent_record_id | UUID | FK:GV03 | C | T3 | Known (HB p.157 "After parental consent, individual sessions"); Assumed (DL-206) | Required for INDIVIDUAL unless `safeguarding_first_contact`. Student self-consent age is a country setting (OQ-236, OQ-257). |
| safeguarding_first_contact | BOOLEAN | — | Y | T3 | Assumed (DL-206) | A first conversation without consent because the child may be at risk; must link a WB06 concern. |
| notes | TEXT | — | Y | T3 | Known (HB p.164 "Record of individual counselling sessions") | Field-encrypted; every read logged (AR-10). Never on any other screen or export. |
| next_step | VARCHAR(200) | — | N | T3 | Assumed | |
| referral_id | UUID | FK:WB01 | N | T3 | Assumed | |

### WB03 — Support Profile (OBJ-22)

**Purpose:** A student's place on the campus's support register: needs, evidence and history (DL-207).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| support_profile_id | UUID | PK | Y | T3 | Assumed | One per student per campus while open. |
| person_id | UUID | FK:Person | Y | T3 | Assumed | |
| campus_node_id | UUID | FK:OR04 | Y | T3 | Assumed | |
| need_areas | ENUM[] | — | Y | T3 | Known (HB p.153–158); list Open (OQ-258) | BEHAVIOURAL_SOCIAL_EMOTIONAL, SPECIFIC_LEARNING, ATTENTION, AUTISM_SPECTRUM, SPEECH_LANGUAGE, PHYSICAL_SENSORY, MEDICAL_IMPACT, MENTAL_HEALTH. |
| identification | ENUM | — | Y | T3 | Known (HB p.157–158: diagnosed with documentation vs suspected from school screening) | DIAGNOSED, SUSPECTED, MONITORING. |
| documents | UUID[] | — | N | T3 | Known (HB p.164: past assessments, external reports, minutes) | External reports, assessments, meeting minutes. |
| admission_outcome_ref | UUID | FK:AD05 | N | T3 | Confirmed (DL-60) | The pre-admission evaluation outcome; notes live here. |
| profile_status | ENUM | — | Y | T3 | Assumed | OPEN, CLOSED (with reason and date). |
| has_support_plan | BOOLEAN | — | Y | T2 | Assumed (DL-207) | Derived; drives the "Support plan" chip teachers see. |

### WB04 — Support Plan (OBJ-22)

**Purpose:** What the team and teachers will do for the student, reviewed on dates (DL-207).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| support_plan_id | UUID | PK | Y | T3 | Assumed | |
| support_profile_id | UUID | FK:WB03 | Y | T3 | Assumed | |
| plan_kind | ENUM | — | Y | T3 | Known (HB p.157 "Individualized Behaviour modification plan"; p.158 learning support) | BEHAVIOUR, LEARNING, SOCIAL_EMOTIONAL, MEDICAL_IMPACT. |
| goals | JSON | — | Y | T3 | Assumed | Each goal with a measure and status. Team only. |
| classroom_strategies | TEXT | — | Y | T2 | Known (HB p.157–158: strategies with the class teacher, peer buddy, deadlines) | Shared with the student's teachers (CL03, TE assignments) without diagnosis: "Seat near the front; give instructions one step at a time; peer buddy for homework diary". |
| parent_agreed_on | DATE | — | N | T3 | Known (HB p.157 "Interaction with parents to establish a comprehensive plan") | |
| review_on | DATE | — | Y | T3 | Assumed; Open (OQ-258) | Default once a term. |
| plan_status | ENUM | — | Y | T3 | Assumed | DRAFT, ACTIVE, ENDED. |

### WB05 — Access Arrangement (OBJ-22)

**Purpose:** An exam adjustment for one student and one exam body (DL-208).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| access_arrangement_id | UUID | PK | Y | T2 | Assumed | |
| enrolment_id | UUID | FK:ST02 | Y | T2 | Assumed | |
| exam_body | ENUM | — | Y | T2 | Known (HB p.158, p.159–163) | INTERNAL, CBSE, CAMBRIDGE, IB. |
| arrangement_type | ENUM | — | Y | T2 | Known (HB p.158–163); list per board Open (OQ-259) | EXTRA_TIME, SEPARATE_ROOM, SEATING, READER, SCRIBE, PROMPTER, REST_BREAKS, WORD_PROCESSOR, MODIFIED_PAPER, AID_ALLOWED, LANGUAGE_EXEMPTION, DEADLINE_EXTENSION. |
| amount | VARCHAR(40) | — | C | T2 | Known (HB p.161 "10 minutes per hour") | e.g. "25% extra time", "10 min rest per hour". |
| support_profile_id | UUID | FK:WB03 | N | T3 | Assumed (DL-208) | The reason; never shown with the arrangement. |
| applied_by_user_id | UUID | FK:A01 | Y | T2 | Known (HB p.162: counsellor with parents and IB coordinator) | |
| approval_kind | ENUM | — | Y | T2 | Known (HB p.159: some IB arrangements at the coordinator's discretion; others need board authorisation) | SCHOOL, BOARD. |
| arrangement_status | ENUM | — | Y | T2 | Assumed | DRAFT, APPLIED, APPROVED, REJECTED, EXPIRED. |
| valid_from, valid_to | DATE | — | Y, N | T2 | Assumed; Open (OQ-259) | |
| board_reference | VARCHAR(60) | — | N | T2 | Assumed | Board's approval number. |

### WB06 — Child Protection Concern (OBJ-39)

**Purpose:** A worry that a child may be harmed, handled by the DPCP and the child protection team only (DL-209).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| concern_id | UUID | PK | Y | T3 | Assumed | Shown as CP-yyyy-nnn to the team only. |
| case_id | UUID | FK:CC03 | Y | T3 | Assumed (DL-209) | Case type CHILD_PROTECTION (RESTRICTED, existence hidden). |
| enrolment_ids | UUID[] | FK:ST02 | Y | T3 | Assumed | One or more children. |
| raised_by_user_id | UUID | FK:A01 | Y | T3 | Known (HB p.211 "GIIS staff will report concerns immediately") | Anyone with `wellbeing.cp.raise` (all staff). |
| raised_at | TIMESTAMPTZ | — | Y | T3 | Assumed | |
| disclosure_account | TEXT | — | Y | T3 | Known (HB p.211 "record any disclosure factually") | The raiser's factual account; locked after sending. |
| abuse_category | ENUM[] | — | N | T3 | Known (HB p.210) | PHYSICAL, NEGLECT, SEXUAL, EMOTIONAL_PSYCHOLOGICAL; set by the DPCP. |
| alleged_by | ENUM | — | N | T3 | Known (HB p.211–213) | OUTSIDE_FAMILY, WITHIN_FAMILY, STAFF_MEMBER, ANOTHER_STUDENT, UNKNOWN. |
| dpcp_user_id | UUID | FK:A01 | Y | T3 | Known (HB p.211) | Resolved from WB07 at the time; deputy when the Principal is absent or implicated. |
| decision | ENUM | — | N | T3 | Known (HB p.211–212) | WATCHING_BRIEF, DISCUSS_WITH_PARENTS, CPS_ADVISORY, REFER_CPS_OR_POLICE, NO_FURTHER_ACTION. |
| external_referral | JSON | — | C | T3 | Known (HB p.211: CPS helpline, Police); agencies per country Open (OQ-260) | Agency, date, reference, by whom. Writes a sharing record (GV06, DL-187). |
| parents_informed | ENUM | — | Y | T3 | Known (HB p.211 paramountcy principle) | INFORMED, NOT_INFORMED_PARAMOUNTCY, NOT_YET. NOT_INFORMED needs a reason by the DPCP. |
| linked_staff_concern_case_id | UUID | FK:CC03 | C | T3 | Confirmed (DL-163) | Required when `alleged_by` = STAFF_MEMBER. |
| concern_status | ENUM | — | Y | T3 | Assumed | SENT, WITH_DPCP, ACTIVE, MONITORING, CLOSED. |

### WB07 — Safeguarding Designation

**Purpose:** Who is the DPCP, deputy and committee member at a campus, dated (DL-209).

| Attribute | Type | Key | Req. | Tier | Status | Validation / meaning |
|---|---|---|:---:|---|---|---|
| designation_id | UUID | PK | Y | T1 | Assumed | |
| campus_node_id | UUID | FK:OR04 | Y | T1 | Assumed | |
| person_id | UUID | FK:Person | Y | T1 | Assumed | Staff with an active employment (E04). |
| designation | ENUM | — | Y | T1 | Known (HB p.211) | DPCP, DEPUTY_DPCP, CP_COMMITTEE, RECORD_KEEPER (the counsellor, HB p.211). |
| order | SMALLINT | — | C | T1 | Known (HB p.211: Principal, then VP, then senior-most committee member) | Order of deputies. |
| valid_from, valid_to | DATE | — | Y, N | T1 | Assumed | |
| type_grant_id | UUID | FK:A17 | Y | T1 | Assumed (DL-36, DL-69) | The designation gives a Tier 3 type grant for CHILD_PROTECTION at the campus, granted by the Campus Leader. |

## Cardinality and referential integrity

| Parent | Child | Cardinality | FK | Meaning | Status |
|---|---|---|---|---|---|
| OR03 | CD01 | 1 → 0..N | brand_country_node_id | Catalogue per brand-country | Confirmed (DL-201) |
| CD01 | CD02 | 1 → 0..N | behaviour_category_id | Ladder steps | Assumed |
| CD01 | CD03 | 1 → 0..N | behaviour_category_id | Entries | Assumed |
| CD03 | CD04 | 1 → 1..N | behaviour_entry_id | Students on an entry | Assumed (DL-202) |
| ST02 | CD04 | 1 → 0..N | enrolment_id | A student's conduct record | Assumed |
| CD04 | CD05 | 1 → 0..N | entry_student_id | Actions for a responsible student | Assumed |
| CC03 | CD06 | 1 → 0..N | case_id | Decisions on a DISCIPLINE case | Assumed (DL-204) |
| CD06 | ST02 | 0..1 → 1 | enrolment_id | Expulsion ends the enrolment | Known (ST02 `EXPULSION`) |
| CD05 | WB01 | 0..1 → 0..1 | referral_id | Formal counselling referral | Assumed (DL-205) |
| ST02 | WB01, WB02, WB05 | 1 → 0..N | enrolment_id | Referrals, sessions, arrangements | Assumed |
| GV03 | WB02 | 1 → 0..N | consent_record_id | Counselling consent | Confirmed (DL-181); Assumed (DL-206) |
| Person | WB03 | 1 → 0..1 open per campus | person_id | Support register | Assumed (DL-207) |
| AD05 | WB03 | 0..1 → 0..1 | admission_outcome_ref | Pre-admission outcome | Confirmed (DL-60) |
| WB03 | WB04 | 1 → 0..N | support_profile_id | Plans | Assumed |
| CC03 | WB06 | 1 → 1 | case_id | CHILD_PROTECTION case | Assumed (DL-209) |
| WB06 | CC03 | 0..1 → 0..1 | linked_staff_concern_case_id | Staff-implicated concern | Confirmed (DL-163) |
| OR04 | WB07 | 1 → 1..N | campus_node_id | DPCP and deputies | Known (HB p.211) |

## Field visibility by role

`M` manage, `A` approve, `V` view, `O` own entries only, `S` status chip only, `C` counts only, `—` none (not even that a record exists). Cells follow DL-203…DL-209 (Assumed).

| Record | Subject teacher | Class teacher (own class) | Level Coordinator / VP (own band) | Principal | Discipline Committee (on the case) | Counsellor / Student Support | DPCP and CP team | Parent (later, DL-118) |
|---|---|---|---|---|---|---|---|---|
| Behaviour categories, ladder | V | V | V | V | V | V | V | V (handbook text) |
| Behaviour entries (own student as RESPONSIBLE or RECOGNISED) | O + create | V + create | M (confirm) | V | V (case entries) | V | V | V own child, without other students' names |
| Corrective actions | O | V + issue per ladder | M | M | V | V | V | V own child |
| DISCIPLINE case and CD06 decision | — | S ("With committee") | V (if on the case) | M (decides) | V/E | V (counsellor present, HB p.207) | V | Letters and conference (by email, v1) |
| ISS-N (primary) after the case closes | — | — | — | V | — | — | — | — |
| Referral | create; S own | create; S own | create; S own | C | — | M | V | — |
| Counselling sessions | — | — | — | — | — | M (type grant, A17) | V when linked to a concern | — (OQ-262) |
| Support profile | — | — | — | C | — | M | V | — (OQ-262) |
| Support plan: classroom strategies | V (own classes) | V | V | V | — | M | V | V (agreed plan) |
| Support plan: goals, reviews | — | — | — | — | — | M | V | V (agreed plan) |
| Access arrangement (what) | V (own classes, exams) | V | V | V | — | M | — | V own child |
| Access arrangement (why) | — | — | — | — | — | M | — | — |
| Child protection concern | raise; S own ("Sent to the DPCP") | raise; S own | raise; S own | M (as DPCP) | — | M (record keeper) | M | — |
| Safeguarding designations | V (who to tell) | V | V | M | — | V | V | — |

Students never sit on a DISCIPLINE case even though GIIS lists Student Council members on the Discipline Committee (HB p.170): they get no access to case records (OQ-253).

## Enumerations (candidates, DL-27 rule)

| Entity | Field | Values |
|---|---|---|
| CD01 | polarity | NEGATIVE, POSITIVE |
| CD01 | severity | MINOR, MODERATE, SERIOUS |
| CD01, CD02 | stage_band | NURSERY_KG, PRIMARY, SECONDARY |
| CD03 | entry_status | DRAFT, SUBMITTED, CONFIRMED, VOIDED |
| CD04 | role | RESPONSIBLE, AFFECTED, WITNESS, RECOGNISED |
| CD05 | action_type | EXCUSED, VERBAL_WARNING, PARENT_NOTE, PARENT_MEETING, FORMAL_COUNSELLING, WARNING_LETTER, DIGITAL_BADGE, INCIDENT_SLIP, DEVICE_CONFISCATED, COMMUNITY_SERVICE, PRIVILEGES_SUSPENDED, DETENTION, FINE, REFERRED_TO_COMMITTEE |
| CD05 | action_status | PLANNED, DONE, CANCELLED |
| CD06 | decision_kind | ISS, OSS, OSS_EXTENSION, EXPULSION, NO_SUSPENSION |
| CD06 | iss_recorded | RECORDED, NOT_RECORDED |
| CD06 | board_hearing | NOT_REQUESTED, REQUESTED, UPHELD, OVERTURNED |
| CD06 | decision_status | PROPOSED, WAITING_FOR_APPROVAL, DECIDED, APPLIED, WITHDRAWN |
| WB01 | referred_by_kind | STAFF, ACADEMIC_SUPERVISOR, PARENT, STUDENT_SELF, CONDUCT_ACTION |
| WB01 | reason_area | BEHAVIOUR, EMOTIONAL, SOCIAL, LEARNING, ATTENTION, FAMILY, OTHER |
| WB01 | urgency | ROUTINE, SOON, URGENT |
| WB01 | referral_status | SENT, ACCEPTED, REDIRECTED, CLOSED |
| WB02 | session_kind | INDIVIDUAL, GROUP, PARENT_MEETING, CLASSROOM_OBSERVATION, TEACHER_CONSULTATION, EXTERNAL_LIAISON |
| WB03 | need_areas | BEHAVIOURAL_SOCIAL_EMOTIONAL, SPECIFIC_LEARNING, ATTENTION, AUTISM_SPECTRUM, SPEECH_LANGUAGE, PHYSICAL_SENSORY, MEDICAL_IMPACT, MENTAL_HEALTH |
| WB03 | identification | DIAGNOSED, SUSPECTED, MONITORING |
| WB04 | plan_kind | BEHAVIOUR, LEARNING, SOCIAL_EMOTIONAL, MEDICAL_IMPACT |
| WB05 | exam_body | INTERNAL, CBSE, CAMBRIDGE, IB |
| WB05 | arrangement_type | EXTRA_TIME, SEPARATE_ROOM, SEATING, READER, SCRIBE, PROMPTER, REST_BREAKS, WORD_PROCESSOR, MODIFIED_PAPER, AID_ALLOWED, LANGUAGE_EXEMPTION, DEADLINE_EXTENSION |
| WB05 | arrangement_status | DRAFT, APPLIED, APPROVED, REJECTED, EXPIRED |
| WB06 | abuse_category | PHYSICAL, NEGLECT, SEXUAL, EMOTIONAL_PSYCHOLOGICAL |
| WB06 | alleged_by | OUTSIDE_FAMILY, WITHIN_FAMILY, STAFF_MEMBER, ANOTHER_STUDENT, UNKNOWN |
| WB06 | decision | WATCHING_BRIEF, DISCUSS_WITH_PARENTS, CPS_ADVISORY, REFER_CPS_OR_POLICE, NO_FURTHER_ACTION |
| WB06 | parents_informed | INFORMED, NOT_INFORMED_PARAMOUNTCY, NOT_YET |
| WB06 | concern_status | SENT, WITH_DPCP, ACTIVE, MONITORING, CLOSED |
| WB07 | designation | DPCP, DEPUTY_DPCP, CP_COMMITTEE, RECORD_KEEPER |
| CC01 | case type (new) | DISCIPLINE (family CONDUCT, RESTRICTED, T2), CHILD_PROTECTION (family WELLBEING, RESTRICTED, T3, existence hidden); CC01 `family` gains CONDUCT, WELLBEING |

### Status chips (proposed, AP-14)

| List | Value → screen label → chip |
|---|---|
| Behaviour entry | SUBMITTED → Waiting for coordinator → info · CONFIRMED → Confirmed → default · VOIDED → Voided → default (struck) |
| Polarity | NEGATIVE → category label → warning (SERIOUS → error) · POSITIVE → Merit · {n} pts → success |
| Ladder hint | "{n}th time this year · suggested: {action}" → info (never a button that issues) |
| Corrective action | PLANNED → Planned {date} → info · DONE → Done → success · parent notified → Parent told {date} → default |
| Discipline decision | PROPOSED → With committee → warning · WAITING_FOR_APPROVAL → Waiting for Country Director → warning · DECIDED → ISS-R / OSS {n} days / Expelled → error · APPLIED → In effect {dates} → error |
| Referral | SENT → Sent → info · ACCEPTED → Accepted → success · REDIRECTED → Passed on → default · CLOSED → Closed → default |
| Support plan (teachers) | ACTIVE → Support plan → info (opens strategies) |
| Access arrangement | APPROVED → {type} {amount} · {body} → success · APPLIED → Applied to {body} → info · REJECTED → Not approved → error |
| Child protection (raiser) | SENT → Sent to the DPCP {date} → default; nothing else, ever |

## Business rules

- **CD-R01 (Confirmed, DL-201; Known HB p.174):** The ladder suggestion uses the student's stage band and the count of CONFIRMED entries of that category this academic year; the screen shows it, staff choose the action. LATE_ARRIVAL counts come from Attendance LATE marks (AT03); Conduct never writes attendance (DL-106).
- **CD-R02 (Assumed, DL-202):** An entry's description is factual. AFFECTED and WITNESS students' names never appear on another family's view, letter or notification.
- **CD-R03 (Assumed, DL-203):** An action whose ladder step has `notify_parent` sends a REQUIRED notification (CC15) to the primary contact; WARNING_LETTER stores the letter on the action.
- **CD-R04 (Known HB p.196):** DEVICE_CONFISCATED sets the return date (24 hours first time, 7 days second time); the third time is marked non-returnable and handed to the parent.
- **CD-R05 (Known HB p.205; Assumed DL-204):** Only the Principal can record a suspension or expulsion decision. OSS and EXPULSION can't be DECIDED until the committee date, letter, parent conference and hearing are filled; OSS longer than `conduct.oss_max_days` (GIIS 5) and EXPULSION wait for the Country Director's or Management's approval.
- **CD-R06 (Known HB p.207):** ISS for primary students is NOT_RECORDED: after the case closes it appears in no conduct record, transfer history or report.
- **CD-R07 (Known HB p.209; DL-43):** An APPLIED EXPULSION asks Student Records to end the enrolment with `end_reason` EXPULSION; the Board hearing outcome OVERTURNED reverses it.
- **WB-R01 (Assumed, DL-205):** A referral's text is Tier 3 once sent. The referrer sees status only.
- **WB-R02 (Known HB p.157; Assumed DL-206):** An INDIVIDUAL counselling session needs a GIVEN `COUNSELLING_SESSIONS` consent from the primary contact (DL-184), unless it is a safeguarding first contact linked to a child protection concern.
- **WB-R03 (Assumed, DL-207):** Teachers of the student see the plan's classroom strategies and the "Support plan" chip, never need areas, diagnosis or documents.
- **WB-R04 (Assumed, DL-208):** Assessment exam lists and invigilator sheets show APPROVED arrangements valid on the exam date, without the reason.
- **WB-R05 (Known HB p.211; Assumed DL-209):** A child protection concern goes to the DPCP named in WB07 at the time; if the DPCP is the person named in the concern, it goes to the next deputy. The DPCP is told at once (SAFETY notification, no content). The raiser's Level Coordinator, who relays concerns in the handbook's chain (HB p.211), gets a notice that a concern was sent to the DPCP, without the student's name or content; the DPCP adds them to the team if needed.
- **WB-R06 (Assumed, DL-209):** Outside the CP team, no screen, count, search, report or export shows that a concern exists. The raiser sees "Sent to the DPCP {date}" and nothing more.
- **WB-R07 (Known HB p.211):** Recording NOT_INFORMED_PARAMOUNTCY needs the DPCP's reason. An external referral writes a sharing record (GV06, DL-187).
- **WB-R08 (Confirmed, DL-163):** If staff are implicated, a linked STAFF_CONCERN case is opened; the staff member named is never on either case.
- **CW-R01 (Arch § Security; AR-04):** No record in this file is sent to AI features, including summaries and drafting help.

## Events

BehaviourEntryConfirmed (Activities later reads merits), CorrectiveActionIssued (parent notification), DisciplineDecisionApplied (Student Records for expulsion; Attendance shows "Suspended" on the register for OSS days, Assumed), ReferralSent, ReferralAccepted, SupportPlanActivated (teachers' chip), AccessArrangementApproved (Assessment), ChildProtectionConcernRaised (DPCP, SAFETY, no content). Payloads carry IDs and `tenant_path` only (DL-45); child protection events carry no student ID outside the team.

## Capabilities (DL-53 naming)

New, added to the [permission catalogue](../04-access/permission-catalogue.md): `conduct.category.manage` · `conduct.entry.record`, `conduct.entry.view`, `conduct.entry.confirm` · `conduct.action.issue` · `conduct.decision.record`, `conduct.decision.approve` · `wellbeing.referral.create`, `wellbeing.referral.manage` · `wellbeing.session.record` · `wellbeing.support.manage`, `wellbeing.support.view_strategies` · `wellbeing.access_arrangement.manage`, `wellbeing.access_arrangement.view` · `wellbeing.cp.raise`, `wellbeing.cp.manage`, `wellbeing.cp.designation.manage`.

## Decisions (DL-200 Confirmed; DL-201…DL-210 Assumed, awaiting Henry)

| ID | Decision | Why |
|---|---|---|
| DL-200 | **Confirmed** (Henry, 5 Dec 2026, decision card "Conduct + wellbeing core"). One dictionary for Conduct (module `attendance_conduct`, prefix `conduct`, CD01–CD06) and Wellbeing (module `wellbeing`, prefix `wellbeing`, WB01–WB07): behaviour and merits, corrective actions, suspension and expulsion, referrals, counselling, SEN support, access arrangements, child protection. Medical and sick bay later; house point totals in Activities | Henry's choice, 5 Dec 2026. Five merged modules point at Wellbeing for Tier 3 records with no home |
| DL-201 | **Confirmed** (Henry, 5 Dec 2026, decision card "As proposed"). Behaviour categories and a corrective ladder per brand-country (category × stage × occurrence → suggested actions, who issues, whether parents are told); the screen suggests, staff decide; occurrences count per academic year | HB p.174–183 is a ladder by stage and occurrence; schools apply discretion ("at the discretion of the Coordinator/Vice Principal") |
| DL-202 | **Assumed.** One behaviour entry per thing that happened, written factually, with each student as RESPONSIBLE, AFFECTED, WITNESS or RECOGNISED; corrective actions on the responsible student's line; merits are positive entries with points; the Level Coordinator or VP confirms negative entries | One fight involves several students; one record keeps the story consistent |
| DL-203 | **Assumed.** Conduct is Tier 2: class teacher, coordinator, VP and Principal see a student's record, subject teachers see what they wrote; other students' names never reach another family; parents are told when the ladder step says so (REQUIRED); "Class Teacher's file" = the student's conduct record | HB p.174; DL-129 |
| DL-204 | **Assumed.** Suspension and expulsion run on a RESTRICTED DISCIPLINE case; only the Principal decides; ISS-R/ISS-N by stage; OSS steps as a checklist; OSS over 5 days and expulsion need Country Director or Management approval; expulsion ends the enrolment through Student Records | HB p.205–209; DL-19, DL-125 |
| DL-205 | **Assumed.** Referrals to Student Support from staff, coordinators, parents (logged by staff) or the student; the counsellor accepts, redirects or closes; the referrer sees status only; harm worries go to child protection instead | HB p.157 |
| DL-206 | **Assumed.** Counselling sessions are Tier 3 for the Student Support team (type grant A17); individual sessions need the primary contact's `COUNSELLING_SESSIONS` consent, except a safeguarding first contact; nobody else sees that sessions exist | HB p.157, p.164; DL-181, DL-184 |
| DL-207 | **Assumed.** Support profile (SEN register) is Tier 3; support plans have team-only goals and Tier 2 classroom strategies shared with the student's teachers, without the diagnosis | HB p.157–158, p.164; DL-60 |
| DL-208 | **Assumed.** Access arrangements per student × exam body; counsellor applies, school or board approves; Assessment and invigilators see what, never why | HB p.158–163; Arch "Access arrangement" |
| DL-209 | **Assumed.** Child protection concerns run on a RESTRICTED CHILD_PROTECTION case whose existence is hidden outside the CP team (stronger than DL-125's locked row); any staff can raise; DPCP and deputies per campus (WB07); parents-not-told needs a reason (paramountcy); staff-implicated concerns link a STAFF_CONCERN | HB p.210–213; DL-163 |
| DL-210 | **Assumed.** Records stay in the student's data location; on a transfer conduct and decisions are history the receiving campus can read, wellbeing Tier 3 is holder decides, child protection stays with the DPCP; nothing here goes to AI; retention pending | DL-39, DL-186; Arch § Security; OQ-261 |

## Open questions (new)

| ID | Question | Why it matters for design | Evidence | Affects | Who can answer | Status |
|---|---|---|---|---|---|---|
| OQ-249 | What behaviour categories and corrective ladders do brands other than GIIS use (OWIS, GMIS)? | CD01, CD02 templates | HB p.173–183 (GIIS only) | CD01, CD02 | Brand principals | Open |
| OQ-250 | Must a Level Coordinator or VP confirm every negative entry, or only SERIOUS ones? Can subject teachers record? | Entry workflow | HB p.173 ("at the discretion of the Coordinator/Vice Principal") | CD03 | GIIS principals | Open |
| OQ-251 | How long does a warning letter or ISS-R stay on a student's record, and does it appear on report cards, transfer history or leaving certificates? | History, transfers, documents | HB p.174, p.207 | CD05, CD06, GV05 | Principals, Group academics | Open |
| OQ-252 | Are fines (vandalism) billed through Fees or collected separately, and who sets amounts? | Fees link | HB p.181–183 | CD05, Fees | Finance Controller | Open |
| OQ-253 | Who sits on each campus's Discipline Committee, and do Student Council members see any case details? | Case participants, access | HB p.170 lists Student Council members | CD06, CC05 | Principals | Open |
| OQ-254 | Does conduct appear on report cards (for example a CBSE discipline grade), and from which records? | Assessment link | Assessment dictionary (report cards) | AS10, CD03 | Academic heads | Open |
| OQ-255 | Is there a merit or points scheme beyond house competitions, and do merits feed house points? | Positive entries, points | HB p.169 (house points per activity) | CD01, CD04, Activities | Principals, house masters | Open |
| OQ-256 | Who in Student Support can read counselling notes: the counsellor only, or the whole team (SEN teachers, career counsellor)? | Type grant scope | HB p.156 (School Counsellor, Career Counsellor) | WB02, A17 | Principals, counsellors | Open |
| OQ-257 | From what age may a student talk to a counsellor confidentially without parental consent, per country? | WB-R02 | HB p.157; OQ-236 | WB02, GV03 | Counsel per country | Open |
| OQ-258 | Which need categories and review cycles does each country require (MOE SG, CBSE CWSN, IB)? | WB03, WB04 lists | HB p.153–158 | WB03, WB04 | Counsellors, Group academics | Open |
| OQ-259 | Which access arrangements does each board allow, with what evidence and for how long? | WB05 list, validity | HB p.158–163 | WB05, Assessment | Exam officers, IB coordinators | Open |
| OQ-260 | Who is on each campus's Child Protection Committee, and which agencies and reporting duties apply per country (SG CPS, India POCSO)? | WB06, WB07 | HB p.211; OQ-190 | WB06, WB07 | Principals, counsel per country | Open |
| OQ-261 | How long are conduct, counselling, SEN and child protection records kept after a student leaves? | Retention rules (PA08) | regulatory-context | All | Group DPO, counsel | Open |
| OQ-262 | What may parents see of counselling and SEN records (in the Parent app later and in a data request)? | Parent view, GV07 | DL-188 | WB02, WB03, GV07 | Group DPO, counsellors | Open |
| OQ-263 | Who keeps confiscated devices and the monthly violation list (COD, discipline head)? | Device register | HB p.196 | CD05 | GIIS principals | Open |
| OQ-264 | When one student harms another (HB p.213 "abuse by another student"), is it a child protection concern, a discipline case, or both? | Routing, links | HB p.213 | CD06, WB06 | Principals, DPCPs | Open |

Existing questions this dictionary depends on: OQ-11, OQ-20, OQ-25, OQ-190, OQ-236.

## Source of truth and integration ownership

| Domain | Entities | Authority | Consumers | Contract |
|---|---|---|---|---|
| Conduct | CD01–CD06 | Level Coordinator / VP (entries, actions); Principal (decisions); brand-country for the catalogue | Activities (merits, later), Assessment (if conduct on report cards, OQ-254), Attendance (OSS days on the register), Student Records (expulsion) | Events with IDs; `conduct_summary(enrolment, year)` counts only |
| Wellbeing | WB01–WB05 | Student Support team under the Principal (HB p.156) | Teachers (strategies chip), Assessment (approved arrangements), Admissions (DL-60 link), Governance (consent, handover) | `has_support_plan`, `approved_arrangements(enrolment, date)` |
| Wellbeing (child protection) | WB06, WB07 | DPCP per campus (HB p.211) | Staff & HR (STAFF_CONCERN link), Governance (sharing record) | No consumer sees content or existence |
| Attendance | AT03 LATE marks | Attendance (DL-97) | Conduct ladder count | Late count per student per year |
| Cases | CC03 DISCIPLINE, CHILD_PROTECTION | Engagement (DL-119) | Conduct, Wellbeing | Restricted case types |
| Legacy (GIIS: MyGIIS, paper files) | Class Teacher's file, counsellor records | Per authority register (PA04) until cutover | One-time import of open plans and arrangements; closed counselling records stay on paper (Assumed) | One-time import |

## Readiness

Design can start on: recording a behaviour entry with the ladder hint, a student's conduct record, the coordinator's queue, corrective actions with parent notification, the DISCIPLINE case with the suspension checklist, the referral form and the referrer's status view, the counsellor's caseload and session notes, support plans with the teachers' strategies view, access arrangements and the exam list, raising a child protection concern and the DPCP's restricted view. Keep generic: categories outside GIIS (OQ-249), merit schemes (OQ-255), student self-consent age (OQ-236, OQ-257), board arrangement lists (OQ-259), agencies outside Singapore (OQ-260), retention (OQ-261). Don't design: medical records and sick bay (later), parent views (later, DL-118), house point totals (Activities).
