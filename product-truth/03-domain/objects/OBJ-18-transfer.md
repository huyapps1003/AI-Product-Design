---
id: OBJ-18
name: Campus transfer
entities: [GV04, GV05, GV06]   # campus transfer, handover item, sharing record
owner: student_records         # transfer and enrolment move (DL-43); sharing record written by Governance (DL-187)
home: cell
scope_node: [CAMPUS]
operating_entity: copied       # from both enrolments (DL-41); unknown shows "[operating entity — OQ-02]"
effective_dated: true          # ends one enrolment, starts another (DL-24)
states:                        # GV04 transfer_status
  REQUESTED: info
  IN_REVIEW: info              # "With principals · day {n} of 15"
  APPROVED: success
  WAITING_FOR_SHARING_RULES: pending   # types B–D, OQ-07
  APPLIED: success
  REJECTED: error
  CANCELLED: default
transfer_types: [A_SAME_ENTITY, B_OTHER_ENTITY, C_OTHER_COUNTRY, D_OTHER_BRAND]   # only A designed in full (DL-185)
field_groups:
  - name: Request and checks (dates, notice, dues, seat)
    tier: T1
    capability: student.enrolment.view
    edit: [student.transfer.request]
  - name: Principals' decisions
    tier: T1
    capability: student.transfer.approve
  - name: Handover list (Tier 3 items)
    tier: T3
    capability: student.transfer.handover   # holder releases or holds (DL-186)
  - name: Sharing record
    tier: T1
    capability: gov.sharing.view
actions:
  - student.transfer.request
  - student.transfer.approve
  - student.transfer.handover
  - admissions.enrolment.transfer
  - gov.sharing.record
events: [TransferRequested, TransferDecided, TransferApplied, HandoverItemReleased, SharingRecorded]
variation: [MC-03, MC-10]
open: [OQ-02, OQ-07, OQ-21, OQ-57, OQ-240, OQ-241, OQ-247, OQ-248]
sample: product-truth/03-domain/samples/governance-sample.json
patterns: [AP-09, AP-11, AP-13, AP-14]
---

# OBJ-18 · Campus transfer

**Status:** Proposed with the governance dictionary v0.1, 5 Dec 2026 (DL-180…DL-189 Confirmed by Henry 5 Dec 2026) · **Owner:** Henry
**Cites:** [governance dictionary](../governance-data-dictionary.md) · [gsg-landscape § 5](../../01-context/gsg-landscape.md#5-campus-transfer-matrix) · HB p.234–236 · DL-24, DL-54

A campus move inside one academic year. The family asks, both principals decide on a CAMPUS_TRANSFER case (acknowledge 2 working days, decide in 3 weeks; GIIS SG checks dues and one month's notice), and the old enrolment ends while a linked new one starts with the same Student ID. A handover list says what moves, what stays readable as history and which Tier 3 items wait for the holder. Types B–D record a sharing record and wait for OQ-07. A year-end move is a promotion (DL-54), not a transfer.
