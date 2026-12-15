---
date: 2026-12-13
draft: true
categories:
  - OHDSI
tags:
  - ohdsi
  - community
---

# Which data quality checks should I start with after a Synthea-to-OMOP ETL?

**Source**: [OHDSI Forums](https://forums.ohdsi.org/t/which-data-quality-checks-should-i-start-with-after-a-synthea-to-omop-etl/26667)
**Matched keywords**: OMOP, OHDSI

Hi everyone,
I’m using synthetic EHR data from Synthea to learn how to validate an OMOP CDM load. I’m considering three checks for an initial validation pass:

Reconcile source and target record counts, accounting for expected changes during the ETL.
Check that visits and clinical events reference valid person_id values.
Review standard concept mappings and measure the proportion of unmapped records by domain.

Which checks would you run first? If you use the OHDSI Data Quality Dashboard, are th

<!-- more -->

[:octicons-link-external-24: Read full announcement](https://forums.ohdsi.org/t/which-data-quality-checks-should-i-start-with-after-a-synthea-to-omop-etl/26667){.md-button}
