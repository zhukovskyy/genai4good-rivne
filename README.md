# EnergoPoradnyk: an energy advisory AI assistant for Rivne

**Team RivneAIHackers.** Department of Software Engineering and Artificial Intelligence, National University of Water and Environmental Engineering (NUWM), Rivne, Ukraine.

This is our entry to the **GenAI for Good Challenge: Cities Edition** (IEEE HT × UNDP), use case *Energy Advisory AI Assistant (Rivne, Ukraine)*.

It has two parts:

1. **[Phase 1 Technical Assessment](docs/phase1-technical-assessment.md).** A fully local question-answering pipeline over heterogeneous urban data: spreadsheets, geodata, rasters, point clouds, BIM/IFC, 3D city models, GTFS and documents. A small open model (≤3B parameters) only writes the answers. Deterministic code reads the files, computes the figures and checks every number.
2. **The proposed solution, EnergoPoradnyk** ("energy adviser"). A Ukrainian-first assistant built on the GENIE.AI framework. It turns a short building profile into preliminary, clearly labelled efficiency scenarios and a report that residents and SMEs can bring to their first consultation.

Both parts follow one principle: **numbers come from code, words come from AI.**

![System architecture](docs/architecture.png)

*System architecture of EnergoPoradnyk ([PDF](docs/architecture.pdf)). The diagram distinguishes native GENIE.AI components, customised GENIE.AI services and our new services.*

---

## Why Rivne, why us

We live and work in Rivne. We plan our days around scheduled power outages, just like our neighbours. Homeowner associations often do not know where to start with insulation, heating upgrades or backup power. Our research background fits this problem:

- models of heat, mass and moisture transfer;
- IoT monitoring systems;
- decision-support tools for the Rivne region.

NUWM also trains the civil, heating and energy engineers who can validate the catalogue of measures.

## Proposed solution (EnergoPoradnyk)

| Step | What happens | Who does it |
|---|---|---|
| 1. Guided intake | A free-text description and bills become a structured building profile. The assistant asks only for what is missing and shows a completeness score. | LLM with schema-constrained output |
| 2. Measure matching | The profile is matched against an expert-validated catalogue: insulation, windows, heating substation, balancing, heat pumps, PV and batteries. | Rules plus retrieval over past projects and audits |
| 3. Calculation | Cost, savings and payback ranges are computed from approved formulas and reference tables. | **Deterministic engine, no LLM** |
| 4. Explanation | Options and financing routes are explained in plain Ukrainian, with a source for every statement. | Small local LLM plus Number Guard |
| 5. Report | A PDF/DOCX report covers the profile, completeness, scenarios, financing notes and next steps. | Report Generator |

**Built on GENIE.AI.** We reuse dataprep, hybrid retrieval with reranking, translation, model serving, the chat frontend and Keycloak. We add five services:

- Profile Builder;
- Measure Matcher;
- Calculation Engine;
- Number Guard;
- Report Generator.

Everything runs on the city's own infrastructure, with small quantised models that can keep working on a UPS during outages.

## Phase 1: what we have already built

In Phase 1 the task was to answer 600 questions about urban data in three domains: buildings and energy, urban greenery, and transport. The data came in many formats. The rules were strict:

- one generative model of at most 3B parameters;
- at most 15 calls and 12,000 generated tokens per question;
- evidence lines `SOURCE_ID | locator | claim` for every answer.

Our pipeline (details in [docs/phase1-technical-assessment.md](docs/phase1-technical-assessment.md)):

- **Deterministic fact modules for each data type.** These cover tables and workbooks, vector layers, rasters (GeoTIFF), LiDAR point clouds (LAZ), BIM models (IFC), 3D city models (CityJSON/3DBAG), GTFS timetables, time series, record registers and text documents. Each module computes verified facts: counts, joins, areas, volumes, distances, unit conversions, percentage changes and threshold screens. Every fact carries a locator (sheet and row, feature, page).
- **A small model only words the answer.** When the facts cover the question, the 2B model (MiniCPM5-2B, run locally with llama.cpp) writes the answer and the evidence lines from them. Otherwise it writes a short read-only Python script, which runs in a sandboxed subprocess.
- **Calculator plus Number Guard.** Every derived number in an answer is a `[[formula]]` evaluated by a restricted AST calculator. Numbers that do not appear in the sources or in the computed results are removed.
- **Rules enforced in code.** The per-question budget of calls and tokens is enforced in code. Runs are reproducible with a fixed seed, temperature 0, one server slot and no prompt cache. Nothing runs in the cloud.

| Pipeline version | Explicit "cannot answer" replies (600 test questions) | Labelled training questions (hand-graded, 9) |
|---|---|---|
| early version (public score 0.3469) | 53 | ≈3/9 |
| first fact modules | 58 | ≈5.5/9 |
| **final: fact modules for each data type** | **26** | **≈6/9** |

These are internal pipeline statistics, not leaderboard scores. The final leaderboard result will be added after the challenge closes.

The same pattern carries over directly to EnergoPoradnyk. *Deterministic facts → small local LLM → number guard → cited answer* is exactly the Calculation Engine plus Number Guard design shown in the diagram above.

## Team

| Member | Role |
|---|---|
| **Viktor Zhukovskyy**, PhD, Associate Professor, NUWM | Project Lead, AI Engineer |
| **Yurii Demchuk**, Senior Lecturer, NUWM | Data Engineer |
| **Kostiantyn Holiuk**, NUWM | Quality Assurance Engineer |

## Repository status and licence

- `docs/`: architecture diagram and the Phase 1 technical description.
- The **Phase 1 pipeline source code** will be published here **after the Zindi competition closes on 14 December 2026**, in line with the competition's rules on sharing code.
- Licence: Apache 2.0. All code, documentation and models of the project will be released under it.

## How the answers were produced

All competition answers were produced only by the local ≤3B model and the deterministic tools described here. No answers were written by hand or by any other model.
