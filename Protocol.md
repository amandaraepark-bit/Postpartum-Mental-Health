# Postpartum Mental Health

Group 3 · Maternal Health Fellowship · Draft for review

Ryan Chou, Gelila Chanie and Amanda Park

> **Outcome definition for review**  
> Sections 3 and 11 describe referrals and prescriptions recorded on the visit date. Sections 7–10 use later appointments as a proxy for referral. Section 9.1 allows 90 days of follow-up and includes same-day prescriptions. Which outcomes and time window should the study use?

<a name="sec-1"></a>

## 1. Table of Contents

- [2. List of Abbreviations](#sec-2)
- [3. Abstract](#sec-3)
- [4. Amendments and Updates](#sec-4)
- [5. Milestones](#sec-5)
- [6. Rationale and Background](#sec-6)
- [7. Study Objectives](#sec-7)
  - [7.1 Primary Hypotheses](#sec-7-1)
  - [7.2 Secondary Hypotheses](#sec-7-2)
  - [7.3 Primary Objectives](#sec-7-3)
  - [7.4 Secondary Objectives](#sec-7-4)
- [8. Research Methods](#sec-8)
  - [8.1 Study Design](#sec-8-1)
  - [8.2 Data Sources](#sec-8-2)
  - [8.3 Study Population](#sec-8-3)
  - [8.4 Exposures](#sec-8-4)
  - [8.5 Outcomes](#sec-8-5)
  - [8.6 Covariates](#sec-8-6)
- [9. Data Analysis Plan](#sec-9)
  - [9.1 Calculation of Time at Risk](#sec-9-1)
  - [9.2 Model Specification](#sec-9-2)
  - [9.3 Pooling Effect Estimates Across Databases](#sec-9-3)
  - [9.4 Analyses to Perform](#sec-9-4)
  - [9.5 Output](#sec-9-5)
  - [9.6 Evidence Evaluation](#sec-9-6)
- [10. Study Diagnostics](#sec-10)
  - [10.1 Sample Size and Study Power](#sec-10-1)
  - [10.2 Cohort Comparability](#sec-10-2)
  - [10.3 Systematic Error Assessment](#sec-10-3)
- [11. Strengths and Limitations of the Research Methods](#sec-11)
- [12. Protection of Human Subjects](#sec-12)
- [13. Management and Reporting of Adverse Events and Adverse Reactions](#sec-13)
- [14. Plans for Disseminating and Communicating Study Results](#sec-14)
- [15. Appendix: Negative controls](#sec-15)
- [16. References](#sec-16)

<a name="sec-2"></a>

## 2. List of Abbreviations

| Abbreviation | Full term |
| --- | --- |
| CDM | Common Data Model |
| EHR | Electronic health record |
| EPDS | Edinburgh Postnatal Depression Scale |
| IRB | Institutional review board |
| JHU | Johns Hopkins University |
| LLM | Large language model |
| [OHDSI](https://www.ohdsi.org/about-ohdsi/) | Observational Health Data Sciences and Informatics |
| [OMOP](https://ohdsi.github.io/CommonDataModel/) | Observational Medical Outcomes Partnership |
| [REACH](https://pm.jh.edu/reach/doi/) | Research Enclave for Analyzing Clinical Health Data |
| [SNOMED CT](https://www.nlm.nih.gov/research/umls/Snomed/snomed_main.html) | Systematized Nomenclature of Medicine Clinical Terms |

<a name="sec-3"></a>

## 3. Abstract

This retrospective study will examine whether mental health concerns documented in clinical notes help predict referral and prescribing decisions during routine prenatal and postpartum visits.

Using de-identified electronic health records from Johns Hopkins REACH, we will group visits by the actions recorded that day. Each visit may include a mental health referral, a prescription for a psychotropic medication, both or neither. The analysis will distinguish orders linked to the visit from those matched by date alone. A large language model will extract symptoms and treatment history from the notes using only information available before the clinician’s decision.

We will compare how often clinicians document specific concerns across the four groups and estimate each concern’s association with referral and prescribing separately. For visits with a recorded depression screening score, we will assess how accurately the score and other structured clinical data predict each decision for an individual patient. We will then test whether adding information from the notes improves those predictions.

<a name="sec-4"></a>

## 4. Amendments and Updates

*No entries in this draft.*

<a name="sec-5"></a>

## 5. Milestones

| Milestone | Target Completion |
| --- | --- |
| Establish research questions and study objectives | Prior to phenotype development |
| Develop preliminary phenotype definitions and concept sets in ATLAS | Prior to feasibility assessment |
| Evaluate data availability and phenotype feasibility | Prior to finalizing cohort definitions |
| Refine cohort definitions, eligibility criteria and outcome measures | Prior to finalizing the study design |
| Establish the clinical note extraction and validation methodology | Prior to finalizing the analysis plan |
| Finalize the statistical analysis plan and study diagnostics | Prior to protocol review |
| Review and submit the completed study protocol | Following team review and incorporation of feedback |

<a name="sec-6"></a>

## 6. Rationale and Background

Mental health is a significant concern during the perinatal period, but screening or identifying mental health concerns does not necessarily lead to treatment. [[1, 2, 3]](#sec-16) Literature documents gaps between identification, referral, and treatment in perinatal mental health care, making it important to understand how care decisions occur during routine perinatal visits. [[1, 2, 3]](#sec-16)

Clinical notes may contain symptoms and contextual information that are not fully represented in structured data. [[4, 5, 6]](#sec-16) Although research has explored extracting symptoms from clinical notes, whether note-derived information can predict same-visit mental health management decisions in perinatal care is not established. [[4, 6, 7]](#sec-16) This study will explore whether factors extracted from notes using an LLM are associated with or can predict a recorded mental health or psychiatry appointment, used as a proxy for connection to care, or a mental health medication prescription.

<a name="sec-7"></a>

## 7. Study Objectives

The overall objective is to determine whether mental health concerns and other factors documented in clinical notes from routine perinatal care visits can help predict whether a patient has a recorded mental health or psychiatry appointment, or receives a mental health medication prescription, after the visit.

<a name="sec-7-1"></a>

### 7.1 Primary Hypotheses

Among patients attending routine perinatal care, note-derived mental health concerns and other relevant factors will be associated with the likelihood of a recorded mental health or psychiatry appointment, or a mental health medication prescription, following the visit.

<a name="sec-7-2"></a>

### 7.2 Secondary Hypotheses

The information documented in clinical notes will differ between visits followed by a recorded mental health or psychiatry appointment, visits followed by a mental health medication prescription, visits followed by both, and visits followed by neither. Prediction performance may differ between the appointment and medication outcomes.

<a name="sec-7-3"></a>

### 7.3 Primary Objectives

To develop and evaluate models using information extracted from unstructured clinical notes to predict whether a patient has a recorded mental health or psychiatry appointment, or a mental health medication prescription, following a routine perinatal care visit.

<a name="sec-7-4"></a>

### 7.4 Secondary Objectives

To characterize the mental health concerns and other note-derived factors documented at visits followed by a recorded mental health or psychiatry appointment or a mental health medication prescription. To compare the associations and prediction performance of note-derived factors for the appointment and medication outcomes separately.

<a name="sec-8"></a>

## 8. Research Methods

<a name="sec-8-1"></a>

### 8.1 Study Design

This is a retrospective observational study of routine perinatal care visits recorded in JHU REACH from 2016 through 2026. We will describe mental health concerns documented in clinical notes and examine whether note information is associated with or predicts a recorded mental health or psychiatry appointment, or a mental health medication prescription, following the visit.

<a name="sec-8-2"></a>

### 8.2 Data Sources

We will use Johns Hopkins University Research Enclave for Analyzing Clinical Health Data (JHU REACH), which contains Johns Hopkins electronic health record data in the OMOP Common Data Model. [[9]](#sec-16) As an OHDSI network study, we plan to collaborate with additional participating sites that use OMOP-standardized data; the sites and availability of comparable data have not yet been confirmed. The study will use structured data to identify perinatal visits, mental health or psychiatry appointments, and mental health medication prescriptions. De-identified clinical notes will be analyzed within the REACH secure environment using an LLM to identify mental health concerns and other relevant predictors. Access to the data and notes will be subject to the required Johns Hopkins approvals. Note-based analyses may be limited to sites where clinical notes are available and approved for analysis.

<a name="sec-8-3"></a>

### 8.3 Study Population

The study population will include adult patients with a recorded prenatal or postpartum care visit during the study period. Each qualifying visit will be an index visit. We will confirm whether the study includes both prenatal and postpartum visits or focuses specifically on postpartum care.

<a name="sec-8-4"></a>

### 8.4 Exposures

For the population-level analysis, exposures will be mental health concerns and other relevant factors identified in the clinical note from the qualifying perinatal visit using an LLM. For the patient-level prediction analysis, these note-derived factors will be predictors. We will use information available at the time of the visit and take steps to avoid using note content that directly documents the outcome, such as a referral or prescribing decision.

<a name="sec-8-5"></a>

### 8.5 Outcomes

The outcomes will be a mental health or psychiatry appointment recorded after the qualifying perinatal visit and a mental health medication prescription recorded after the visit. Because direct referral data are not available, a recorded mental health or psychiatry appointment will be used as a proxy for referral or connection to mental health care. This is an imperfect proxy: the appointment may not have resulted from a referral, and a referral may not lead to an appointment recorded in REACH. We will define a follow-up period and clarify whether the appointment outcome refers to a scheduled or completed appointment. We will also determine whether the medication outcome includes new prescriptions, renewals, or both.

<a name="sec-8-6"></a>

### 8.6 Covariates

Potential covariates include patient age, prenatal or postpartum visit type, relevant mental health diagnoses, prior mental health medication use, and other clinical or demographic information available in REACH. We will confirm data availability and specify the final covariates before analysis. For prediction, only information available at the time of the visit will be used as a predictor.

<a name="sec-9"></a>

## 9. Data Analysis Plan

<a name="sec-9-1"></a>

### 9.1 Calculation of Time at Risk

The Index data (day 0) will be defined as the date of the qualifying routine perinatal care visit. Patients will be assessed for a recorded mental health appointment or a mental health medication prescription within 90 days following the index visit. Same day mental health medication prescription will also be considered. Follow up will end at 90 days, death, the end of available data. Sensitivity analysis using 30 and 60 days follow up periods will be conducted to assess the impact of different time at risk windows on study findings.

<a name="sec-9-2"></a>

### 9.2 Model Specification

Logistic regression will be used to examine associations between patient characteristics and LLM-extracted factors from perinatal visit notes and two separately defined outcomes: a subsequent recorded mental health or psychiatry appointment, used as a proxy for referral or connection to care, and a mental health medication prescription. Potential covariates include patient age, perinatal visit type, prior mental health diagnoses, and prior medication use. Repeated visits from the same patient will be accounted for using an appropriate clustered or multilevel approach. For the prediction analysis, model performance will be evaluated on held-out data using prespecified discrimination and calibration measures, with note predictors restricted to information available before the outcome decision.

<a name="sec-9-3"></a>

### 9.3 Pooling Effect Estimates Across Databases

If additional OHDSI sites participate, each site will conduct the prespecified analyses locally using standardized cohort definitions, outcome definitions, and analytical methods. Differences in patient populations, clinical documentation, and data availability will be assessed. Clinical note based analyses will be limited to sites with comparable clinical note availability.

<a name="sec-9-4"></a>

### 9.4 Analyses to Perform

We will examine the characteristics of patients attending routine prenatal care visits and how frequently they have subsequent mental health appointments or receive mental health medication prescriptions. We will assess whether mental health concerns and other relevant factors documented in clinical notes are associated with these outcomes and whether information extracted from clinical notes can help predict them. Depending on data availability we may compare findings between prenatal and postpartum visits and between visits with documented mental health screening information.

<a name="sec-9-5"></a>

### 9.5 Output

The study will report the characteristics of patients attending routine perinatal care visits, the association between factors documented in clinical notes and subsequent mental health appointments or medication prescriptions. Findings across different follow up periods will also be reported. If additional sites participate, estimates will be reported where appropriate.

<a name="sec-9-6"></a>

### 9.6 Evidence Evaluation

The findings will be evaluated by comparing model performance with and without information extracted from clinical notes using an LLM. Model performance will be assessed using prespecified measures of discrimination and calibration on held-out data. Results will also be compared across 30, 60, and 90-day follow-up periods. Where data permit, findings will be compared between prenatal and postpartum visits and based on the availability of EPDS documentation. Results will be interpreted cautiously because recorded mental health appointments may not directly reflect referrals, and care received outside participating healthcare systems may not be captured.

<a name="sec-10"></a>

## 10. Study Diagnostics

<a name="sec-10-1"></a>

### 10.1 Sample Size and Study Power

Sample size will be assessed based on the number of qualifying perinatal care visits, the availability of clinical notes, and the number of recorded mental health appointments and medication prescriptions.

<a name="sec-10-2"></a>

### 10.2 Cohort Comparability

Patient characteristics will be examined across visits followed by a mental health appointment, a mental health medication prescription, both outcomes, or neither. Characteristics may include patient age, perinatal visit type, prior mental health diagnoses, and prior medication use. Differences in patient populations, clinical documentation, and data availability across participating sites will also be considered.

<a name="sec-10-3"></a>

### 10.3 Systematic Error Assessment

Potential sources of systematic error include incomplete capture of mental health care received outside participating healthcare systems, differences in clinical documentation, and limited availability of clinical notes.

<a name="sec-11"></a>

## 11. Strengths and Limitations of the Research Methods

Linking clinical notes to structured electronic health records allows us to assess the predictive value of documented symptoms and treatment history beyond depression screening scores. We will estimate associations and evaluate prediction separately for same-day mental health referrals and prescriptions for mental health medications.

For visits with a recorded Edinburgh Postnatal Depression Scale (EPDS) score, we propose comparing a baseline model containing the score and clinical covariates with a model that adds note-derived predictors. Both models would exclude duplicate EPDS items and scores extracted from notes.

Using documented treatment decisions as predictors can inflate apparent model performance. [[8]](#sec-16) We will restrict predictors to information available before the referral or prescribing decision. We propose comparing large language model (LLM) extractions with manual review of a sample of notes to assess symptom status, timing and outcome leakage.

Notable limitation - EPDS (Edinburgh Postnatal Depression scale) is sometimes pasted into notes, separately providing additional information about symptoms in a structured form. Whether EPDS is there should be adjusted for as a covariate or factor in predictions.

The seven RxNorm ingredients and their descendants yielded 13,912 concepts in the preliminary medication set. We will assess whether the OMOP drug exposure type reliably distinguishes prescription orders from dispensing and administration records. For both outcomes, a date match alone cannot confirm that an order originated during the qualifying visit.

Cohort 1506 requires no minimum observation period before the visit. The first recorded prescription alone cannot establish treatment initiation. We propose using order details and prior medication history to classify prescriptions as new, renewed or indeterminate.

<a name="sec-12"></a>

## 12. Protection of Human Subjects

The study will use de-identified records from the Johns Hopkins Research Enclave for Analyzing Clinical Health Data (REACH). [[9]](#sec-16) Investigators will complete applicable institutional review, training and access requirements before using study data. The reviewing institution will determine consent requirements.

Only authorized personnel will review clinical notes and run LLM analyses within REACH. Notes and patient-level outputs will remain in the secure environment. If additional sites participate, they will conduct analyses locally and share only aggregate results approved for release.

<a name="sec-13"></a>

## 13. Management and Reporting of Adverse Events and Adverse Reactions

The study uses existing records and involves no treatment assignment. The protocol excludes prospective monitoring of clinical adverse events and adverse drug reactions.

The primary research risk is a breach of confidentiality. The team will promptly notify the principal investigator and privacy officials of suspected breaches and document containment and corrective actions. The principal investigator will report qualifying incidents to the institutional review board within the required timeframe.

<a name="sec-14"></a>

## 14. Plans for Disseminating and Communicating Study Results

If the study proceeds, the team will share aggregate findings with investigators and clinical collaborators. Reports will describe visits with a recorded referral, a prescription, both or neither. For each outcome, we will report adjusted associations with confidence intervals and evaluate model discrimination and calibration using data from patients excluded from model training.

Reports will distinguish orders linked to the qualifying encounter from those matched by date alone and address incomplete referral capture and uncertain prescription status. External presentations and publications will follow institutional disclosure requirements.

<a name="sec-15"></a>

## 15. Appendix: Negative controls

*No entries in this draft.*

<a name="sec-16"></a>

## 16. References

1. Byatt N, Xu W, Levin LL, Moore Simas TA. Perinatal depression care pathway for obstetric settings. Int Rev Psychiatry. 2019;31(3):210-228. [doi:10.1080/09540261.2018.1534725](https://doi.org/10.1080/09540261.2018.1534725)

2. Xue WQ, Cheng KK, Xu D, Jin X, Gong WJ. Uptake of referrals for women with positive perinatal depression screening results and the effectiveness of interventions to increase uptake: a systematic review and meta-analysis. Epidemiol Psychiatr Sci. 2020;29:e143. [doi:10.1017/S2045796020000554](https://doi.org/10.1017/S2045796020000554)

3. Moore Simas TA, Flynn MP, Kroll-Desrosiers AR, et al. A systematic review of integrated care interventions addressing perinatal depression care in ambulatory obstetric care settings. Clin Obstet Gynecol. 2018;61(3):573-590. [doi:10.1097/GRF.0000000000000360](https://doi.org/10.1097/GRF.0000000000000360)

4. Adekkanattu P, Vekaria V, Zhang Y, et al. Identifying postpartum depression subtypes using natural language processing and clinical notes. BMJ Ment Health. 2026;29(1):e302066. [doi:10.1136/bmjment-2025-302066](https://doi.org/10.1136/bmjment-2025-302066)

5. Koleck TA, Tatonetti NP, Bakken S, et al. Identifying symptom information in clinical notes using natural language processing. Nurs Res. 2021;70(3):173-183. [doi:10.1097/NNR.0000000000000488](https://doi.org/10.1097/NNR.0000000000000488)

6. Koleck TA, Dreisbach C, Bourne PE, Bakken S. Natural language processing of symptoms documented in free-text narratives of electronic health records: a systematic review. J Am Med Inform Assoc. 2019;26(4):364-379. [doi:10.1093/jamia/ocy173](https://doi.org/10.1093/jamia/ocy173)

7. Hu Y, Zuo X, Zhou Y, et al. Information extraction from clinical notes: are we ready to switch to large language models? J Am Med Inform Assoc. 2026;33(3):553-562. [doi:10.1093/jamia/ocaf213](https://doi.org/10.1093/jamia/ocaf213)

8. Davis SE, et al. A framework for understanding label leakage in machine learning for health care. J Am Med Inform Assoc. 2024;31(1):274-280. [doi:10.1093/jamia/ocad178](https://doi.org/10.1093/jamia/ocad178)

9. Chute CG, Ray S, Aziz KB, et al. JHU REACH. Version JHU.DS. Johns Hopkins Medicine; 2026. [doi:10.26144/DCMA-HA86](https://doi.org/10.26144/DCMA-HA86)

10. Milestone table created by ChatGPT
