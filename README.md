# SpineBase Standard

**The open data standard for spine surgery outcomes research.**

SpineBase is a standardized dataset specification designed to enable multi-center collaboration in spine surgery research. It provides a common format for anonymized surgical data, enabling surgeons worldwide to contribute to a shared knowledge base.

## Why SpineBase?

Spine surgery data is fragmented across institutions, stored in heterogeneous formats, and largely inaccessible for large-scale research and AI development. SpineBase solves this by providing:

- **A unified schema** — one row per patient, wide format, standardized follow-up timepoints
- **LLM-friendly design** — built for automated data transformation from any EHR or spreadsheet
- **Privacy by default** — HIPAA and GDPR compliant through robust anonymization
- **Validated outcome measures** — ODI, VAS, satisfaction, return-to-work tracking
- **Longitudinal follow-up** — standardized at 3, 6, 12, and 24 months

## Getting Started

1. **Read the standard:** [`SpineBase_Standard_v1.0.md`](SpineBase_Standard_v1.0.md)
2. **Follow the quick start:** [`Quick_Start_Guide.md`](Quick_Start_Guide.md)
3. **Use the LLM prompt:** Copy the prompt template from the quick start guide, attach your data + this standard, and let the LLM handle the conversion
4. **Validate your data:** Check against the [validation rules](SpineBase_Standard_v1.0.md#5-data-quality-and-validation)

## Data Categories

The standard organizes surgical data into seven categories:

| Category | Key Fields |
|----------|-----------|
| **Demographics** | Age, sex, BMI, smoking, occupation |
| **Surgical Intervention** | Date, procedure, approach, implants, operative time |
| **History** | Prior surgeries, concurrent procedures |
| **Pre-operative** | ODI, VAS back/leg, diagnostic tests, imaging |
| **Complications** | Intraop, early (<30d), late, reoperations |
| **Follow-up** | ODI, VAS, satisfaction, improvement at 3/6/12/24 months |
| **Outcomes** | Fusion status, return to work/sport, patient satisfaction |

## Required Fields (Minimum Viable Dataset)

- `patient_id`, `center_id`, `surgeon_id`
- `sex`, `age_at_surgery`
- `surgery_date`, `procedure_name`, `laterality`
- `preop_odi` OR (`preop_vas_back` AND `preop_vas_leg`)
- At least one follow-up timepoint with ODI or VAS scores

## Current Focus

Version 1.0 focuses on **sacroiliac joint fusion** outcomes. Future versions will expand to lumbar fusion, cervical procedures, and deformity surgery.

## Contributing

SpineBase is developed by [SpineDAO](https://spinedao.com) with input from the Spine Research Community (70+ surgeons). To contribute data or suggest improvements to the standard:

- **Contribute data:** Visit [spinal.science](https://spinal.science) to upload your anonymized datasets
- **Suggest changes:** Open an issue or pull request in this repository
- **Join the network:** Contact SpineDAO at [spinal.science](https://spinal.science)

## License

This standard is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, share, and adapt with attribution to SpineDAO.

---

*SpineDAO — Building Intelligence Around Spine Care*
