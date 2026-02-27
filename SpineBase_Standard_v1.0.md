# SpineBase — Standardized Dataset Specification

**Version 1.0 | January 2026**

SpineDAO Collaborative Research Initiative

---

## 1. Introduction and Purpose

### 1.1 Background

Spine surgery data is currently fragmented across institutions, stored in heterogeneous formats, and largely inaccessible for large-scale AI development. SpineDAO addresses this by providing a unified data standard that enables surgeons to contribute their clinical experience to a collaborative research database while maintaining patient privacy and regulatory compliance.

### 1.2 Objectives

- Enable seamless data contribution from diverse EHR systems and practice management software
- Support LLM-based automated data transformation from local formats to SpineBase standard
- Facilitate AI model development for diagnosis, surgical planning, and outcome prediction
- Maintain HIPAA and GDPR compliance through robust anonymization
- Support longitudinal patient follow-up and outcomes tracking

---

## 2. Data Structure Overview

### 2.1 Core Design Principles

- One row per patient with complete longitudinal data
- Wide format for easy analysis and AI training
- Standardized follow-up timepoints (3, 6, 12, 24 months)
- Validated clinical outcome measures (ODI, VAS)
- Comprehensive complication and revision tracking

### 2.2 Data Categories

The SpineBase standard organizes data into seven primary categories:

1. Patient Identification and Demographics
2. Surgical Intervention Details
3. Pre-operative Clinical Assessment
4. Operative Details and Complications
5. Post-operative Follow-up (3, 6, 12, 24 months)
6. Revision Surgeries and Adjacent Pathology
7. Return to Work and Quality of Life

---

## 3. Core Data Tables

### 3.1 Patient Identification

| Field Name | Data Type | Description |
|-----------|-----------|-------------|
| patient_id | String (unique) | Anonymized unique identifier (system-generated) |
| center_id | String | Contributing institution code |
| surgeon_id | String | Anonymized surgeon identifier |
| data_version | String | SpineBase version (e.g., '1.0') |
| upload_date | Date (ISO 8601) | Date data was contributed to SpineBase |

### 3.2 Demographics

| Field Name | Data Type | Description |
|-----------|-----------|-------------|
| sex | Categorical | Male / Female / Other |
| age_at_surgery | Integer | Age in years at time of index surgery |
| height_m | Float | Height in meters |
| weight_kg | Float | Weight in kilograms |
| bmi | Float | Body mass index (calculated) |
| smoking_status | Categorical | Never / Former / Current (<10/day) / Current (>10/day) |
| occupation_type | Categorical | Sedentary / Light / Moderate / Heavy / Retired / Disabled |
| employment_status | Categorical | Employed / Self-employed / Unemployed / Retired / Disabled |
| workers_comp | Boolean | Work-related injury (Yes/No) |

### 3.3 Surgical Intervention

| Field Name | Data Type | Description |
|-----------|-----------|-------------|
| surgery_date | Date (ISO 8601) | Date of index sacroiliac fusion |
| procedure_name | String | Standardized procedure description |
| laterality | Categorical | Left / Right / Bilateral |
| implant_count | Integer | Number of implants used |
| implant_type | String | Manufacturer and model |
| approach | Categorical | Percutaneous / Mini-open / Open |
| operative_time_min | Integer | Skin-to-skin time in minutes |
| blood_loss_ml | Integer | Estimated blood loss in milliliters |
| length_of_stay_days | Integer | Hospital stay duration |
| asa_class | Categorical | ASA I / II / III / IV |

### 3.4 Previous and Concurrent Surgeries

| Field Name | Data Type | Description |
|-----------|-----------|-------------|
| prior_spine_surgery | Boolean | Any previous spine surgery (Yes/No) |
| prior_surgery_details | Text | Free text: procedure, date, level |
| concurrent_procedures | Text | Other procedures during same operation |
| revision_of_si_fusion | Boolean | Revision of previous SI fusion (Yes/No) |

### 3.5 Pre-operative Assessment

| Field Name | Data Type | Description |
|-----------|-----------|-------------|
| preop_odi | Float (0-100) | Oswestry Disability Index score |
| preop_vas_back | Integer (0-10) | Visual analog scale for back pain |
| preop_vas_leg | Integer (0-10) | Visual analog scale for leg pain |
| diagnostic_injection | Boolean | Positive diagnostic SI injection (Yes/No) |
| imaging_confirmation | Categorical | CT / MRI / Bone scan / Multiple |
| provocation_tests | Text | Positive clinical tests (FABER, Gaenslen, etc.) |

### 3.6 Complications

| Field Name | Data Type | Description |
|-----------|-----------|-------------|
| intraop_complications | Text | Any intraoperative complications |
| early_complications | Text | Complications within 30 days |
| late_complications | Text | Complications after 30 days |
| reoperation | Boolean | Any reoperation required (Yes/No) |
| reoperation_details | Text | Reason and date of reoperation |

### 3.7 Follow-up Data (Repeated for 3, 6, 12, 24 months)

Each follow-up timepoint uses a prefix: `3mo_`, `6mo_`, `12mo_`, `24mo_`

| Field Name | Data Type | Description |
|-----------|-----------|-------------|
| XX_visit_date | Date (ISO 8601) | Actual date of follow-up visit |
| XX_odi | Float (0-100) | Oswestry Disability Index |
| XX_vas_back | Integer (0-10) | Back pain VAS |
| XX_vas_leg | Integer (0-10) | Leg pain VAS |
| XX_satisfaction | Categorical | Very satisfied / Satisfied / Neutral / Dissatisfied / Very dissatisfied |
| XX_improvement_pct | Integer (0-100) | Patient-reported % improvement |
| XX_return_work | Categorical | Not returned / Returned same capacity / Returned modified / Retired |
| XX_return_sport | Categorical | Not returned / Returned same level / Returned reduced level |
| XX_new_symptoms | Text | Any new or worsening symptoms |

### 3.8 Fusion and Radiographic Outcomes

| Field Name | Data Type | Description |
|-----------|-----------|-------------|
| fusion_assessment_date | Date (ISO 8601) | Date of imaging for fusion assessment |
| fusion_status | Categorical | Solid fusion / Partial fusion / Pseudarthrosis / Not assessed |
| implant_position | Categorical | Optimal / Suboptimal / Malpositioned |
| adjacent_pathology | Text | Adjacent segment disease or contralateral SI issues |

### 3.9 Patient-Reported Outcomes

| Field Name | Data Type | Description |
|-----------|-----------|-------------|
| would_repeat_surgery | Categorical | Definitely yes / Probably yes / Unsure / Probably no / Definitely no |
| max_improvement_pct | Integer (0-100) | Maximum improvement achieved at any point |
| time_to_max_improvement | Integer | Months to reach maximum improvement |
| patient_notes | Text | Additional patient comments or observations |

---

## 4. Implementation Guidelines

### 4.1 Data Transformation Workflow

1. **Export** — Extract patient data from local EHR in any format (CSV, Excel, etc.)
2. **Upload** — Provide the exported file to the LLM transformation tool along with this specification
3. **Transform** — LLM automatically maps local field names to SpineBase standard fields
4. **Review** — Surgeon reviews mapping and corrects any errors or ambiguities
5. **Anonymize** — System removes all PHI and generates anonymized patient IDs
6. **Validate** — Automated quality checks ensure data completeness and accuracy
7. **Contribute** — Validated, anonymized data is added to the SpineBase repository

### 4.2 LLM Transformation Prompt Template
```
You are a medical data transformation specialist. I have patient data
from our spine surgery practice that needs to be converted to the
SpineBase standard. Please:

1. Analyze the attached file and identify which columns map to SpineBase fields
2. Create a complete mapping table: Original Field → SpineBase Field
3. Note any data requiring unit conversion or reformatting
4. Identify required SpineBase fields missing from our data
5. Generate the transformed dataset in SpineBase format

Attached: [Your local data file] and SpineBase_Standard_v1.0.md
```

### 4.3 Common Mapping Challenges

**Date Formats:** Convert all dates to ISO 8601 (YYYY-MM-DD).

**Unit Conversions:** Height in meters, weight in kilograms. BMI calculated if not present.

**Categorical Standardization:** Map local values to SpineBase standards (e.g., 'M/F/X' → 'Male/Female/Other').

**Missing Follow-up Data:** Leave fields blank rather than imputing values.

---

## 5. Data Quality and Validation

### 5.1 Required Fields

Records missing these fields will be flagged:

- `patient_id`, `center_id`, `surgeon_id`
- `sex`, `age_at_surgery`
- `surgery_date`, `procedure_name`, `laterality`
- `preop_odi` OR (`preop_vas_back` AND `preop_vas_leg`)
- At least one follow-up timepoint with ODI or VAS scores

### 5.2 Validation Rules

| Field Type | Validation Rule |
|-----------|----------------|
| ODI scores | 0–100 |
| VAS scores | Integers 0–10 |
| BMI | 15–60 (or calculated from height/weight) |
| Age | 18–100 years |
| Dates | Surgery date must precede all follow-up dates |
| Operative time | Positive integer, typically 10–180 minutes |
| Blood loss | Non-negative integer, typically <500ml for SI fusion |
| Improvement % | 0–100 |

### 5.3 Quality Metrics

- **Completeness** — % of required fields populated
- **Follow-up rate** — % of patients with 12-month or 24-month data
- **Data consistency** — % of records passing all validation rules
- **Outlier detection** — Flagging of statistically improbable values

---

## 6. Privacy and Compliance

### 6.1 De-identification Requirements

All data must be fully de-identified per HIPAA Safe Harbor and GDPR:

- Remove all direct identifiers (names, addresses, contact info, medical record numbers, device IDs, biometric data, photos, unique identifying numbers)
- Replace with system-generated anonymized IDs
- Use age at surgery rather than date of birth
- Limit geographic information to country or large region
- Flag rare data combinations that might enable re-identification

### 6.2 Data Usage Agreement

Contributing surgeons and institutions agree that:

- They have obtained necessary institutional approval or IRB exemption
- Data will be used exclusively for research, AI development, and improving spine care
- No attempt will be made to re-identify patients
- Contributors will be acknowledged in publications using the aggregated dataset

---

## 7. Future Expansions

Future versions may include:

- Additional pathologies (lumbar fusion, cervical procedures, deformity surgery)
- Imaging data integration (DICOM metadata, AI-analyzed radiographic parameters)
- Additional PROMs (SF-36, EQ-5D, PROMIS)
- Genetic and biomarker data
- Real-world cost and healthcare utilization data
- Wearable device and activity tracking integration

---

**Version:** 1.0
**Date:** January 2026
**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
**Contact:** SpineDAO — [spinal.science](https://spinal.science)
