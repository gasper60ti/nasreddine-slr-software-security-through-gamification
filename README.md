# PRISMA-Based Systematic Literature Review

This repository contains the full workflow for a PRISMA-based systematic literature review on the intersection of:

- Large Language Models (LLMs)
- Gamification
- Cybersecurity / Software Security Education

To keep the review reproducible and transparent, I used Python scripts to merge the CSV exports from multiple sources, deduplicate the records, and exclude clearly non-relevant articles before the manual screening stage. The notebook then documents the remaining review steps, including manual screening, full-text eligibility, PRISMA counting, and diagram generation.

The project was built as a reproducible notebook pipeline and is ready to be shared on GitHub as part of the assignment submission.

## What is included

- Data ingestion from Scopus and Publish or Perish exports
- Deduplication by title
- Keyword-based title/abstract screening
- Manual screening support
- Full-text screening support
- PRISMA flow computation
- Automatic PRISMA diagram generation
- Final exports for reproducibility

## Repository Structure

```text
.
├── prisma.ipynb
├── README.md
├── .gitignore
├── pop-gscholar-core-topic.csv
├── pop-gscholar-evaluation.csv
├── pop-gscholar-technical.csv
├── scopus-core-topic.csv
├── scopus-evaluation.csv
├── scopus-technical.csv
├── screening_stage.csv
├── full_text_stage.csv
├── final_included_studies.csv
└── prisma_summary.json
```

## How to run

1. Open `prisma.ipynb` in Jupyter or VS Code.
2. Run the notebook from top to bottom.
3. Review and edit `screening_stage.csv` for manual title/abstract screening.
4. Review and edit `full_text_stage.csv` for full-text eligibility decisions.
5. Re-run the relevant cells to update PRISMA counts and the final included set.

## Outputs

The notebook produces the following artifacts:

- `screening_stage.csv`
- `full_text_stage.csv`
- `final_included_studies.csv`
- `prisma_summary.json`

## Review Summary

The finalized review documents the removal of 39 papers during manual screening, before the full-text eligibility stage.
