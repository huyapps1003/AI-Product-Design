---
id: OBJ-37
name: Data request
entities: [GV07, CC03]          # data request; DATA_REQUEST case (RESTRICTED)
owner: governance
home: cell
scope_node: [BRAND_COUNTRY]
operating_entity: pending       # replies show "[data controller — OQ-06]"
effective_dated: false
states:                          # case states plus outcome
  OPEN: info                     # "Due {date}" or "Deadline pending · OQ-243"
  COMPLETED: success
  PARTLY_COMPLETED: warning
  REFUSED_WITH_REASON: error
  WITHDRAWN: default
field_groups:
  - name: Request, requester, identity check, routed lines
    tier: T2
    capability: gov.data_request.manage   # Data Protection Lead (DL-176)
actions:
  - gov.data_request.manage
events: [DataRequestOpened, DataRequestClosed]
variation: [MC-09]
open: [OQ-06, OQ-21, OQ-242, OQ-243]
sample: product-truth/03-domain/samples/governance-sample.json
patterns: [AP-09, AP-13, AP-14]
---

# OBJ-37 · Data request

**Status:** Proposed with the governance dictionary v0.1, 5 Dec 2026 (DL-180…DL-189 Confirmed by Henry 5 Dec 2026) · **Owner:** Henry
**Cites:** [governance dictionary](../governance-data-dictionary.md) · [regulatory-context](../../05-data-governance/regulatory-context.md)

A person (or a verified guardian for a child) asks for a copy, a correction, a deletion, to withdraw consent or to object. It runs on a restricted case for the brand-country Data Protection Lead, who checks identity first and routes each line to the module that owns the data (DL-43). Deadlines per country are pending (OQ-243).
