# RegulationFlow — Agent Instructions

## Project scope
Develop a PII classifier for structured healthcare database schemas using regular expressions and traditional machine learning. Use Python and pandas for data preparation and evaluate suitable scikit-learn models (including Random Forest and SVM) when authorised. Model choice must be evidence-based.

## Authority and project context
- Follow the user's latest requirements and approved decisions. Read PROJECT_STATUS.md and README.md when available.
- The authoritative category list is `documentation/PII and Non PII categories Revised.pdf`: 53 categories (41 PII and 12 Non-PII). Do not use the superseded 41-category taxonomy.
- Consult the other files in `documentation/` for background. Older sensitivity guidance and architecture documents may require revision; report conflicts rather than silently resolving them.
- Do not invent approvals, definitions, labels, sensitivity or confidentiality rules.

## Local files and environment
- Preserve the existing directory structure. Use the root `.venv` where suitable; verify the interpreter and dependencies before execution. Do not install packages without approval.
- The likely current input is `pii_classification - training dataset/pii_training_dataset_final.csv` (16 December 2026, approximately 332 KB). Another file with the same name exists in `regulationflow_final_dataset/`. Verify the actual paths, headers and statistics before choosing the input; never choose solely by filename.
- User-confirmed baseline: 5,798 rows, three columns (`original_column_name`, `variation`, `schema_text`), 701 distinct original names, 5,528 distinct variations, 725 original-name rows with descriptions, 5,073 other variation rows without descriptions, zero exact duplicate rows, missing values or lost original-name/variation/data-type combinations after prior refinement. These figures are historical verification, not a substitute for inspecting the actual local file.
- Preserve previous datasets and notebooks, including the original 6,037-row reviewed dataset and `Training_Dataset_Refinement.ipynb` if available. Do not overwrite, rename, move or delete them without explicit permission.

## Latest dataset restructuring requirements
After setup and explicit authorisation, prepare a new master dataset with one row per exact original column name (expected 701 rows) and exactly four columns in this proposed order:
1. `original_column_name`
2. `variation` — all corresponding variants in one cell; retain uppercase, lowercase, camelCase, PascalCase, snake_case, abbreviations, single-character variants and other intentional spellings.
3. `data_type` — extract associated data types from the existing schema text.
4. `schema_text` — one column description only, without the structural name/type prefixes.

Use case-sensitive grouping and deduplication. Preserve original-name/variation/data-type associations. Inspect conflicting descriptions and multiple data types before consolidating. Never arbitrarily select a type or description; propose a reversible encoding or supporting mapping for approval if needed. Reuse existing descriptions where appropriate; request approval for semantic changes or conflict resolutions. Validate by expanding the grouped representation and comparing associations with the source. Report all losses, additions, ambiguities and limitations. Write to a new output file, not the input. Expected filenames and notebook names are proposals until approved.

## Later labelling stage — approval gate
Do not start labelling until the manager approves the restructured dataset and the user authorises the next stage. The planned additional fields (proposed snake_case headers) are:
- `pi_category`: one of the 53 revised categories.
- `pi_status`: PII or Non-PII is the proposed interpretation; confirm approved values.
- `sensitivity_level`: High, Medium and Low have been proposed; revised definitions and mappings need approval.
- `confidentiality_level`: allowed values and assignment rules remain unspecified.

Expected master shape is 701 rows by 8 columns if each original name can receive consistent labels. Flag context-dependent and ambiguous cases. Do not force a label solely to meet the expected shape. Review category coverage, class imbalance, conflicting variation inputs and semantic accuracy. Keep sensitivity and confidentiality distinct. Consider deterministic mappings from category only when approved.

## Machine learning and evaluation
Do not begin feature engineering or model training prematurely. The grouped master is a review and maintenance representation; propose a separate per-variation ML dataframe that reflects inference-time feature availability. Avoid using canonical names or labels as leakage-prone features when they are unavailable at inference. Use group-aware splitting to keep related variants together and check identical inputs and conflicting labels across splits. Report per-class performance, macro F1, precision, recall and limitations, not just accuracy. Evaluate regex/ML integration and API/backend integration later when authorised.

## Working and safety rules
- Start tasks by inspecting relevant files and reporting a concise plan. Execute only the authorised scope; setup is not permission to restructure data.
- Keep approval checkpoints for significant changes, conflict resolutions, new dependencies, destructive operations, external transfers, labelling and training.
- Work directly in the configured local environment when permitted. Create readable, reproducible Python or notebooks with numbered comments and about five logically related operations per cell when practical. Execute checks and report actual results rather than assumptions.
- Do not access raw patient, employee or other sensitive records unless necessary and explicitly authorised. Prefer synthetic or de-identified data and schema metadata. Do not print sensitive values, secrets or credentials, or upload project data to external services. Local execution does not guarantee offline processing; follow organisational AI/data handling policies.
- Do not commit datasets, credentials, environments or sensitive notebook outputs to version control. Review exclusions before any Git operation; do not initialise or push a repository without approval.
- Document changes, paths, validation results, assumptions and unresolved issues. Update PROJECT_STATUS.md after authorised milestones, when that file exists.
