---
id: OBJ-17
name: Consent
entities: [GV01, GV02, GV03]   # consent topic, consent request, consent record
owner: governance              # DL-180 (moved from Engagement); asks are sent by Communications (DL-183)
home: cell                     # records in the subject's data location; topics global per brand-country
scope_node: [BRAND_COUNTRY, CAMPUS]
operating_entity: pending      # consent text shows "[data controller — OQ-06]" (AP-09)
effective_dated: true          # valid_from / valid_to; newest answer supersedes, never overwritten
states:                        # GV03 consent_status (AP-10)
  GIVEN: success
  REFUSED: error
  WITHDRAWN: error             # outlined
  NOT_GIVEN: warning           # "No answer"; treated as refused (DL-182)
  NOT_REQUIRED: default
field_groups:
  - name: Consent status chip
    tier: T1
    capability: gov.consent.view          # class teacher sees own class or event only
  - name: Answer, given by, evidence
    tier: T2
    capability: gov.consent.record        # campus office records in v1 (DL-183)
  - name: Restricted topics (counselling)
    tier: T2
    capability: gov.consent.view_restricted
  - name: Topic catalogue
    tier: T1
    capability: gov.consent.view
    edit: [gov.consent_topic.manage]      # Data Protection Lead of the brand-country
actions:
  - gov.consent_topic.manage
  - gov.consent.request
  - gov.consent.record
  - gov.consent.view
  - gov.consent.view_restricted
events: [ConsentRequested, ConsentRecorded, ConsentWithdrawn, ConsentExpired]
variation: [MC-09]
open: [OQ-06, OQ-10, OQ-11, OQ-25, OQ-235, OQ-236, OQ-237, OQ-238, OQ-239]
sample: product-truth/03-domain/samples/governance-sample.json
patterns: [AP-09, AP-10, AP-13, AP-14]
---

# OBJ-17 · Consent

**Status:** Proposed with the governance dictionary v0.1, 5 Dec 2026 (DL-180…DL-189 Confirmed by Henry 5 Dec 2026) · **Owner:** Henry
**Cites:** [governance dictionary](../governance-data-dictionary.md) · DL-44, DL-128 · HB p.157, p.168, p.201

A consent topic is one thing a school asks (photos for social media, an external event, counselling sessions). A request sends the ask to an audience with a due date; a record holds one answer for one child and topic with evidence. No answer by the due date counts as no (HB p.168); only the child's primary contact (contact priority 1, verified) answers (DL-184). A read acknowledgement on an announcement is never consent (DL-128).
