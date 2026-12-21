---
date: 2026-12-15
draft: true
categories:
  - OHDSI
tags:
  - ohdsi
  - community
---

# Mismatch in patient count from RWD to OMOP

**Source**: [OHDSI Forums](https://forums.ohdsi.org/t/mismatch-in-patient-count-from-rwd-to-omop/26684)
**Matched keywords**: OMOP

Hi team,
During our exploration of the raw table(obesity), we identified a patient whose obs_type was recorded as pack years.
However, when we checked the same patient in the OMOP table, we observed records with BMI as the source_value, which were mapped to a standard concept ID corresponding to BODY MASS INDEX.
We couldn’t trace how the BMI records in the OMOP tables were derived or mapped from the raw data. We also see patient count mismatches between cohorts built from the raw data and cohort

<!-- more -->

[:octicons-link-external-24: Read full announcement](https://forums.ohdsi.org/t/mismatch-in-patient-count-from-rwd-to-omop/26684){.md-button}
