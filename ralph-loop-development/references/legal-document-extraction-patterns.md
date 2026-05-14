# Legal Document Extraction Pattern Taxonomy

Extracted from foreclosure notice field extraction (Hays County, TX).
These pattern categories apply to any typed legal/official document with
structured sections.

## Pattern Categories (ordered by reliability)

### Category 1: Labeled Entity — "Label(s): VALUE"
Most reliable. Look for field labels followed by values.
```
Grantor(s): BRETT SHIVELY AND LAUREN SHIVELY
Trustor(s): DOMINIC L. GONZALES AND CATHERINE E. GONZALES
Property Address: 115 ROUGH BARK ST, BUDA, TX 78610
```
**Regex strategy:** Match label (with OCR variants like `Grantor'(s)`, `Grantor (s)`)
then capture value until terminator (next label, double-newline, section header).
**OCR handling:** Accept `](`, `']`, `[` artifacts around parentheses.

### Category 2: Reversed Entity — "VALUE, descriptor, Label"
Value appears before the label, separated by a descriptor.
```
DENNIS ONGKIKO, AN UNMARRIED MAN, grantor(s)
Devin Alan Baize, unmarried man as Grantor(s)
```
**Regex strategy:** Match name pattern → match descriptor (marital status) → match label.
**OCR handling:** Accept truncated descriptors ("A SINGLE MAN" truncated to "A SING").

### Category 3: Action-Based — "action VERB by VALUE"
```
executed by THOMAS WAYNE ELAM AND AUDRIE MARIE ENO
Deed of Trust executed by Luis I. Saucedo Lopez and wife, Monica A. Sandoval
```
**Regex strategy:** Match action verb → optional "by" → capture name until
terminator (securing, provides, dated, \n).
**Variants:** "executed by" (most common), "conveyed by", "signed by".

### Category 4: Preposition-Based — "preposition VALUE as Label"
```
with Devin Alan Baize as Grantor(s)
with Luis I. Saucedo Lopez and wife, Monica A. Sandoval as Grantor(s)
```
**Regex strategy:** Match preposition → capture name → "as" → label.

### Category 5: Clause-Based — "CLAUSE_INTRO, on DATE, VALUE, descriptor"
```
WHEREAS, on July 11, 2019, TYREE MACKEY, A SINGLE MAN, as Grantor(s)
WHEREAS, on June 29, 2023, LEODANIS GOMEZ PENA AND ENIACINDY VIRIDIANA AMADOR, HUSBAND AND WIFE
```
**Regex strategy:** Match clause intro → date (flexible format) → capture name → descriptor.
**OCR handling:** Dates may have no space after comma ("July 11,2019"), may use
`/` or spaces as separators ("8/26/2016" or "FEB 1 9 2026").

### Category 6: Context-Proximity — find address-like patterns, prefer the right one
Used when multiple addresses appear in a document (sale location, clerk office,
property address, lender address).

**Strategy:**
1. Find ALL address candidates (number + street suffix pattern).
2. Extract the sale location separately (for exclusion).
3. Blacklist known non-property addresses (clerk office: "921 Bunton Reserve Blvd").
4. Score candidates by: has city+state+zip context nearby, NOT in sale location,
   NOT in blacklist, appears near "Property Address:" marker.
5. Return highest-scoring candidate.

## Marital Status Descriptor Vocabulary

Legal documents use varied marital status language. Match ALL of these:
```
an unmarried man / an unmarried woman
a married man / a married woman / a married couple
a single man / a single woman
A SINGLE MAN / A SINGLE WOMAN / A MARRIED MAN / A MARRIED WOMAN
HUSBAND AND WIFE / husband and wife / as husband and wife
AN UNMARRIED MAN / AN UNMARRIED WOMAN
MARRIED TO EACH OTHER
```

## Clean Name Post-Processing

After extraction, always run through a cleaning function that:
1. Rejects garbage: single conjunctions ("an", "with", "and", "or"), OCR fragments
   ("/Mortgagor:", "Recoder"), marital status captured as name.
2. Strips leading prepositions ("with ", "and ", "by ").
3. Strips trailing marital status descriptors (", an unmarried man", etc.).
4. Requires minimum length (>5 chars) to reject fragments.

**Apply cleaning at the normalization layer, not in extraction patterns.**
Keep patterns broad (catch everything), let cleaning reject garbage.

## Measurement & Iteration Pattern

When fixing extraction failures:
1. **Measure globally.** Run extraction on ALL documents, count: good / bad / recovered.
   Never test on just one document.
2. **Inspect failures.** For each failing doc, search the raw OCR for patterns
   that SHOULD have matched. Categorize by why they failed:
   - "Pattern X doesn't exist in code" (add it)
   - "Pattern exists but regex is too strict" (broaden it — e.g., TX vs TEXAS)
   - "OCR is too garbled" (can't fix with regex — needs re-OCR)
3. **Fix one category, re-measure.** Report: before N good, after M good (+K recovered).
4. **Filter false positives.** Broader patterns WILL capture garbage. Add filters
   to `_clean_name()` or equivalent, not back into extraction patterns.

## Common OCR Artifacts to Handle

| Artifact | Example | Fix |
|----------|---------|-----|
| Missing spaces | "July 11,2019" | Accept `\d{1,2}[,/]\d{1,2}[/,]\d{2,4}` |
| Bracket artifacts | "14] REDCLIFF" | Strip `[` `]` from street numbers |
| Truncated words | "A SING" for "A SINGLE MAN" | Accept partial matches, clean later |
| Periods in wrong places | "San Marcos. TX" | Accept `[.,\s]` between city and state |
| Apostrophe problems | "Grantor'(s)" | Accept `['(]` `[')]` around labels |
| Extra characters | ".,.as" for ", as" | Accept `[.,]+` between parts |
| ALL CAPS | Full document uppercase | Title-case after extraction |
