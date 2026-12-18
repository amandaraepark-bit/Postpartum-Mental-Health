# Postpartum Mental Health

Group 3 · Maternal Health Fellowship  
Ryan Chou, Gelila Chanie and Amanda Park

![Study Status: Started](https://img.shields.io/badge/Study%20Status-Started-blue.svg)

[Read the study protocol](Protocol.md) · [View the PDF](Protocol.pdf) · [R Markdown source](Protocol.Rmd)

## Research question

Among patients attending routine perinatal care, can mental health concerns and other factors documented in clinical notes help predict whether a clinician will refer a patient to mental health services or prescribe mental health medication during the appointment?

## Rationale and background

A positive depression screen alone cannot tell us whether a clinician made a referral or prescribed medication. Clinical notes may capture symptoms and treatment history that help explain why patients with similar screening scores receive different care.

[Read the full rationale](Protocol.md#6-rationale-and-background) · [View the references](Protocol.md#16-references)

## Study overview

| Study feature | Proposed approach |
| --- | --- |
| Design | Retrospective observational study |
| Population | Adults attending routine prenatal or postpartum visits. The team is reviewing whether to limit eligibility to postpartum visits. |
| Data source | [Johns Hopkins REACH](https://pm.jh.edu/reach/doi/) records from 2016 through 2026, standardized to the OMOP Common Data Model |
| Clinical notes | A large language model will extract symptoms and treatment history documented before the care decision. |
| OHDSI analyses | Clinical characterization, population-level estimation and patient-level prediction |

[Abstract](Protocol.md#3-abstract) · [Study objectives](Protocol.md#7-study-objectives) · [Research methods](Protocol.md#8-research-methods) · [Milestones](Protocol.md#5-milestones)

## Preliminary ATLAS cohorts

| ATLAS ID | Cohort | Qualifying event |
| --- | --- | --- |
| 1501 | Routine perinatal care | A recorded prenatal or postpartum care visit |
| 1505 | Mental health referral | A mental health referral recorded on the visit date |
| 1506 | Mental health medication | A qualifying prescription recorded on the visit date |

### Outcome definitions under review

A referral and an appointment capture different steps in care. A patient may receive a referral without attending an appointment, and a later appointment may be part of ongoing care.

| Protocol sections | What the study would measure |
| --- | --- |
| [Abstract](Protocol.md#3-abstract) and [strengths and limitations](Protocol.md#11-strengths-and-limitations-of-the-research-methods) | Referrals and prescriptions recorded on the visit date, consistent with the preliminary ATLAS cohorts |
| [Outcomes](Protocol.md#85-outcomes) and [time at risk](Protocol.md#91-calculation-of-time-at-risk) | An appointment within 90 days as a proxy for referral, and a prescription during follow-up. The analysis also considers same-day prescriptions. |

The team will confirm which outcome and time window to use before finalizing the cohort definitions.

## Phenotype evaluation and analysis

We will check whether each referral or prescription can be linked to the qualifying visit. For medications, we will examine whether the records distinguish prescribing from dispensing or administration. We will use prior medication history to assess whether a prescription is new or a renewal.

For visits with an Edinburgh Postnatal Depression Scale (EPDS) score, we will compare a model using the score and structured clinical data with a model that also uses information from the note. We will evaluate each outcome separately.

[Data analysis plan](Protocol.md#9-data-analysis-plan) · [Study diagnostics](Protocol.md#10-study-diagnostics) · [Protection of human subjects](Protocol.md#12-protection-of-human-subjects)

## Protocol status

The protocol is under development. Participation by additional OHDSI sites remains unconfirmed. The [amendments log](Protocol.md#4-amendments-and-updates) and [negative controls appendix](Protocol.md#15-appendix-negative-controls) have no entries in this draft.
