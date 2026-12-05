---
id: OBJ-39
name: Child protection concern
entities: [WB06, WB07, CC03]       # concern, safeguarding designation; CHILD_PROTECTION case (RESTRICTED, existence hidden)
owner: wellbeing                   # DPCP per campus (HB p.211)
home: cell
scope_node: [CAMPUS]
operating_entity: pending
effective_dated: false
states:                            # WB06 concern_status; raiser sees SENT only
  SENT: default                    # "Sent to the DPCP {date}" — all the raiser ever sees
  WITH_DPCP: error
  ACTIVE: error
  MONITORING: warning
  CLOSED: default
field_groups:
  - name: Raise a concern (factual account)
    tier: T3
    capability: wellbeing.cp.raise          # all staff
  - name: Concern, decision, external referral, parents informed
    tier: T3
    capability: wellbeing.cp.manage         # DPCP, deputies, committee, record keeper (type grant A17)
  - name: Designated persons per campus
    tier: T1
    capability: wellbeing.cp.designation.manage
actions:
  - wellbeing.cp.raise
  - wellbeing.cp.manage
  - wellbeing.cp.designation.manage
events: [ChildProtectionConcernRaised]
variation: [MC-09]
open: [OQ-190, OQ-260, OQ-261, OQ-264]
sample: product-truth/03-domain/samples/conduct-wellbeing-sample.json
patterns: [AP-13]
---

# OBJ-39 · Child protection concern

**Status:** Proposed with the conduct & wellbeing dictionary v0.1, 5 Dec 2026 (DL-209 Assumed) · **Owner:** Henry
**Cites:** [conduct & wellbeing dictionary](../conduct-wellbeing-data-dictionary.md) · GIIS Student Handbook p.210–213 · DL-125, DL-163

Any staff member can raise a worry that a child may be harmed; it goes straight to the campus's Designated Person for Child Protection (the Principal, then the deputies in order) on a restricted case. Outside the child protection team no screen, count or search shows that it exists; the person who raised it sees only "Sent to the DPCP". The DPCP records the decision, any referral to CPS or the Police (which writes a sharing record), and whether parents were told, with a reason when the paramountcy principle means they were not. A concern that names a staff member also opens a linked staff concern (DL-163).
