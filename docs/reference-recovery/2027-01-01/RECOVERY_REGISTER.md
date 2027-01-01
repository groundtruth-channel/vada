# VADA Reference Recovery Register — 2027-01-01

## Purpose and preservation rule

This register records recovery attempts against the user's publicly shared Google Drive folder. GitHub remains the continuity reference for ChatGPT's VADA work. The original Drive files are not edited, renamed, replaced, or reclassified by this recovery. Recovered Markdown files in this directory are **derived text extractions**, not substitutes for the source-native DOCX, Google Docs, or Markdown originals.

## Public folder

- Folder: https://drive.google.com/drive/folders/17tfSDsPkq_MRvTDaojFlcAUoNIoI-8Qm
- Folder title: مرجع
- Verified by Firecrawl on 2027-01-01: HTTP 200; public file listing visible.
- TinyFish browser run: https://agent.tinyfish.ai/runs/2e41c18e-730d-47c9-bb78-eabf3a45ad2d
- TinyFish result: all ten listed items were located; several were only partially inspected through visible preview/screenshot. The download/export URLs below were recovered.

## Full text extractions archived in this repository

| Source | Retrieval result | GitHub archival copy |
|---|---|---|
| `V5.10-B_V4_COMPLETE_TRACE` | Firecrawl returned 89,018 characters of Markdown text from the public download URL. | [Recovered extraction](V5.10-B_V4_COMPLETE_TRACE.recovered.md) |
| `vada.docx` — V4.6 | Firecrawl returned 37,394 characters of text from the public download URL. This is a derived text extraction, not the original DOCX binary. | [Recovered extraction](V4.6_vada_docx.recovered.md) |
| `VADA_APPENDIX_B_GEMINI_REVIEW_REFERENCE_GUIDE.docx` | Firecrawl returned 5,015 characters of text from the public download URL. This is a derived text extraction, not the original DOCX binary. | [Recovered extraction](VADA_APPENDIX_B_GEMINI_REVIEW_REFERENCE_GUIDE.recovered.md) |

## Located, but not yet fully recovered as complete text

| Source | Public URL / ID | What was actually obtained |
|---|---|---|
| `V5.10-B_V5_FINAL_CONSOLIDATED_R1` | https://docs.google.com/document/d/1F9L4f7LSgYHT564PbADm3WZhfhJTLL6rbo6O7Lot6ww/export?format=docx | TinyFish saw only the first visible preview page. Firecrawl could not fetch the Google Docs export endpoint. A separate extracted PDF named `Document sans titre.pdf` is already present in the ChatGPT Library, but is not the original R1. |
| `V5.10-B` | https://docs.google.com/document/d/1h182J3yiD-pxzW347PW97CILmGwqklslxaQMgC7QN50/export?format=docx | TinyFish saw only the first visible preview page; complete text not yet recovered. |
| `V5.10-B_V2_CORRECTED` | https://docs.google.com/document/d/1Z1xnuy5w-RNlkl6g2sbnzOlZWhpuokgET1XGM6oRlvE/export?format=docx | TinyFish saw only the first visible preview page; complete text not yet recovered. |
| `V5.10-B_V3_SOURCE_AUDITED` | https://docs.google.com/document/d/1UD6wfX5cW77zDZrW_WbSOrQwQ1FU6cEuXvy1YkjLtl0/export?format=docx | Document was located, but no readable text appeared in the preview. This does not prove the document is empty. |
| `VADA_MASTER_CONTINUITY_REGISTER_V1` | https://docs.google.com/document/d/1T3SWOa6a3NKgPvDzpZ8fM1v1pIp9yH6R1lyhpF5H_8k/export?format=docx | TinyFish saw only the first visible preview page. The visible page identifies V1.0 dated 2026-12-31 and says it is a compiled register based on available conversation data, not a replacement for R1 or V4.6. |
| `Document sans titre` | https://docs.google.com/document/d/1VSguA_cNZfx3w0OJjIBGMF3bkxrmbw2KB-N7p2JTzLs/export?format=docx | TinyFish saw only the first visible preview page; the document describes extracted R1 trace matrices. |
| `مراجعة شاملة لمسألة OPEN-01` | https://docs.google.com/document/d/15LIsC7DdjgPM4N0r3NjQI6Df5svVIM4dWnavTiwNibY/export?format=docx | TinyFish saw only the first visible preview page; complete text not yet recovered. |

## Current integrity boundaries

- The three archived files above are explicitly derived text extractions. They are not source-native original files.
- The existence of a public export URL does not prove that the full content has been fetched or verified.
- The existing Library PDF `Document sans titre.pdf` is an extraction/compilation and must not be represented as the original R1.
- No original V4.6 or R1 content was edited or replaced.
- No decision was made about OPEN-01..OPEN-04, REQ-05-05, AP-PRO, or TST-26.
- Execution status remains **0 implemented / 0 passed / 0 failed**.
- All OPEN items and the TST-26 descriptive gap remain open; this recovery work does not close them.

## Next recovery route

Continue retrieving the remaining public Google Docs through the live browser/Google Docs export path and, where available, use the source-native download. Only archive a complete extraction after checking its full length and contents. Keep every recovered item in a new file under this dated directory; never overwrite the source originals.
