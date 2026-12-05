---
id: OBJ-21
name: Behaviour entry
entities: [CD01, CD02, CD03, CD04, CD05, CD06, CC03]   # category, ladder step, entry, entry student, corrective action, suspension/expulsion decision; DISCIPLINE case (RESTRICTED)
owner: attendance_conduct          # Conduct domain (DL-200); capability prefix conduct
home: cell                         # categories and ladder are global per brand-country
scope_node: [BRAND_COUNTRY, CAMPUS, SECTION]
operating_entity: pending
effective_dated: false
states:                            # CD03 entry_status; CD06 decision_status
  SUBMITTED: info                  # "Waiting for coordinator"
  CONFIRMED: default
  VOIDED: default
  MERIT: success                   # POSITIVE polarity, "Merit · {n} pts"
  WITH_COMMITTEE: warning          # CD06 PROPOSED
  WAITING_FOR_APPROVAL: warning    # Country Director / Management
  SUSPENSION_IN_EFFECT: error
field_groups:
  - name: Entry (category, when, where, factual description)
    tier: T2
    capability: conduct.entry.record    # any teacher; coordinator/VP confirms
  - name: Students and roles (responsible, affected, witness, recognised)
    tier: T2
    capability: conduct.entry.view      # other students' names never reach another family
  - name: Corrective actions and parent notification
    tier: T2
    capability: conduct.action.issue
  - name: Suspension or expulsion decision (DISCIPLINE case)
    tier: T2
    capability: conduct.decision.record # Principal only; approval conduct.decision.approve
actions:
  - conduct.entry.record
  - conduct.entry.confirm
  - conduct.action.issue
  - conduct.decision.record
  - conduct.decision.approve
  - conduct.category.manage
events: [BehaviourEntryConfirmed, CorrectiveActionIssued, DisciplineDecisionApplied]
variation: [MC-09]
open: [OQ-249, OQ-250, OQ-251, OQ-252, OQ-253, OQ-254, OQ-255, OQ-263, OQ-264]
sample: product-truth/03-domain/samples/conduct-wellbeing-sample.json
patterns: [AP-13, AP-14]
---

# OBJ-21 · Behaviour entry

**Status:** Proposed with the conduct & wellbeing dictionary v0.1, 5 Dec 2026 (DL-200 Confirmed; DL-201…DL-204 Assumed) · **Owner:** Henry
**Cites:** [conduct & wellbeing dictionary](../conduct-wellbeing-data-dictionary.md) · GIIS Student Handbook p.170–183, p.196, p.205–209

Something that happened, written factually, with every student involved and their role. A negative entry shows the ladder hint ("2nd time this year · suggested: warning letter and digital badge") from the brand-country catalogue; staff choose what to do, and parents are told when the step says so. A merit is the same entry with positive polarity and points. Serious cases go to the Discipline Committee on a restricted DISCIPLINE case, where only the Principal can suspend or expel, with the handbook's steps as a checklist.
