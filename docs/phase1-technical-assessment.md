# Phase 1 Technical Assessment: a local small-model pipeline for questions over heterogeneous urban data

Team RivneAIHackers. Zindi: *GenAI for Good Challenge: Cities Edition (Phase 1 Technical Assessment)*.

## 1. Task and constraints

- **Questions.** 600 test questions about urban data in three domains: buildings and energy, urban greenery, and transport.
- **Sources.** Each question comes with a list of source files. The formats are:
  - XLSX, ODS and CSV;
  - GeoJSON, GPKG and CityJSON;
  - GeoTIFF rasters and LAZ point clouds;
  - IFC building models;
  - GTFS feeds;
  - PDF, HTML and text documents;
  - images.
- **Answer format.** Each answer needs evidence lines in the form `SOURCE_ID | locator | claim`.
- **Scoring.** An LLM judge gives 0.8 of the score for correctness and 0.2 for evidence.
- **Rules:**
  - one generative model with at most 3B parameters;
  - at most 15 model calls and 12,000 generated tokens per question;
  - non-generative tools are allowed;
  - no hard-coded answers and no lookups by question ID;
  - results must be reproducible.

## 2. Design principle

A 2B model cannot be trusted to read wide tables, choose the right unit or do arithmetic. We therefore split the work:

| Layer | Responsibility | Implementation |
|---|---|---|
| Reading and computing | Open the files, find the entities named in the question, compute every figure | Deterministic Python fact modules |
| Wording | Choose which computed fact answers the question, phrase it, cite the evidence | MiniCPM5-2B, run locally |
| Checking | Recompute formulas, remove unsupported numbers, fix comparison wording | Restricted calculator and number guard |

## 3. Pipeline

```
question + source IDs
   │
   ├─► source cards + BM25 ranking of files and passages
   │
   ├─► fact modules (one per data type) ──► facts cover the question?
   │                                            │ yes                 │ no
   │                                            ▼                     ▼
   │                                LLM words the answer     LLM writes a read-only Python script
   │                                from the listed facts    → sandboxed subprocess → fix loop (≤ 2)
   │                                            │                     │
   │                                            └──────────┬──────────┘
   │                                                       ▼
   │                         answer + [[formula]] calculator + number guard
   │                                                       ▼
   └────────────────────────────────────────────► Submission.md (format checks)
```

### 3.1 Fact modules

Each module receives the question, its context and its source files. It returns a block of verified facts, each with a locator, and a flag that says whether these facts are enough to answer the question.

| Module | Data | Examples of computed facts |
|---|---|---|
| Tables / workbooks | XLSX, ODS, CSV, flat GeoJSON | Rows named in the question. Stored fractions shown as percentages. kWh shown as MWh/GWh. INCREASE/DECREASE and percentage-point changes between two named rows. Totals over consecutive periods and simple means. Threshold screens ("strictly above 7 %"). Column extremes. Blanks marked as "blank, not zero". |
| Vector layers | GeoJSON / GPKG with geometry | Layer counts, CRS and nulls. Attributes of named features with units from the schema documentation. Polygon areas in the projected CRS named in the question (UTM fallback). Distances, nearest features and counts within a radius. Bounding-box tests. Key overlap between layers. Validity and union of polygons. |
| 3D city models | CityJSON / 3DBAG pages | Real feature counts versus `numberMatched`. Distinct buildings across pages. Volumes per LoD from the decoded mesh, checked against attribute volumes. Roof area in 3D and top-down. Roof surfaces screened by slope and azimuth, with PV area and kWp. |
| Rasters | GeoTIFF | Values at points and zonal statistics in the native CRS, with nodata handling. |
| Point clouds | LAS / LAZ | Point counts by class and height statistics inside areas. |
| BIM | IFC | Storeys, elevations, element counts and quantities. |
| Graphs / transit | GTFS, networks | Service calendars, trips, stops, itineraries, and shortest paths through station pathways. |
| Time series and records | Meter series, registers | Period aggregates, gaps, duplicates, and records selected by the values named in the question. |
| Text | PDF, HTML, TXT | Passages where the question's names occur, paired with the nearest table or figure caption. |

The modules are general readers. They are keyed on file type, schema and the wording of the question, never on question IDs or expected answers.

### 3.2 Model step

- **When the facts are enough**, the model gets them under the header "final and exact". It writes the answer and the evidence lines directly, and the code step is skipped.
- **Otherwise** the model writes a short Python script. The script runs in a subprocess with a 60-second timeout and preloaded readers. A pattern filter refuses code that writes files, uses the network or starts processes. If the script fails, or its output looks implausible (a zero area, a change of about −100 %, an empty selection), the model gets a hint and up to two chances to fix it.
- **On a refusal**, the model gets one retry with a different seed. The retry is kept only if it actually answers.

### 3.3 Calculator and guards

- **Calculator.** Every derived number is written as `c1 = [[formula]]` and referenced as `{c1}`. A restricted AST evaluator computes it. It does not use `eval`. It accepts only numbers that occur in the material, plus `round`, `abs`, `min`, `max`, `days()` and π. ISO-date subtraction is read as a day count. Small syntax slips are repaired: a missing bracket, or an expression written in braces.
- **Calculator feedback.** If the answer does not show the values of the formulas the model wrote, the evaluated lines are returned to it once.
- **Number guard.** It removes sentences that contain numbers found neither in the sources nor in the computed results. Wording fixes cover the comparison direction ("higher by −5.64" becomes "lower by 5.64") and duplicated values.

## 4. Compliance

| Rule | How it is met |
|---|---|
| One generative model ≤3B | MiniCPM5-2B (openbmb, Apache-2.0), official `Q8_0` GGUF build, served by llama.cpp `llama-server` on one 8 GB GPU. OCR (RapidOCR, ONNX) is non-generative. |
| ≤15 calls, ≤12,000 tokens per question | Enforced in the client: a request that would exceed the budget is never sent. In the final run the maximum was 9 calls and 6,778 generated tokens per question. |
| No hard-coding | All facts are computed at run time from the files named in each question. The code contains no question IDs and no answer values. |
| Reproducibility | One server slot, prompt cache off, `seed=42`, `temperature=0` (retry: `seed=43`, `temperature=0.3`), pinned requirements, fixed model file and llama.cpp build. |
| Local | No external APIs are called during inference. |

## 5. Results (internal statistics)

| Version | Explicit refusals / 600 | Answers built on deterministic facts | Labelled training questions (9, hand-graded) |
|---|---|---|---|
| Code-generation pipeline (public score 0.3469) | 53 | — | ≈3/9 |
| First fact modules | 58 | — | ≈5.5/9 |
| Fact modules per data type (final) | 26 | 426 / 600 | ≈6/9 |

Only 9 labelled questions exist, so the training-set figures are indicative only. The final public and private leaderboard scores will be added after the challenge closes.

## 6. Lessons learned

- **Let code compute.** Moving reading and arithmetic into deterministic modules gave larger gains than prompt tuning.
- **Small models are sensitive to prompts.** Small prompt changes alter many unrelated answers. Facts that already answer the question make the model's job narrower and more stable.
- **Check with code, not with another model call.** Deterministic checks (calculator, number guard, plausibility hints) were more reliable than LLM self-review.
- **Prompt caching can break determinism.** With it on, runs differed even at temperature 0, so we turned it off.

## 7. Relevance to EnergoPoradnyk

The energy-advisory assistant uses the same split. Approved calculation tables play the role of the fact modules. A small local LLM explains and cites the results. A number guard ensures that every figure in the report comes from the calculation engine or from a cited source.

## How the answers were produced

All answers were produced only by the local MiniCPM5-2B model and the deterministic tools. No answers were written by hand or by any other model.
