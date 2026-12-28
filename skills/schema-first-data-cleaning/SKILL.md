---
name: schema-first-data-cleaning
description: Clean messy CSV, spreadsheet, or JSON tables by declaring the expected schema first, profiling every violation, and applying logged, reversible fixes instead of silently coercing values. Use when asked to clean, tidy, normalize, dedupe, or prepare data for analysis, import, or charting — triggers include "clean this data", "fix this spreadsheet", "why are these totals wrong", and "prepare this for import".
---

# Schema-First Data Cleaning

## Purpose

Most data-cleaning damage is silent: dates parsed in the wrong locale,
leading zeros stripped from IDs, "N/A" quietly becoming 0, duplicate rows
dropped without a count. The result looks tidy and is wrong.

This skill inverts the order. Declare what each column *should* be, profile
how the actual data violates that, and only then fix — with every change
logged, counted, and reversible. The original file is never the thing you
edit.

## When to Use

- Cleaning or normalizing a CSV, spreadsheet, or JSON table before analysis,
  import, or charting.
- Merging tables from different sources whose formats disagree.
- Investigating wrong totals, missing rows, or failed imports.
- Any request like "clean this data", "tidy this spreadsheet", "dedupe
  these rows", or "prepare this for import".

## When NOT to Use

- The data is already validated by a schema-enforcing pipeline — trust it
  and analyze instead of re-cleaning.
- The question is analytical ("what does this data say?"), not structural.
  Clean only what blocks the answer, and say so.
- Records must be preserved exactly as evidence (audit, legal, billing).
  Profile and report; do not transform.

## Workflow

### 1. Preserve the original

Copy the input untouched and work on the copy. Record the source: file name,
row count, column names, and encoding. Every later number is checked
against this baseline.

### 2. Declare the schema before touching values

For each column write down: expected type, allowed values or range, whether
nulls are allowed, uniqueness, and format (date order, decimal separator,
currency, ID pattern). Derive it from the user's goal and column meaning —
not from whatever the messiest rows happen to contain. If a column's meaning
is genuinely ambiguous (is `03/04/2026` March 4 or April 3?), ask once;
do not guess per row.

### 3. Profile against the schema

Count, per column: nulls and null-lookalikes (`""`, `N/A`, `-`, `null`),
type violations, out-of-range values, format variants, and duplicate keys.
Report the profile before fixing anything — the shape of the mess often
reveals the real problem (one export batch in a different locale, a shifted
column, a truncated file).

### 4. Fix in passes, one rule at a time

Apply transformations as named, ordered rules: trim whitespace, normalize
null-lookalikes, parse dates with the declared format, coerce numbers,
standardize categories, dedupe on the declared key. After each rule, log
how many cells or rows it changed. A rule that changes far more than the
profile predicted is a stop signal, not a success.

### 5. Quarantine, never silently drop

Rows or cells that cannot be fixed under the schema go to a quarantine list
with the reason, not into the bin. Dropping is a decision the user can see
and reverse; silent deletion is data loss with good formatting.

### 6. Validate the output against the schema

Re-run the profile on the cleaned table: zero unexplained violations, row
count reconciled (input = output + quarantined + duplicates removed),
totals for numeric columns compared before and after with differences
explained by named rules. If it does not reconcile, it is not clean yet.

### 7. Deliver with the change log

Hand over the cleaned table plus a short log: schema used, each rule and
its affected count, quarantined rows and why, and anything left ambiguous.
The user should be able to re-run or undo every step from the log alone.

## Guardrails

- Never edit the original file in place.
- Never coerce a value you cannot parse into 0, empty, or a default without
  logging it as quarantined.
- IDs, codes, and phone numbers are text, even when they look numeric —
  leading zeros are data.
- One date format and one decimal convention per column, declared up front;
  mixed formats are a finding to report, not to average away.
- Dedupe only on a declared key, and report how many rows were removed and
  whether the duplicates were identical or conflicting.
- Averages, totals, and counts quoted after cleaning must state whether
  quarantined rows were excluded.

## Examples

**Bad:** Load the CSV, let the tool infer types, drop rows with missing
values, and report "cleaned: 1,204 rows." IDs lost their leading zeros,
`N/A` prices became 0 and dragged the average down, and 37 dropped rows
were never mentioned.

**Good:** Declare `order_id` as text matching `^ORD-\d+$`, `price` as a
non-negative decimal with `.` separator, `ordered_at` as `YYYY-MM-DD`.
Profile finds 12 `N/A` prices, 3 dates in `DD/MM/YYYY`, and 5 duplicate
`order_id`s. Fix the dates by rule (3 cells), quarantine the 12 prices with
reasons, dedupe keeping the later row (5 removed, 2 conflicting — flagged).
Output reconciles: 1,241 in = 1,224 out + 12 quarantined + 5 duplicates.

## Quality Checklist

- [ ] Original preserved untouched; baseline row count recorded.
- [ ] Schema declared per column before any value was changed.
- [ ] Profile reported: nulls, violations, format variants, duplicate keys.
- [ ] Every fix is a named rule with an affected count.
- [ ] Unfixable rows quarantined with reasons, none silently dropped.
- [ ] Row count reconciles: input = output + quarantined + duplicates.
- [ ] IDs and codes kept as text; date and decimal conventions explicit.
- [ ] Change log delivered so the cleaning can be re-run or undone.
