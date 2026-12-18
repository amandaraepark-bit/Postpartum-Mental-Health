# Postpartum Mental Health

![Study Status: Started](https://img.shields.io/badge/Study%20Status-Started-blue.svg)

[Read the study protocol](Protocol.md) · [View the PDF](Protocol.pdf) · [R Markdown source](Protocol.Rmd)

Group 3 · Maternal Health Fellowship

## Research question

Among patients attending routine perinatal care, can mental health concerns and other factors documented in clinical notes help predict whether a clinician will refer a patient to mental health services or prescribe mental health medication during the appointment?

> **Draft for team review**  
> Sections 3 and 11 describe referrals and prescriptions recorded on the visit date. Sections 7–10 use later appointments as a proxy for referral. Section 9.1 allows 90 days of follow-up and includes same-day prescriptions. Which outcomes and time window should the study use? See the [abstract](Protocol.md#3-abstract), [outcome definitions](Protocol.md#85-outcomes) and [time at risk](Protocol.md#91-calculation-of-time-at-risk).

## Study overview

| Study attribute | Details |
| --- | --- |
| Study team | Ryan Chou, Gelila Chanie and Amanda Park |
| Study type | Clinical Application |
| Analytics use cases | Characterization, Population-Level Estimation, Patient-Level Prediction |
| Design | Retrospective observational study |
| Proposed data source | [Johns Hopkins REACH](https://pm.jh.edu/reach/doi/) using the OMOP Common Data Model |
| Proposed record years | 2016 through 2026 |
| Data partners | Additional OHDSI sites have yet to be confirmed. |
| Tags | Perinatal mental health, postpartum depression, clinical notes, natural language processing |

## Phenotype development

The preliminary ATLAS definitions describe the same-day design. The appointment outcome in the follow-up analysis would require a separate definition.

| ATLAS ID | Preliminary phenotype | Qualifying record |
| --- | --- | --- |
| 1501 | Routine perinatal care | A prenatal or postpartum care visit |
| 1505 | Mental health referral | A referral recorded on the date of the qualifying visit |
| 1506 | Mental health medication | A qualifying prescription recorded on the date of the visit |

## Phenotype evaluation and analysis

The team will assess how reliably the records distinguish referrals from appointments and prescription orders from dispensing or administration. It will also assess whether orders can be linked to the qualifying visit and whether the available medication history distinguishes new prescriptions from renewals.

The [analysis plan](Protocol.md#9-data-analysis-plan) describes separate models for the two outcomes. The team will compare predictions based on structured clinical data with predictions that also use information extracted from notes. The [diagnostics](Protocol.md#10-study-diagnostics) cover sample size, cohort comparability and systematic error.

## Next steps

- Agree on the primary outcome definitions, observation window and eligible visit types.
- Review the proposed phenotypes against the available data and address gaps in referral capture.
- Review [amendments and updates](Protocol.md#4-amendments-and-updates) and the [negative controls appendix](Protocol.md#15-appendix-negative-controls). The team has provided no entries for either section.

The protocol is under development. No study results are reported.
