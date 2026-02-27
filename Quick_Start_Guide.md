# SpineBase Quick Start Guide

**Converting Your Data to SpineBase Standard**

---

## Step 1: Export Your Data

Export patient data from your current system in any format:

- Excel (.xlsx or .xls)
- CSV file
- Database export (SQL, Access)
- EHR export (Epic, Cerner, pro.follow.fr, etc.)

## Step 2: Use an LLM to Transform

Use Claude, ChatGPT, or any capable LLM with this prompt:
```
I need to convert my spine surgery patient data to the SpineBase
standard format. I have attached:

1. My current patient data file: [filename]
2. The SpineBase Standard Specification v1.0

Please:

A) Analyze my data and create a mapping table showing:
   - Column in my file → SpineBase field name
   - Any required transformations (units, format, categorization)

B) Identify:
   - Required SpineBase fields missing from my data
   - Data quality issues (invalid values, outliers, missing data)
   - Fields in my data that don't map to SpineBase

C) Generate the converted dataset in SpineBase format as an Excel file with:
   - One row per patient
   - All SpineBase column headers
   - Properly formatted dates (ISO 8601: YYYY-MM-DD)
   - Standardized categorical values
   - Calculated BMI if height/weight available

D) Create a summary report documenting:
   - Number of patients successfully converted
   - Data completeness statistics
   - Any manual review needed
```

## Step 3: Review and Validate

Check the LLM output for:

- Correct field mapping (especially dates, laterality, procedure names)
- Proper categorical standardization (Male/Female, Left/Right/Bilateral, etc.)
- Unit conversions completed (height in meters, weight in kg)
- Follow-up timepoint assignments (3mo, 6mo, 12mo, 24mo)

## Step 4: Anonymize

Before contributing, ensure all PHI is removed:

- Remove name, email, address, phone columns
- Replace with system-generated patient_id
- Use age_at_surgery instead of date of birth
- Remove any free-text notes that might identify patients

## Common Transformation Examples

| Your Data | Transformation | SpineBase |
|-----------|---------------|-----------|
| 03/15/2023 | Convert to ISO 8601 | 2023-03-15 |
| M | Expand abbreviation | Male |
| 5ft 10in | Convert to meters | 1.78 |
| 170 lbs | Convert to kg | 77.1 |
| Right SI joint fusion | Extract laterality | Right |
| IMC 28.4 | Rename field | bmi: 28.4 |
| EVA 7/10 | Map to VAS | preop_vas_back: 7 |

## Step 5: Upload to SpineBase

Visit [spinal.science](https://spinal.science) to upload your converted dataset. The platform will:

1. Validate all fields against SpineBase rules
2. Auto-detect and block any remaining PHI
3. Score your data quality (0–100)
4. Insert into the collaborative database

---

**Questions?** Contact SpineDAO at [spinal.science](https://spinal.science)
