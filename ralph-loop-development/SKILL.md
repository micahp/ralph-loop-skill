---
name: ralph-loop-development
description: "Ralph Loop development workflow: Requirements → TODO → Implementation with subagents. Use for ALL feature development."
version: 1.0.0
author: Micah Peoples (@geoppls)
metadata:
  hermes:
    tags: [ralph-loop, development-workflow, ralphing, greenfield, feature-dev]
---

# Ralph Loop Development Workflow

Inspired by Geoffrey Huntley's Ralph technique — this is the PRIMARY way we build software.

## The Three-Phase Loop

```
REQUIREMENTS → TODO → IMPLEMENTATION → (repeat)
     ↑                                      │
     └──────────── INCREMENTAL LOOP ─────────┘
```

---

## Phase 1: Requirements / Planning

**Goal:** Create an exhaustive PRD so no questions need to be asked during development.

**Process:**
- Have a long, detailed conversation with Micah about the feature
- Clarify every ambiguity — edge cases, UI states, error handling, data flow, auth, permissions
- Write the PRD to `docs/prd/<feature-name>.md` (or repo-appropriate path)
- The PRD must be self-contained — a new developer (or subagent) should be able to implement from it without asking questions
- Include: user stories, acceptance criteria, technical constraints, API contracts, data models, error states, success metrics

**Exit condition:** Micah approves the PRD. No holes remain.

### Domain Analysis (Phase 1 mandatory step)

Before writing the PRD, perform a domain analysis that uncovers the core insight driving user behavior. Micah wants this every time — it's the few-shot pattern for all analysis and feature work.

**The "gap between two numbers" pattern:**
1. Look for two data sources that seem separate but whose **intersection/ratio/delta** reveals the actual insight.
2. Don't just present data — identify the tension, the question the data answers, the number people are actually trying to derive.
3. Present the composite insight explicitly: "X tells you A. Y tells you B. The gap between them is the entire reason someone cares."

**UX analysis:**
1. Predict use cases and personas — who uses this, what's their "job to be done"?
2. Act as a UX expert — map the user experience, find gaps between what the app currently shows and what users actually need.
3. Rank implementation priorities by effort × impact.

**Example:** Foreclosure notice = what bank is owed. CAD data = what property is worth. LTV ratio (the gap) = the entire reason an investor looks at foreclosure listings. Without identifying this, you'd build a data display with no signal.

The UX analysis should be saved to `docs/ux-analysis.md` alongside the PRD. Domain data analysis (what sources exist, how they compose) goes to `docs/data-sources-analysis.md`.

**Public data scraping:** See `references/public-data-scraping-pattern.md` for the exploration sequence for government property data sites (CAD, tax assessor, clerk records).

---

## Phase 2: TODO / Planning

**Goal:** Study existing code and create a prioritized implementation plan.

**Process:**
1. Study the existing codebase — architecture, patterns, conventions, existing tests
2. Load the PRD
3. Create `@fix_plan.md` (or appropriate plan file) — a prioritized, bite-sized task list
4. Each task = ONE thing (Ralph principle: one item per loop)
5. Tasks are ordered by dependency and priority
6. Include files to touch, tests to write, and verification steps

**Key rules:**
- Search codebase before assuming something doesn't exist (use subagents)
- Follow existing patterns and conventions
- Plan file is living — update it as we go

**Exit condition:** Plan covers the full PRD, ordered correctly.

---

## Phase 3: Implementation

**Goal:** Execute the plan without context window bloat.

**Process:**
- Work through the plan ONE ITEM AT A TIME
- Use `delegate_task` with subagents for:
  - Codebase searching/studying
  - Individual file implementations
  - Running tests
- Primary context window acts as SCHEDULER — delegates work, reviews results
- Only 1 subagent for build/test at a time (backpressure)
- Unlimited subagents for search/write operations

**Cycle per task:**
```
Implement → Test → Review output → Fix if needed → Mark complete in plan → Next item
```

**Key rules:**
- Never max out the context window — delegate expensive work
- Backpressure: every change must pass tests before moving on
- **Commit early and often** — after every meaningful increment that passes tests. Push immediately. Micah expects this. Do not batch commits or wait until the end of a phase. Small, frequent commits with descriptive messages.
- Update the plan file as tasks are completed
- If stuck/wrong direction → pause, reassess, possibly regenerate plan
- **ALWAYS work in a new branch** — never commit to main directly
- **Final delivery = Pull Request** — when all plan items are complete, open a PR with full summary of changes

**Exit condition:** All plan items complete, full test suite passes, PRD fulfilled, PR opened.

---

## Composition with Kanban ("Ware")

When the user has a Kanban board for company-level project tracking:

- **Kanban = company-level OS** — tracks all apps/initiatives across the whole company ("Ware"). Tasks are assigned to specialist profiles (backend-eng, researcher, etc.).
- **Ralph Loop = execution engine** — runs INSIDE each kanban worker. When a worker picks up a task, they use the Ralph Loop internally: REQUIREMENTS → TODO → IMPLEMENTATION.
- **Separate altitudes, clean composition** — Kanban tracks WHAT to build across the company. Ralph Loop is HOW each worker builds it. They don't compete — the kanban dispatches, workers Ralph-loop.
- The user may refer to the Kanban board as "Ware" — their highest-level project tracker. The Ralph Loop is never replaced by Kanban; it's the execution methodology inside each kanban task.

## Pitfalls

### Subagent timeout on compute-heavy tasks

Subagents time out at 600s. Any task involving heavy local computation — OCR (marker-pdf, pytesseract on multi-page PDFs), large model downloads (~5GB marker-pdf install), or batch processing of real files — will likely hit this limit.

**Symptoms:** Multiple `delegate_task` calls for OCR/extraction tasks timing out with "Subagent timed out after 600.0s." The subagent may partially complete (files exist, imports work) but tests don't pass.

**Rule:** When a task requires >60s of local computation (OCR on real PDFs, model installs, large file processing), do NOT delegate to a subagent. Execute it directly in the primary context using `terminal` or `execute_code`. Subagents are for code generation, file I/O, and search — not heavy CPU work.

**Fallback pattern that worked:**
1. Dispatch subagent to write tests + skeleton code
2. Subagent times out on the compute step
3. Run the compute step yourself: `terminal("python3 -m pytest tests/test_ocr.py -v")`  
4. Fix any failing tests directly, then commit

**Also:** Large installs (marker-pdf, PyTorch) should run in background processes: `terminal(command=..., background=True)`. They will complete eventually — poll them later with `process(action='poll')`.

**Reference:** `references/ocr-comparison-foreclosure-docs.md` — real-world OCR speed/quality data from the Hays County foreclosure pipeline. Load when making OCR vs model decisions for typed legal documents.

### PRD must cover infrastructure decisions

The user will flag gaps in the PRD if key implementation decisions aren't discussed. Examples that burned us:
- OCR mechanism: pytesseract vs marker-pdf vs cloud — user wanted a discussion of options before locking in
- Database choice: SQLite vs Postgres vs JSON files — user pivoted mid-PRD
- Frontend framework: React vs Jinja2 — user reversed direction after seeing the PRD

**Rule:** In Phase 1, when the PRD touches a technology choice that has meaningful tradeoffs (cost, speed, complexity, dependencies), surface the options explicitly in the PRD. Don't assume — ask or present a decision matrix. This saves the Phase 3 headache of rework.

### Lenient JSON over strict Pydantic for production pipelines

When a pipeline produces partial data (OCR misses some fields, extractors return None for required fields), strict Pydantic validation will reject the entire dataset. The pattern that saved us:
- Keep strict Pydantic models for the ideal case (tests, documentation)
- In the server/API layer, use raw `json.loads()` + dict access instead of `model_validate()`
- Add `_load_raw_listings()` and `_filter_listings_raw()` helpers that work with dicts
- Apply Pydantic validation only at the boundaries (when you need guarantees), not in the serving path

### Filename/path mismatch in pipeline stage handoffs

When one pipeline stage saves files and another stage reads them, verify the exact filenames match. In our case, the scraper saved `hays_county_urls.json` but the pipeline looked for `hays_urls.json`. A single bytecache issue masked this for several attempts.

**Debugging:** When a "file not found" error makes no sense, print the resolved absolute path and verify with `ls`/`exists()` at each layer. Don't trust relative paths across module boundaries.

### OCR field extraction: measure before fixing, fix by pattern category

When regex-based field extraction fails for a subset of documents, don't tweak individual regexes blindly. Follow this systematic debugging sequence:

1. **Measure the failure rate.** Run extraction on all raw texts, categorize: which fields fail, what % of total.
2. **Inspect raw OCR for failures.** For each failing property, print the raw OCR text and search for patterns you EXPECT to match (e.g., `Grantor(s):`, `executed by`, `Property Address:`).
3. **Map failures to missing patterns.** Group failures by what pattern IS in the text but isn't matched. Examples: "OCR has `Grantor(s):` but regex only matches `Trustor(s):`", "OCR has `TX` but regex expects `TEXAS`", "OCR has `A SINGLE MAN` but regex expects `an unmarried man`".
4. **Fix one pattern category at a time, re-measure.** After each pattern addition, re-run extraction on ALL properties and report: before N good, after M good (+K recovered). This prevents regression and gives clear progress.
5. **Filter false positives in `_clean_name`.** When broadening patterns, bad matches increase (marital status captured as name, "with" prefix, OCR fragments). Add filters to the normalization/cleaning function, not the extraction patterns — keep patterns broad, let cleanup reject garbage.

**This approach recovered 13 borrower names (15→28/50) and 7 addresses (35→42/50) from the Hays County extractor.** The key insight: fix the pattern, measure globally, then clean up.

**Reference:** `references/legal-document-extraction-patterns.md` — taxonomy of 6 pattern categories (Labeled Entity, Reversed Entity, Action-Based, Preposition-Based, Clause-Based, Context-Proximity), marital status vocabulary, clean-name post-processing rules, OCR artifact handling, and the measurement/iteration pattern. Load this when debugging regex extraction failures in legal documents.

**When regex hits a hard ceiling:** See `references/llm-extraction-legal-docs.md` — Gemma 4 E2B (2B params, ~3.1GB GGUF) can handle OCR-robust extraction via Ollama/local LLM. Use as fallback for the 20-30% of documents regex can't cover.

### Sale location contaminates address extraction in legal documents

In foreclosure notices, the "NOW, THEREFORE" clause contains the auction/sale location (e.g., "712 South Stagecoach Trail, San Marcos, TX"). This often appears BEFORE the property address in the OCR text. If the address extractor uses a greedy fallback (first street pattern match), it will pick up the auction location instead of the property.

**Fix pattern:**
1. Extract the sale location FIRST (using the dedicated `_extract_sale_location` function).
2. In the address extractor's fallback, find ALL street-address candidates, not just the first.
3. Exclude any candidate whose text appears in the sale location.
4. Blacklist known non-property addresses (clerk office: "921 Bunton Reserve Blvd", etc.).
5. Prefer candidates with city/state/ZIP context nearby.

- **This overrides general-purpose approaches** — always use this loop for feature development
- **PRD quality determines everything** — if the PRD has holes, the implementation will drift
- **Watch the loop** — Micah reviews at phase boundaries; subagent output in implementation
- **Disposable plans** — if the plan goes off the rails, delete it and regenerate from PRD + codebase study
- **Ralph mindset**: eventual consistency, tune the prompts not blame the tools, engineer the failure domains
