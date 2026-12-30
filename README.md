# MPDS paper: public code, data, and evaluation results

This repository provides the public code, benchmark inputs, saved outputs, evaluation rubrics, and analysis tables for the Multi-Persona Debate System (MPDS) study.

## Contents

| Location | Contents |
| --- | --- |
| `code/` | Original 30-case generation and scoring source bundle, including the working-tree `score_ihq.py` file. |
| `data/` | Original benchmark inputs, safe retrieval metadata, released outputs, and IHQ artifacts. |
| `revision/data_s1/` | Analysis workbook `Data_S1_revision_260930_v4.xlsx`, including benchmark scores, claim audits, `Human_Expert`, `PBA_Followup`, and `Appeal_Tables` worksheets. |
| `revision/config/`, `revision/protocol/`, `revision/tools/` | Supplementary experiment settings, frozen procedures, and generation/analysis scripts. |
| `revision/inputs/` | Public-safe situation/context files and retrieval/block metadata. Plaintext OpenAlex abstract pools are not included. |
| `revision/outputs/` | Final answers, sanitized debate outputs, and public run manifests for completed supplementary runs. |
| `revision/evaluation/`, `revision/analysis/`, `revision/results/` | Rubrics, frozen judge prompts/schemas, scores, two-expert public summaries, PBA diagnostic analyses, companion SI CSV tables, and aggregate compute summaries. |
| `RELEASE_FILE_MANIFEST.csv` | Per-file byte counts and SHA-256 hashes for the publishable files; ignored Python bytecode caches are excluded. |

The original baseline repository was based on commit `fe30cc5f3c6bd2f20be3e2bf116b758b0e8c6314` of `ohgiracho/mpds-paper`. The supplementary output bundle contains **271 complete canonical runs**: Core10 repeats 101, SAIR/SES component controls 60, corpus-size sensitivity 48, lost-in-the-middle position control 36, targeted prompt reformulation 9, exploratory scope-extension runs 11, and external-diversity breadth test 6. An additional **five complete PBA diagnostic runs** are a separate laboratory case study, not five independent benchmark cases.

The `revision/outputs/*/run_manifest_public.json` files retain the run settings, source-file hashes, execution summaries, and both source/public output hashes. Their `full_output.txt` and `final.txt` are public copies with local filesystem paths and project identifiers removed. Use the public hashes when checking files in this repository; source hashes identify the original local artifacts and may differ because of redaction.

## Scope and limitations

- The original IHQ rubric and scores remain in `data/IHQ rubric/`. Additional scientific/practical validity and evidence-support materials are separate under `revision/evaluation/` and `revision/results/`; they do not retroactively replace the original IHQ definition.
- The `Human_Expert` worksheet contains anonymized ratings from two experts on 70 run-2 outputs. Public aggregate summaries are in `revision/analysis/human_expert_2rater_public_v1/`. Inter-rater agreement was low, and masking of the answer text was imperfect; see `analysis_brief.md` before interpreting the expert results. Original filled score sheets and the administrative blind key are not included.
- The five PBA outputs and their rank coding are in `revision/outputs/pba_failure_diagnostic/` and `revision/analysis/`. They test reproducibility of broad diagnostic categories, not causal validity or laboratory reproducibility; two outputs showed substantial scope drift. The `PBA_Followup` worksheet summarizes the reported ethanol-washing comparison (one versus two sequential 300 mL washes, three independent syntheses per condition); raw SEM/XRD instrument files are not included in this public repository.
- The release supports inspection of saved results and analysis. Full generation cannot be reproduced from this repository alone because copyrighted/full-text evidence pools and OpenAlex plaintext abstract snapshots are intentionally omitted. Public-safe retrieval and block metadata remain available.
- Failed/interrupted attempts, raw API request/response logs, credentials, local Google project identifiers, blind keys, internal working notes, and external publisher PDFs are excluded.
- The manuscript and Supporting Information documents are not included in this repository.

No API key is required to inspect the saved outputs and score tables. Generating new results requires separately configured model access and the excluded evidence snapshots.
