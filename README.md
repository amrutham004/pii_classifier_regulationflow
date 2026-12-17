# RegulationFlow — Structured Healthcare PII Classifier

## Overview
RegulationFlow's PII classifier is intended to classify structured healthcare database columns using regular expressions and traditional machine learning. The planned outputs are PI category, PI status, sensitivity level and confidentiality level. The implementation and evaluation of the classifier are future milestones; this repository is currently at the dataset preparation stage.

## Project layout

```text
RegulationFlow/
├── AGENTS.md
├── PROJECT_STATUS.md
├── README.md
├── documentation/
├── .venv/
├── pii_classification - data cleaning/
└── pii_classification - training dataset/
```

The layout reflects the user's folder screenshots. Exact filenames, paths and file contents must be verified locally before use. Existing notebooks and datasets must remain intact.

| Location | Purpose |
|---|---|
| `AGENTS.md` | Persistent working instructions, restrictions and approval gates for Codex |
| `PROJECT_STATUS.md` | Current milestone, historical validation results, decisions and pending work |
| `documentation/` | Project architecture, flow diagram and classification references |
| `.venv/` | Existing local Python virtual environment; dependencies not yet verified |
| `pii_classification - data cleaning/` | Healthcare datasets and data cleaning workflow |
| `pii_classification - training dataset/` | Training datasets, references and dataset preparation notebooks |

## Dataset workflow

The previous refinement exported a three-column dataset with 5,798 records, 701 distinct original column names and 5,528 distinct variation strings, according to the user's verified notebook output. The probable input is `pii_classification - training dataset/pii_training_dataset_final.csv`. A second file with the same name exists in `regulationflow_final_dataset/`; verify both before selecting the input. Preserve all historical data and notebooks.

The next authorised implementation milestone will be consolidation to one row per exact original column name, expected to yield 701 rows and four columns:

| Column | Content |
|---|---|
| `original_column_name` | Unique, case-sensitive canonical column name |
| `variation` | All associated naming variations in one cell |
| `data_type` | Associated data type or types extracted from the original schema text |
| `schema_text` | One column description, without structural name/type prefixes |

The representation for multiple variants and types must be reversible or supported by a separate mapping. Inspect multiple descriptions, ambiguous names and variant/type associations; obtain approval for conflict resolutions. Validate preservation through round-trip expansion. Never overwrite the source file.

After manager approval of the restructured master dataset, the proposed additional columns are `pi_category`, `pi_status`, `sensitivity_level` and `confidentiality_level`. The expected shape is 701 rows by eight columns if consistent labels can be assigned at that granularity. Sensitivity and confidentiality rules and PI status values require confirmation.

## Classification reference

Use `documentation/PII and Non PII categories Revised.pdf` as the authoritative category list: 53 categories, comprising 41 PII and 12 Non-PII categories. Older category lists are superseded. The older sensitivity document is background guidance pending revision; do not assume its rules cover all revised categories. Other documentation provides project context, subject to the latest user-approved requirements.

## Proposed technical architecture

1. Prepare and validate the consolidated master dataset.
2. Obtain manager approval, then assign and review classification labels.
3. Expand grouped variations into a separate ML training representation, preserving approved associations and inference-time feature availability.
4. Analyse class coverage and ambiguity, extract features, and use group-aware evaluation splits to prevent leakage between related variations.
5. Compare traditional ML models (including Random Forest and SVM where appropriate) using measured performance, per-class metrics and macro F1.
6. Integrate regular expressions and ML, then develop and test the API and application integration when authorised.

This is a proposed roadmap, not an implemented architecture or a claim of model performance.

## Local development setup (Windows)

The existing `.venv` should be checked before installing anything. From PowerShell in the project root, the following read-only commands can verify the interpreter and basic package availability:

```powershell
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip show pandas scikit-learn jupyter ipykernel
```

These commands assume a conventional Windows virtual environment; verify the interpreter path if they fail. A `requirements.txt` should be prepared from verified project dependencies, not assumed versions. Do not install or upgrade packages without approval. Configure Codex to use the selected local project folder and the existing environment where appropriate.

## Working rules and data protection

Follow `AGENTS.md` and the latest approved decisions; consult `PROJECT_STATUS.md` at the start of each task. Setup alone does not authorise data transformations, labelling or model training. Maintain reproducible notebooks and validate changes before exporting new files. Keep raw and processed healthcare data, credentials and sensitive notebook outputs out of Git and external transfers. Verify organisational authorisation for AI processing; local execution is not a guarantee of offline processing. Do not initialise or push a repository without approval.

## Current status

Desktop application and local folder selection are complete. The documentation folder, `AGENTS.md` and `PROJECT_STATUS.md` have been saved according to the user's screenshots. Remaining setup includes saving this README, reviewing Git exclusions, verifying Python and dependencies, and final setup verification. See `PROJECT_STATUS.md` for historical dataset metrics and pending decisions. The next implementation task is dataset restructuring, only after explicit authorisation.
