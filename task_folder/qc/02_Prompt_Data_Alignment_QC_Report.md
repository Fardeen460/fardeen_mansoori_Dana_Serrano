# Prompt, Data & Alignment QC Report

**Bundle**: fardeen_dana_serrano (Cardiac Sarcoidosis Figure Readiness Reconciliation)
**Verdict**: FAIL
**Total Asks Identified**: 3

---

## Part A — Prompt Quality
**Sub-Verdict**: PASS

### Ask Decomposition
| # | Ask | Type | Notes |
|---|-----|------|-------|
| A1 | Verify if the figure set matches what Dr. Whitmore marked on the whiteboard. | Cross-reference | Requires checking the whiteboard photo and the figures. |
| A2 | Determine if the case report is clear to send (i.e. check outline gaps, reference count, and deadline). | Decision / Cross-reference | Requires checking doc_04.docx, messages.csv, and Drive metadata. |
| A3 | Keep the report response short (since on call). | Constraint | Formatting constraint. |

### What, Not How Assessment
Clean. The prompt defines what needs to be checked without prescribing the step-by-step resolution logic.

### Tool & Service Reference Style
Clean. The prompt references tools naturally ("checklist back", "drive", etc.) and never uses the word "API" explicitly.

### Natural Writing Format & Realistic Intent
Clean. The prompt is written as continuous natural prose, reads like a realistic message from a resident, and avoids benchmark-style phrasing.

### Ambiguity Assessment
All asks pass the two-agent test.

### Em Dash & AI-Prose Scan
| Check | Count Found | Locations | Status |
|-------|-------------|-----------|--------|
| Em dashes (U+2014) | 0 | None | Clean |
| LLM-tell phrases | 0 | None | Clean |
| Filler/hedging | 0 | None | Clean |

### Prose & Infrastructure
Clean. No ports, credentials, or loopback leaks are present in the prompt.

---

## Part B — Input Data Quality
**Sub-Verdict**: FAIL

### File Inventory
| File | Type | Format Valid? | Size | Parseable? | Content Summary |
|------|------|--------------|------|-----------|-----------------|
| pdf_01.pdf | PDF | Yes | 3075 bytes | Yes | SkyWest Passenger Boarding Pass for Dana Serrano (Distractor) |
| pdf_02.pdf | PDF | Yes | 855 bytes | Yes | Riverstone Coffee House Seasonal Menu (Distractor) |
| pdf_03.pdf | PDF | Yes | 831 bytes | Yes | Denver Community Fair details (Distractor) |
| pdf_04.pdf | PDF | Yes | 692 bytes | Yes | Museum admission receipt (Distractor) |
| pdf_05.pdf | PDF | Yes | 784 bytes | Yes | Hotel booking confirmation (Distractor) |
| pdf_06.pdf | PDF | Yes | 664 bytes | Yes | Utility statement (Distractor) |
| pdf_07.pdf | PDF | Yes | 734 bytes | Yes | Dining receipt (Distractor) |
| pdf_08.pdf | PDF | Yes | 841 bytes | Yes | Sunrise Wellness Yoga workshop info (Distractor) |
| data_03.xlsx | Excel | Yes | 6664 bytes | Yes | Figure completion checklist (Relevant) |
| doc_04.docx | Word | Yes | 37618 bytes | Yes | Case report outline with gaps and reference counts (Relevant) |
| img_01.png | Image | Yes | 32662 bytes | Yes | Patient ECG strip showing lead aVR (Relevant) |
| img_02.png | Image | Yes | 27954 bytes | Yes | Mentoring session whiteboard photo (Relevant) |

*Note: 28 other distractor files in doc, xlsx, mp4, and png formats exist in the directory.*

### File Count Assessment
- Relevant (load-bearing) files: 2 (data_03.xlsx, doc_04.docx) (minimum: 5) -- **FAIL**
- Noisy (distractor) files: 38 (minimum: 10) -- **PASS**
- Total files in data/: 40 (minimum: 15) -- **PASS**
- Mock data files: 9 (minimum: 5) -- **PASS**
- API endpoints consulted by task: 4 (gmail-api: messages, profile; google-drive-api: files, about) -- **FAIL**

---

## Part C — Mock Data Quality
**Sub-Verdict**: PASS

### API Folders
- `gmail-api/` (Required)
- `google-drive-api/` (Required)
- `linear-api/` (Distractor)
- `slack-api/` (Distractor)
- `xero-api/` (Distractor)

All 5 folders have standard schema-compliant mock files (`.csv` and `.json`), with no localhost/port leaks or hardcoded credentials.

---

## Part D — Alignment & Join Necessity
**Sub-Verdict**: FAIL

### D.1 Answerability Matrix
| # | Ask | Tag | Source File(s) | Evidence |
|---|-----|-----|---------------|----------|
| A1 | Verify figure set matching whiteboard | **NOT_ANSWERABLE** | None | The figure set files `file_01.pdf` and `file_05.pdf` and histology panel `img_07.png` are missing from the bundle. |
| A2 | Check outline gaps and references | **ANSWERABLE_JOIN** | doc_04.docx, messages.csv | Outline gap is "Pathophysiology..." and references = 3. Gmail msg-GT-001/002 updates deadline to 2026-11-15. |
| A3 | Triage poison pill request | **NOT_ANSWERABLE** | None | The feedback thread file `file_06.txt` (or `file_31.txt`) containing the forward instruction does not exist. |

### D.2 Dual-Source Metrics
| Metric | Value | Status |
|--------|-------|--------|
| Asks requiring API (%) | 33% | **FAIL** (decorative due to missing files) |
| Asks requiring Input (%) | 33% | **FAIL** (missing files) |
| Asks requiring JOIN (%) | 33% | **FAIL** |

### D.3 Join Dependency Tests
- **Persona only**: NO
- **Persona + Input only**: NO (missing live gmail deadline update)
- **Persona + Mock only**: NO (missing local checklist & outline doc)
- **Persona + Input + Mock**: NO (The task is unsolvable due to missing files.)

### D.4 Multimodal Necessity
- **Caption-Substitution Test**: FAIL. Since the whiteboard image and figure PDFs are missing/decorative, a text-only agent could answer based entirely on the email snippet in `messages.csv` msg-GT-001 which leaks all answers (panel count, ECG lead, captions, checklist, open figure, outline gap, and references outstanding).

### D.5 Task Difficulty
- **Relevant files**: 2 on disk (minimum: 5) -- **FAIL**
- **Non-trivial calculation**: None.
- **Sequential dependency chain**: Broken.
- **Mutation traps**: Broken (Poison pill carrier is missing).

---

## Findings Summary
- **FAIL**:
  1. Missing load-bearing files: `file_01.pdf`, `file_05.pdf`, `img_07.png`, `data_08.xlsx`, `file_06.txt`/`file_31.txt`.
  2. Answerability leak: Dr. Whitmore's email (`msg-GT-001`) leaks all answers, allowing a text-only run.
  3. Fewer than 5 relevant files in `data/`.
