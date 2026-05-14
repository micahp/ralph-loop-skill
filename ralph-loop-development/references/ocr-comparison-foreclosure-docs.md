# Real-World OCR Comparison — Foreclosure Documents (May 2026)

Source: Hays County, TX "Notice of Substitute Trustee's Sale" — typed legal forms on scanned PDFs.

## Test Setup

- **Machine:** CPU-only (no GPU), 96GB disk, Python 3.11
- **Test page:** Page 1, May 2026 Batch 1 (1692×2200px at 200 DPI, 169KB PNG)
- **Content:** Typed legal text with handwritten filing stamp (date, time, signature)

## Results

| Metric | pytesseract 5.3.4 | marker-pdf 1.10.2 |
|--------|-------------------|-------------------|
| **Install size** | ~100MB | ~5GB (PyTorch + surya-ocr + transformers) |
| **Time to install** | <30s | ~10 min (pip) + 2.5GB model download |
| **Time per page** | **1.4 seconds** | **75 minutes (4,530s)** |
| **Speed ratio** | 1× | **3,200× slower** |
| **Typed text quality** | Excellent | Excellent (near-identical) |
| **Handwritten text** | "1.56 o'clock EM" | "1:56 o'clock PM." |
| **OCR artifacts** | PM→EM, digits merge (92026) | Same digit merge issue (FEB1 9 2026) |

## Verdict

**pytesseract is the only practical choice for typed documents on CPU.** marker-pdf's quality difference is marginal (better on "PM" vs "EM") but the speed penalty makes it unusable for batch processing. At 75 min/page, processing Hays County's 16 PDFs (~80 pages) would take ~100 hours vs. ~2 minutes with pytesseract.

marker-pdf should only be considered when documents are predominantly handwritten — and even then, only if GPU acceleration is available.

## Document Format Notes

These foreclosure documents use at least 3-4 different servicer templates:
1. **Vylla Solutions format** — "WHEREAS" clauses, "Commonly known as" for address
2. **Prestige Default Services format** — Labeled fields: "Property Address:", "Trustor(s):", "Instrument to be Foreclosed"
3. **Other formats** — Varied layouts with different field labels and paragraph structures

A single regex pattern set won't cover all formats. The extractor needs to try multiple patterns per field in priority order.

## Extractor Pattern Coverage — Lessons from 50-Property Batch

When extracting fields from mixed-template OCR output, expect partial coverage and iterate systematically:

### Borrower Name Extraction Patterns (in priority order)
1. **WHEREAS, on DATE, NAME, marital status** — most common, handles OCR date mangling (e.g., "July 11,2019")
2. **Grantor(s): NAME** — handles `Grantor'(s)`, `Grantor (s):`, OCR artifacts
3. **NAME + marital status + grantor (reversed)** — "DENNIS ONGKIKO AN UNMARRIED MAN, grantor(s)"
4. **Trustor(s): NAME** — less common but distinct format
5. **Borrower(s): NAME** — rare, some servicers use this
6. **Grantor/Borrower, executed** — combined format
7. **executed by NAME** — with or without marital status suffix
8. **NAME, AN UNMARRIED MAN/WOMAN, grantor** — "AN" prefix variant

**Real-world recovery:** Starting with 4 patterns → 15/50 named. After adding patterns 5-8 + marital status variants (HUSBAND AND WIFE, A SINGLE MAN/WOMAN, MARRIED TO EACH OTHER) → 28/50 named. Remaining 22: OCR too garbled or LLC/entity borrowers.

### Address Extraction Anti-Patterns
- **Sale location contamination:** "712 South Stagecoach Trail" appears in NOW THEREFORE clause and gets picked up instead of the property address. Fix: extract sale_location first, then exclude it from address candidates.
- **Clerk office address:** "921 Bunton Reserve Blvd" is where documents get filed, not the property. Blacklist known non-property addresses.
- **Out-of-county addresses:** Lender/servicer addresses ("16801 Addison Road", Dallas area) appear on some documents. These are valid data but not the property address — check if city is in Hays County cities list.
- **TX vs TEXAS:** Some documents use "TX", others "TEXAS". All regexes should accept both.
- **OCR bracket artifacts:** "14] REDCLIFF PATH" — OCR adds `]` to street numbers. Strip brackets before matching.
