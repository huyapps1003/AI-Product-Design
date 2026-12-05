---
id: OBJ-38
name: Data incident and legal hold
entities: [GV08, GV09, CC03]    # incident, legal hold; DATA_INCIDENT case (RESTRICTED)
owner: governance
home: cell
scope_node: [BRAND_COUNTRY, CAMPUS]
operating_entity: pending
effective_dated: false
states:                          # GV08 incident_status; GV09 ACTIVE warning, LIFTED default
  REPORTED: error
  ASSESSING: error               # "Assessing · {h} h left" where the country clock exists
  CONTAINED: warning
  NOTIFIED: warning
  CLOSED: default
field_groups:
  - name: Report (what, when, where)
    tier: T2
    capability: gov.incident.report     # any staff member
  - name: Assessment, notifications, people affected
    tier: T2
    capability: gov.incident.manage     # Data Protection Lead
  - name: Legal holds
    tier: T2
    capability: gov.legal_hold.manage
actions:
  - gov.incident.report
  - gov.incident.manage
  - gov.legal_hold.manage
events: [IncidentReported, IncidentNotified, LegalHoldPlaced, LegalHoldLifted]
variation: [MC-09]
open: [OQ-21, OQ-244, OQ-245, OQ-246]
sample: product-truth/03-domain/samples/governance-sample.json
patterns: [AP-13, AP-14]
---

# OBJ-38 · Data incident and legal hold

**Status:** Proposed with the governance dictionary v0.1, 5 Dec 2026 (DL-180…DL-189 Confirmed by Henry 5 Dec 2026) · **Owner:** Henry
**Cites:** [governance dictionary](../governance-data-dictionary.md) · [regulatory-context](../../05-data-governance/regulatory-context.md) · research §08 (PowerSchool)

Anyone can report a suspected incident; it becomes a restricted case for the Data Protection Lead, who assesses it and records who was told and when. India's clock (people at once, Board report within 72 hours) is Known; other countries are pending (OQ-245). A legal hold pauses retention deletion for a person or record set and changes nothing else.
