# Repository Audit Notes

This page records issues found while aligning the repository with the supplied final manuscript and checking source links. It is intended for author review before public upload.

## Corrected in the repository

1. Replaced the broken README links to `Organization.pdf`, `ROADMAP/README.md`, and `datasets/datasets_benchmarks.md` with pages and figures that exist in this repository.
2. Expanded the README taxonomy from seven to the eight task categories in the final manuscript.
3. Replaced Google Scholar search-result links in the dataset list with direct publisher, arXiv, or project links where identified; omitted search pages as sources.
4. Added explicit resource types so that systems, training resources, benchmarks, and QA-adjacent datasets are not all presented as standalone QA datasets.
5. Used **Box-QAymo**, the spelling in the linked paper title, where the manuscript table says “Box-Qaymo.”
6. Used the CoRL proceedings year (2025) for DriveVLM in the repository and flagged the conflict with the 2024 year printed in Table 3.
7. Added pages for the eight QA task categories, the model roadmap, the four benchmark comparisons, and the challenges/future directions.

## Items to confirm before uploading

- **DriveVLM year:** Table 3 says 2024 / CoRL, while the bibliography cites the CoRL paper as a 2025 PMLR proceedings paper. The repository uses 2025 and records the discrepancy; please decide whether the manuscript table should also be corrected.
- **Workshop venue labels:** Table 3 labels NuScenes-MQA and VLAAD as WACV, while their official proceedings sources place them in the WACV workshops. The repository gives the workshop venue; consider aligning the manuscript table.
- **DriveXQA workshop status:** The paper is linked to its arXiv version and labeled as presented at the DriveX workshop at CVPR 2026. The workshop materials describe the program as non-archival; confirm whether the manuscript should use that exact status wording.
- **Paper PDF hosting:** The source repository already contains the full review PDF. Confirm that the final manuscript version and all author affiliations/metadata may be publicly hosted in the GitHub repository.
- **Dataset and project terms:** The repository links to third-party paper, code, and dataset pages; check each linked resource’s license and access terms before redistributing any third-party data. This package links out and does not bundle those datasets.
- **Submission status:** The package does not contain a verified public GitHub URL or an online repository identifier. Add one only after the repository has actually been created and published.

## Link and file checks

The Markdown links and local image/PDF paths were checked against the packaged tree. Paper and project links were preferred from conference proceedings, publisher pages, ACL Anthology, arXiv, or the project maintainers’ pages. A link indicates the source page, not a guarantee that the linked dataset is unrestricted or downloadable.
