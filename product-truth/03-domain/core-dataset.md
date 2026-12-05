# Global Campus OS — Core platform dataset: schools, campuses, people v0.1

**Status:** Proposed, 5 Dec 2026. DL-211…DL-214 Confirmed by Henry 5 Dec 2026; DL-215…DL-219 Assumed (cards to Henry one by one); OQ-265…OQ-268 Open · **Owner:** Henry
**Cites:** [organisation dictionary](./organisation-data-dictionary.md) OR01–OR09 · [admin platform dictionary](./admin-platform-data-dictionary.md) Person, A01, A02 · [student directory](./student-directory-data-dictionary.md) ST01, ST02, ST04, ST05, ST08 · [staff & HR dictionary](./staff-hr-data-dictionary.md) E01, E02, E05, E07 · [academic structure](./academic-structure-data-dictionary.md) AC06 · [fees & billing](./fees-billing-data-dictionary.md) FB05, invoice issuer · [architecture.md](./architecture.md) AR-01…AR-04 · [CONVENTIONS](../CONVENTIONS.md) key columns · DL-22, DL-26, DL-29, DL-39…DL-42, DL-47…DL-50, DL-54, DL-55, DL-58, DL-64, DL-148, DL-149, DL-159, DL-164, DL-169, DL-193, DL-194 · OQ-02, OQ-03, OQ-06, OQ-37, OQ-55…OQ-59, OQ-124, OQ-167, OQ-195
**Tóm tắt (VI):** Một trang tổng hợp "dữ liệu lõi" của nền tảng: trường (brand, pháp nhân), campus và con người (Person, tài khoản, hồ sơ học sinh / phụ huynh / nhân viên). Trang này không định nghĩa lại thực thể nào; nó chỉ ra mỗi thứ nằm ở từ điển nào, các khoảng trống và chỗ chưa nhất quán, và đề xuất DL-211…DL-219 để chốt.

> Drafted by Claude on 5 Dec 2026 at Henry's request ("clarify platform dataset for school, campus, people"). Eleven dictionaries now read the same few master records: the tree, the campus, the legal entity, the Person and the three profiles. They were defined in four different files at four different times. This page puts them on one sheet, lists what is missing or contradictory, and proposes how to settle each point. Entities keep their homes; nothing here overrides a dictionary.

## 1. The core dataset on one page

```
GLOBAL LAYER (Tier 1 only, DL-39)                         DATA LOCATION (one per country, DL-39, DL-47)
─────────────────────────────────────────────────         ─────────────────────────────────────────────
Group  GSG                         OR01 (one node)
 └ Brand  GIIS, OWIS …             OR01 + OR02
    └ Brand-country  GIIS Singapore OR01 + OR03 ── selects ── Data location OR06 (Singapore)
       └ Campus  SMART Campus, Punggol  OR01 + OR04 ─┐
          └ Segment  Primary        OR01 + OR05      │      Enrolment ST02 ── campus_id, operating_entity_id
                                                     │      Employment E02 ── employer_entity_id, operating_entity_id
Legal entity OR07 ── Campus operator OR08 (dated) ───┘      Campus assignment E07 ── campus_id
Setting value OR09 (inherited down the tree)

Person (one per human) ── Account A01 ── Sign-in identity A02     Student ST01 ─┐
   └ profile pointers ──────────────────────────────────────────► Guardian ST04 ─┼─ ST05 relationship
                                                                   Employee E01   │
                                                                   Identity documents ST08 (T3)
```

## 2. Where each record lives today

| Thing people say | Record(s) | Home dictionary | Layer | Status today |
|---|---|---|---|---|
| The group | OR01 GROUP node (no profile) | Organisation | Global | Known (DL-22) |
| A school brand ("GIIS") | OR01 + OR02 Brand | Organisation | Global | Confirmed level (DL-40); legal vs display name Open (OQ-56) |
| A brand in a country ("GIIS Singapore") | OR01 + OR03 Brand-country | Organisation | Global | Confirmed (DL-40) |
| A campus ("SMART Campus, Punggol") | OR01 + OR04 Campus | Organisation | Global | Known; codes Open (OQ-55) |
| A segment ("Primary") | OR01 + OR05 Segment | Organisation | Global | Term Confirmed (DL-29); values Open (OQ-20) |
| A curriculum or programme at a campus | AC01 pack, AC06 offering | Academic structure | Global / cell | Confirmed (DL-109…DL-117) |
| Where data is kept | OR06 Data location | Organisation | Global | Confirmed (DL-39, DL-47) |
| The company behind a school | OR07 Legal entity, OR08 Campus operator | Organisation | Global | Structure Confirmed (DL-41); names Open (OQ-02) |
| A human being | Person | Admin Platform | Global | Confirmed (DL-42, DL-194) |
| Their login | A01 Account, A02 Sign-in identity | Admin Platform | Global | Confirmed (DL-42, DL-169) |
| A learner | ST01 Student, ST02 Enrolment | Student Directory | Cell | Locked spec v1.1 |
| A parent or guardian | ST04 Guardian, ST05 Relationship | Student Directory | Cell (per child's location, DL-55) | Locked spec v1.1 |
| A staff member | E01 Employee, E02 Employment, E07 Campus assignment | Staff & HR | Cell (employer's country, DL-164) | Confirmed (DL-146…DL-164) |
| Passports and passes | ST08 (students, guardians); E01 `identity_document`, HR09 work pass (staff) | Student Directory; Staff & HR | Cell | Known / Confirmed |

## 3. Worked example (synthetic)

Priya Nair teaches CBSE 6–8 Maths at GIIS SMART Campus, Punggol and GIIS East Coast ([student sample](./samples/student-sample.json), [admin platform sample](./samples/admin-platform-sample.json)). For illustration only, suppose her son is in Grade 4 at OWIS Digital Campus, also in Punggol.

| Record | What it holds for Priya | Where |
|---|---|---|
| Person | One `person_id`, display name "Priya Nair", role chips Staff and Guardian, two profile pointers (Employee SG, Guardian SG) | Global |
| A01 + A02 | One account; one GSG sign-in identity (DL-169) with `priya.nair@giis.example` | Global |
| E01 | Employee profile: legal name, date of birth, nationality, work contact | Data location Singapore |
| E02 | One employment with the GIIS Singapore operating entity ("[operating entity — OQ-02]") | Singapore |
| E07 | Two campus assignments: Punggol (primary), East Coast (additional teaching) | Singapore |
| ST04 + ST05 | Guardian profile and a VERIFIED MOTHER relationship to her son's ST01 | Singapore |
| ST02 (son) | Enrolment at OWIS Digital Campus, copying the OWIS campus operator into `operating_entity_id` | Singapore |

She signs in once, switches between Staff and Parent, and a grant at GIIS Singapore never shows her OWIS data (DL-40). Every gap below shows up somewhere in this example.

## 4. Findings

### Gaps (something a screen needs that no record holds)

| # | Gap | Evidence | Proposal |
|---|---|---|---|
| G1 | **"School" has no definition.** People say "school" for a brand (GIIS), a campus (SMART Campus) or a company (the operating entity). The glossary defines "school operating entity" but not "school"; Harrods Phnom Penh is one school on several stage campuses (DL-49) | glossary; organisation dictionary § Modeling boundaries | DL-212 |
| G2 | **Campus contact and address are missing.** OR04 has city and time zone only; `address_ref` is Open (OQ-52). Letters, transfer certificates, invoices and the parent app all print a campus address, phone and email | OR04; FB invoice; GV04 transfer certificate | DL-214 |
| G3 | **No place for registrations.** Government school registration (SG Committee for Private Education, India UDISE+ and state recognition), board affiliation (CBSE affiliation number, IB school code, Cambridge centre number) and tax registration (GST) have no home. AC06 has a free-text `accreditation_ref`; OR07 has one `registration_number`; fees issuer tax number is Open | AC06; OR07; OQ-87; OQ-124 | DL-215 |
| G4 | **Who the office-staff "operator" is.** E02 copies `operating_entity_id` from the campus operator, but group, brand and country office staff have no primary campus (DL-149) | E02; DL-149 | DL-216 |
| G5 | **Duplicate matching has no inputs.** "Matching uses IDs, never names or emails" (DL-42), yet a new enquirer has no ID, and the global layer holds only a display name (DL-39). Nothing says which fields flag a possible duplicate, where the check runs or who works the queue | architecture.md § Person; admissions SR-AD-02; Person | DL-218 |
| G6 | **People who are not student, guardian or employee.** Coaches, agency or contract teachers, volunteers and interns work with children, need compliance checks and sometimes a login, but E02 requires a legal employer | E02 `employment_type`; HR10 checks | DL-219 |
| G7 | **Person display name has no rule.** Person `display_name` is required, but when a person has Employee and Guardian profiles nothing says which name wins | Person | DL-217 |

### Inconsistencies (two files say different things)

| # | Inconsistency | Where | Proposal |
|---|---|---|---|
| I1 | **Key names for tree profiles.** OR04 has `campus_id` (= node ID, DL-48) but OR02, OR03, OR05 only have `scope_node_id`. Fields point at Brand-country as `brand_country_id` (7 fields) and `brand_country_node_id` (5), and at Brand as `brand_id` (2), a column name the target does not have. Breaks DL-193 | OR02–OR05; AD01, E05, OR04, FB, AC | DL-213 |
| I2 | **Legal entity type vs roles.** OR07 stores one `entity_type` "plus OR08 links", while the same entity can operate campuses, employ staff, issue invoices and run the platform. E02 has both `employer_entity_id` and `operating_entity_id`; Fees has `issuer_legal_entity_id`. Nothing says how these relate | OR07; E02; FB invoice | DL-216 |
| I3 | **Same person facts, different shapes.** Gender: ST01 "don't design an enum" (OQ-37), E01 an Assumed enum with no values. Nationality: T3 on ST01/ST04 (because it is read from passports), T2 on E01. Identity documents: ST08 rows for students and guardians, a JSON field on E01 | ST01, ST04, ST08, E01 | DL-217 |
| I4 | **Student legal name T1, staff legal name T2.** Deliberate: teachers need a student's legal name on registers and exam entries; colleagues see a staff member's preferred name only (DL-26, DL-151). Recorded here so it is not "fixed" by accident | ST01, E01 | Keep (DL-217 note) |

### Healthy (checked, no change)

- Every module field that points at a campus uses `campus_id` FK:OR04 (25 fields) or a role prefix (`to_campus_id`, `target_campus_id`).
- Every record that a school act creates copies `operating_entity_id` (ST02, AD08, CC03, E02) and never re-points it (DL-41).
- Samples use the same campus codes everywhere (SG-PGL, SG-ECS, SG-OWD, IN-NOI, KH-HLP, KH-HUP, MY-RKL, UK-HTH, IN-WKB); the only legal entity is the "[operating entity — OQ-02]" placeholder.
- Person is defined once (Admin Platform, DL-194); all 16 `FK:Person` fields point there.

## 5. Proposals (Assumed until Henry confirms)

**DL-211 — One overview, entities keep their homes (Confirmed, Henry 5 Dec 2026).** This page is the single map of the core dataset. It defines nothing; each record stays in its dictionary (organisation, Admin Platform, Student Directory, Staff & HR). Confirmed changes below are made in those dictionaries, and this page is updated to match. *Rejected:* a new "core master data" dictionary that takes over OR01–OR09, Person, ST01/ST04 and E01/E02 (moves IDs again and reopens the locked Student Directory spec).

**DL-212 — "School" is a word, not a level (Confirmed, Henry 5 Dec 2026).** The data has three things people call a school, and screens name the one they mean:

| When someone says "school" and means… | The record | Screen label | Example |
|---|---|---|---|
| the brand families know | Brand (OR02) | Brand, or the brand name | "GIIS" |
| the place a child goes | Campus (OR04) | Campus | "GIIS SMART Campus, Punggol" |
| the company that signs contracts | Legal entity (OR07) via campus operator (OR08) | Operating entity | "[operating entity — OQ-02]" |

The tree stays Group › Brand › Brand-country › Campus › Segment (DL-40); no "School" level is added. Stage campuses of one school (Harrods Phnom Penh) stay separate campuses (DL-49). Glossary gains a "School (plain word)" entry pointing at the three. Whether any regulator registers several campuses as one school is OQ-266. *Rejected:* a School level between Brand-country and Campus (only Harrods needs it today, and it would add a grant level).

**DL-213 — Each tree profile has its own named key (Confirmed, Henry 5 Dec 2026).** Following DL-48 (`campus_id` = node ID) and DL-193 (key column = target key name): OR02 key `brand_id`, OR03 key `brand_country_id`, OR05 key `segment_id`, each equal to its `scope_node_id`. The five `brand_country_node_id` fields become `brand_country_id`. Fields that may point at any level (grants, settings, departments) keep `scope_node_id` FK:OR01. Mechanical; no meaning changes.

**DL-214 — Campus contact card (Confirmed, Henry 5 Dec 2026).** OR04 gains a public contact card, all Tier 1: `address` (structured: lines, postal code, city, region, country), `main_phone`, `main_email`, `website_url`. Campus head is **never typed**: screens show the Principal: the person holding `CAMPUS_LEADER` at the campus (role catalogue). Brand gains `website_url`. Shared sites (OQ-52) simply repeat the address. Values per campus: Known from GSG public pages where listed, otherwise placeholders.

**DL-215 — Registrations as records (new OR10).** One record per registration a campus or legal entity holds, so screens, report cards, transfer certificates and invoices print the right number:

| Field | Meaning |
|---|---|
| `registration_id` | PK |
| `holder_type`, `holder_id` | CAMPUS (OR04) or LEGAL_ENTITY (OR07) |
| `registration_type` | GOVERNMENT_SCHOOL (CPE, UDISE+, state recognition), BOARD (CBSE affiliation, IB school code, Cambridge centre), TAX (GST, VAT), COMPANY (company number) |
| `authority` | Who issued it, e.g. "Committee for Private Education", "CBSE", "IBO" |
| `programme_pack_id` | Optional FK:AC01, when it covers one curriculum (IB DP authorisation) |
| `number` | As issued; formats per country Open (OQ-124, OQ-265) |
| `valid_from`, `valid_to`, `registration_status` | ACTIVE, EXPIRED, WITHDRAWN; expiry raises a task for the brand-country |

AC06 `accreditation_ref` becomes `registration_id` FK:OR10; OR07 `registration_number` moves to an OR10 COMPANY row. Tier 1, global (registrations are public facts). Owner: Tenancy and config; who maintains them is part of OQ-58.

**DL-216 — A legal entity's roles come from links, not a type.** OR07 keeps identity facts only (legal name, country, status, partner agreement). What it does is read from links, and shown as role chips:

| Role chip | Comes from |
|---|---|
| Operator | an OR08 campus operator link |
| Employer | E02 `employer_entity_id` |
| Invoice issuer | Fees invoice `issuer_legal_entity_id` (= the enrolment's `operating_entity_id`) |
| Platform | the GSG entity that runs Campus OS (one, set by Global Admin) |

`entity_type` is replaced by `is_partner` (FRANCHISEE or JV partner, with `partner_agreement_ref`, OQ-03). On E02, `operating_entity_id` is the operator of the primary campus on the start date; **with no primary campus (office staff), it equals `employer_entity_id`**. Controller stays unnamed (OQ-06, AR-04).

**DL-217 — One set of person facts, used by every profile.** Student, Guardian and Employee profiles describe the same kinds of facts the same way:

| Fact | Shape for all profiles | Tier (profile) | Change from today |
|---|---|---|---|
| Legal first / last name | VARCHAR(120); last name required where local naming has one (OQ-37) | T1 student, guardian; T2 staff (I4, deliberate) | None |
| Preferred name | VARCHAR(160) | T1 | None |
| Date of birth | DATE | T2 | None |
| Gender | One shared field and one value list for all profiles, values from OQ-37; until then designs show a free "Gender" field, no enum | T2 | E01 follows ST01 rule |
| Nationality | CHAR(2)[] | T2 | ST01, ST04 move from T3 to T2: a nationality is not a document number; the passport stays T3 |
| Identity documents | ST08 shape (type, number, issuing country, issue and expiry dates), T3, A17 to read | T3 | E01 `identity_document` JSON becomes HR-held rows with the ST08 shape |
| Contact | personal email, phone, address with DL-64 sync for guardians | T2 | None |
| Photo | asset reference; use per consent (OQ-10) | T1 staff directory, T2* student | None |

**Person display name:** the preferred name (else legal first + last) from the Employee profile if there is one, else Guardian, else Student; it changes when that profile's name changes. Student Directory goes to v1.2 for the nationality tier.

**DL-218 — Duplicates are found inside a data location, joined across by known events.** The global layer stays free of matching data (DL-39). Each data location checks new students, guardians, applicants and staff against its own profiles: same legal name and date of birth (students, staff), or same verified phone or email (guardians, enquirers). A hit opens a review item; nothing merges automatically (DL-42, DL-58). The same Person is linked across data locations only through an event that proves it: a campus transfer (GV04), a sign-in identity (AP-R04), a guardian adding a child elsewhere through their own account, or an internal hire (DL-159). Who works the queue: the Admissions or Registrar office for families and applicants, HR for staff, both in their own campus or brand-country; a merge of Persons with profiles in two data locations needs a Global Admin. Which identifiers each country allows for matching: OQ-268. *Rejected:* a global index of hashed emails, phones or document numbers (still personal data in the global layer).

**DL-219 — Non-employees who work with students get an Employee profile.** Coaches, agency or contract teachers, volunteers and interns who work with students are Employee profiles (E01) with an engagement (E02) whose `employment_type` is CONTRACTOR, AGENCY or VOLUNTEER and whose `employer_entity_id` is the GSG entity that engages them. Compliance checks (HR10) apply; leave, appraisal and payroll feeds do not. They get access the same way as staff (position templates, DL-173). Visitors, vendor staff, sponsor contacts and non-guardian emergency contacts are not Persons in v1 (Campus Services and Fees later). Which groups exist per brand: OQ-267.

## 6. New open questions (section Y of the register)

| ID | Question | Why it matters for design | Who can answer |
|---|---|---|---|
| OQ-265 | Which government, board and tax registrations must each campus and legal entity hold per country (CPE, UDISE+, state recognition, GST/VAT), and which must appear on report cards, certificates and invoices? | OR10 types and where numbers print | GSG legal, brand-country heads |
| OQ-266 | Does any regulator register several GSG campuses as one school (Harrods Phnom Penh stage campuses) or one campus as several schools? | Whether a registration can cover many campuses | Harrods and GIIS school leaders |
| OQ-267 | Which non-employee groups work at campuses (coaches, agency teachers, volunteers, interns), who engages them and do they need a login? | DL-219 engagement types and access | Brand HR |
| OQ-268 | Which identifiers may each country use to spot duplicate people (name + date of birth, phone, email, document number)? | DL-218 matching rules | DPOs, counsel |

## 7. What changes where once confirmed

| DL | Files |
|---|---|
| DL-212 | glossary (School), organisation dictionary § Modeling boundaries — **done** |
| DL-213 | organisation OR02, OR03, OR05 keys; `brand_country_node_id` → `brand_country_id` in every dictionary, organisation screen; CONVENTIONS — **done** |
| DL-214 | organisation OR04, OR02 — **done**; organisation sample keeps placeholders until values are collected |
| DL-215 | organisation new OR10; academic structure AC06; OBJ-13, OBJ-14 cards |
| DL-216 | organisation OR07, OR08; staff & HR E02; fees invoice note; OBJ-14 |
| DL-217 | student directory v1.2 (ST01, ST04 nationality tier, gender note); staff & HR E01; admin platform Person display name |
| DL-218 | architecture.md § Person; admin platform Person and AP-R04; admissions SR-AD-02; staff & HR recruitment |
| DL-219 | staff & HR E02 enum, HR10 note |
