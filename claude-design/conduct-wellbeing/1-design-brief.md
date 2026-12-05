# Conduct & Wellbeing — design brief

**Source:** `product-truth/03-domain/conduct-wellbeing-data-dictionary.md` v0.1 (5 Dec 2026). Product truth wins over this brief.
**Modules:** Conduct (`attendance_conduct`) and Wellbeing (`wellbeing`). Staff web app only (DL-118).

## 1. What this module is for

- **Behaviour:** record what happened (incidents and merits), see the handbook's suggested next step, issue actions and tell parents.
- **Discipline:** suspension and expulsion on a restricted DISCIPLINE case; only the Principal decides.
- **Student Support:** referrals, counselling sessions, support profiles and plans, exam access arrangements.
- **Child protection:** any staff member raises a concern; only the DPCP's team ever sees it.

## 2. Words to use

| Say | Not |
|---|---|
| Behaviour entry, merit | Incident (alone), demerit, write-up |
| Suggested: {action} | Required, auto |
| Warning letter, digital badge, incident slip | Strike |
| With committee | Under investigation |
| Out-of-school suspension (OSS), in-school suspension (ISS) | Exclusion |
| Referral to Student Support | Ticket, request |
| Support plan, classroom strategies | IEP (unless the brand uses it), diagnosis |
| Access arrangement | Accommodation (fine in body text) |
| Raise a concern · Sent to the DPCP | Report abuse, case |

## 3. Chips

| List | Value → label → chip |
|---|---|
| Entry | SUBMITTED → Waiting for coordinator → info · CONFIRMED → Confirmed → default · with case → With committee → warning |
| Category | negative → {label} → warning (serious → error) · positive → Merit · {label} → success |
| Ladder hint | "{n}th time this year · suggested: {actions}" → pending card, never a button that issues |
| Discipline | Proposed → warning · Waiting for Country Director → warning · In effect {dates} → error |
| Referral | Sent → info · Accepted → success · Passed on → default · Closed → default |
| Support plan (teachers) | Support plan → info, opens strategies only |
| Access arrangement | {amount} → success when approved · Applied {date} → info |
| Concern (raiser) | Sent to the DPCP {date} → default, nothing else |

## 4. Rules a screen must show

- The ladder suggests from category × stage × how many times this year; staff choose (DL-201). Late arrivals are counted from attendance LATE marks (DL-106).
- Descriptions are factual. Other students on an entry (affected, witness) are never shown to another family (DL-202, DL-203).
- Parents are told when the ladder step says so (HB "a note will be sent to the parent").
- Only the Principal suspends. OSS needs committee meeting, letter, parent conference with counsellor and student, and a hearing; up to 5 days without approval, longer or expulsion needs the Country Director or Management (HB p.205–209). Primary ISS is not recorded (ISS-N).
- A referral's sender sees status only (DL-205). Counselling sessions need the primary contact's counselling consent (HB p.157), and are visible to Student Support only (DL-206).
- Teachers see a "Support plan" chip and classroom strategies, never needs or diagnosis (DL-207).
- Exam lists show approved arrangements, never why (DL-208).
- Child protection concerns go straight to the DPCP; outside the CP team nothing shows they exist; the raiser sees "Sent to the DPCP" only; the Level Coordinator is told one was sent, without the name (DL-209).
- Nothing in this module is sent to AI features.

## 5. Viewers in the sample

Farah Ismail (Class Teacher 7B) · Meera Joshi (Level Coordinator CBSE 6–8, on the Discipline Committee) · Grace Lim (School Counsellor, record keeper for child protection) · Dr Anita Rao (Principal and DPCP).

## 6. Still open (show as "Pending · OQ-xx")

OQ-249 other brands' categories · OQ-250 who confirms entries · OQ-251 how long letters and ISS-R stay · OQ-252 fines billing · OQ-253 Discipline Committee members · OQ-254 conduct on report cards · OQ-255 merit schemes · OQ-256 who reads counselling notes · OQ-257 confidential counselling age · OQ-258 need categories and reviews · OQ-259 board arrangement lists · OQ-260 CP committee and agencies · OQ-261 retention · OQ-262 parent view · OQ-263 device register · OQ-264 peer-on-peer harm.
