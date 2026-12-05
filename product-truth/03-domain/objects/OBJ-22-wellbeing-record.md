---
id: OBJ-22
name: Wellbeing record
entities: [WB01, WB02, WB03, WB04, WB05]   # referral, counselling session, support profile, support plan, access arrangement
owner: wellbeing                   # Student Support team under the Principal (HB p.156)
home: cell
scope_node: [CAMPUS]
operating_entity: pending
effective_dated: true              # plans and arrangements have valid dates
states:
  REFERRAL_SENT: info
  REFERRAL_ACCEPTED: success
  SUPPORT_PLAN_ACTIVE: info        # teachers see "Support plan" chip and strategies only
  ARRANGEMENT_APPROVED: success
  ARRANGEMENT_APPLIED: info
  ARRANGEMENT_REJECTED: error
field_groups:
  - name: Referral status (referrer sees status only)
    tier: T2
    capability: wellbeing.referral.create
  - name: Referral text, counselling sessions and notes
    tier: T3
    capability: wellbeing.session.record      # Tier 3 type grant (A17)
  - name: Support profile (needs, diagnosis, reports)
    tier: T3
    capability: wellbeing.support.manage
  - name: Support plan classroom strategies
    tier: T2
    capability: wellbeing.support.view_strategies   # the student's teachers
  - name: Access arrangement (what, valid dates)
    tier: T2
    capability: wellbeing.access_arrangement.view   # Assessment, invigilators; never the reason
actions:
  - wellbeing.referral.create
  - wellbeing.referral.manage
  - wellbeing.session.record
  - wellbeing.support.manage
  - wellbeing.access_arrangement.manage
events: [ReferralSent, ReferralAccepted, SupportPlanActivated, AccessArrangementApproved]
variation: [MC-09]
open: [OQ-236, OQ-256, OQ-257, OQ-258, OQ-259, OQ-261, OQ-262]
sample: product-truth/03-domain/samples/conduct-wellbeing-sample.json
patterns: [AP-10, AP-13, AP-14]
---

# OBJ-22 · Wellbeing record

**Status:** Proposed with the conduct & wellbeing dictionary v0.1, 5 Dec 2026 (DL-205…DL-208 Assumed) · **Owner:** Henry
**Cites:** [conduct & wellbeing dictionary](../conduct-wellbeing-data-dictionary.md) · GIIS Student Handbook p.155–164

How the Student Support team helps a student: a referral anyone can send (the sender then sees status only), counselling sessions that only the team can read and that need the primary contact's counselling consent, a support profile for students with special educational needs, support plans whose classroom strategies the student's teachers see without the diagnosis, and exam access arrangements that Assessment and invigilators read without the reason. Medical records come later.
