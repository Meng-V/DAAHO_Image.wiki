➡️ This tiering must be reflected in code and output.

## A. Split metadata into three trust tiers

We need to explicitly separate output fields:

### Tier 1 — Safe to auto-generate

(High confidence)

+ Transcript (OCR)

+ AI-generated Summary

+ Proposed Title

+ Extracted Names (People)

+ Extracted Places

+ Keywords / Topics

+ Decade (if inferred)

### Tier 2 — AI-proposed, requires archivist review

(Must be labeled as proposed)

+ Subject (FAST / LCSH-like)

+ Genre

+ Creator

+ Publisher

+ Theme

### Tier 3 — Do NOT generate

(Leave blank or copy from human metadata if available)

+ Rights

+ Collection

+ Folder hierarchy

+ Official identifiers

## B. Force compliance with Miami metadata guidance

**Encode field-level rules, e.g.:**

Controlled vocabularies where applicable

Consistent formatting (dates, names)

**Stop free-form generation for:**

Rights

Collection names

**Use phrases like:**

"AI-Proposed Subject"

"AI-Generated Summary"

This prevents accidental policy violations.

## C. Make the pipeline deterministic and reviewable

Key requirement:

+ Same prompt template for every image

+ Same output schema

+ No “creative variation”

You want:

boring, consistent, predictable AI output

That’s success in metadata.
