# Governance — design brief

**Source:** `product-truth/03-domain/governance-data-dictionary.md` v0.1 (5 Dec 2026). Product truth wins over this brief.
**Module:** `governance` (platform module) with Student Records for transfers. Staff web app only (DL-118).

## 1. What this module is for

- **Consent:** what a school asks families to agree to (photos on social media, external events, counselling), who answered, and the evidence.
- **Campus transfers:** a move to another campus inside one academic year, approved by both principals, with a handover list of what moves.
- **Sharing log:** every disclosure outside the operating entity or data location (other entities, regulators, exam boards, insurers).
- **Data requests, incidents, legal holds:** the Data Protection Lead's work queue.

## 2. Words to use

| Say | Not |
|---|---|
| Consent given · Refused · Withdrawn · No answer · Not required | Opted in, declined, pending |
| Campus transfer | Move, migration |
| Handover list: Moves · History only · Stays · Holder decides | Copy, sync |
| Sharing log, sharing record | Disclosure register |
| Data request | DSAR, subject access |
| Data incident | Breach (until assessed) |
| Legal hold · On hold · Lifted | Freeze |
| Data location: Singapore | Cell, region |

## 3. Chips

| List | Value → label → chip |
|---|---|
| Consent | GIVEN → Consent given → success · REFUSED → Refused → error · WITHDRAWN → Withdrawn → error (outlined) · NOT_GIVEN → No answer → warning · NOT_REQUIRED → Not required → default |
| Transfer | IN_REVIEW → With principals → info · APPROVED → Approved → success · APPLIED → Moved {date} → success · REJECTED → Not approved → error · waiting → Pending · OQ-07 (outlined pending) |
| Transfer type | A → Type A · same entity → default · B/C/D → warning |
| Handover | Moves → success · History only → info · Stays → default · Holder decides → warning · Released → success · Held → error |
| Sharing | Shared {date} → success · Authority pending · OQ-07 → pending |
| Incident | Assessing → error · Notified → warning · Closed → default |
| Legal hold | On hold → warning · Lifted → default |

## 4. Rules a screen must show

- No answer by the due date counts as no; those students are left out of the event (HB p.168, DL-182).
- Only the child's primary contact (contact priority 1, verified) answers (DL-184). Other guardians are shown but can't be picked in the record dialog.
- Nothing is overwritten: history lists every answer; the newest counts. A read acknowledgement is not consent (DL-128).
- In v1 the campus office records answers with evidence (form scan, email, MyGIIS); families answer in the Parent app later (DL-183).
- Restricted topics (counselling) are invisible outside the counselling team and the Data Protection Lead (DL-181).
- A transfer needs both principals. GIIS Singapore: acknowledge in 2 working days, decide within 3 weeks, profile updated within 3 working days, one month's notice and no pending dues (HB p.235–236). In Campus OS short notice and pending dues are warnings to the principals, never blocks (DL-185).
- The Student ID never changes; the old enrolment ends "Campus transfer" and the new one links to it (DL-24, DL-31).
- Tier 3 handover items (medical, SEN outcome, child protection, immigration) wait for the holder to release them; never show whether a child protection record exists (DL-186).
- Types B–D stop at "Waiting for data sharing rules · OQ-07"; nothing moves (DL-185).
- Teachers see consent chips only for their class or event; they never see evidence or who answered.
- Any staff member can report an incident; only the Data Protection Lead sees the register (DL-189).

## 5. Viewers in the sample

Lina Goh (Admissions, SG-PGL) records answers and runs transfers · Dr Anita Rao (Principal, SG-PGL) approves the origin side · Priya Nair (teacher in charge) sees her event's chips · Hannah Koh (Data Protection Lead, GIIS Singapore; role DL-176, holder OQ-201) works requests, incidents and holds.

## 6. Still open (show as "Pending · OQ-xx")

OQ-06 controller · OQ-07 sharing authority · OQ-02 operating entity · OQ-235 topic list · OQ-236 student self-consent age · OQ-237 yearly renewal · OQ-238 verification in India · OQ-239 takedown after withdrawal · OQ-240/241 what the receiving campus sees, consents after transfer · OQ-243 data request deadlines · OQ-244 who decides "notifiable" · OQ-245 Singapore breach timings · OQ-246 who may place holds · OQ-248 which campus pairs are really type A.
