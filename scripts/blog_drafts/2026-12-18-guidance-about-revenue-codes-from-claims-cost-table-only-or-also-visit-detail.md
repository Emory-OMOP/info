---
date: 2026-12-18
draft: true
categories:
  - OHDSI
tags:
  - ohdsi
  - community
---

# Guidance about revenue codes from claims: COST table only, or also VISIT_DETAIL?

**Source**: [OHDSI Forums](https://forums.ohdsi.org/t/guidance-about-revenue-codes-from-claims-cost-table-only-or-also-visit-detail/26711)
**Matched keywords**: OMOP

Hi all,
We load US medical claims (nested: one claim, many lines) into OMOP CDM 5.4. About 4% of claim lines are hospital (UB-04) lines that carry only a revenue code: no CPT/HCPCS on the same line. Today our ETL drops them, so ER, ICU, room and board, dialysis and hospice lines leave no trace. We want to fix that and would like a third opinion before we settle the design.
What we know

The Revenue Code vocabulary is standard (domain Revenue Code) and has no “Maps to” into Visit or Procedure. As

<!-- more -->

[:octicons-link-external-24: Read full announcement](https://forums.ohdsi.org/t/guidance-about-revenue-codes-from-claims-cost-table-only-or-also-visit-detail/26711){.md-button}
