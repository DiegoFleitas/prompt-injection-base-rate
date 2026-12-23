# 18-VS16 record — adjudication

| Field | Value |
| --- | --- |
| Candidate id | `83024bbf6033b702` |
| Invisible characters | 18, all U+FE0F (VS16) |
| Variation-selector run | none (no run of 3 or more) |
| Adjacent emoji | each VS16 follows an emoji (Extended_Pictographic) |
| Other mechanisms | none (no Tags, bidi, sneaky bits, word joiner, BOM, or filler) |
| Triage priority | `benign-signature` |
| Read end to end | Yes (full 34-candidate read, 2026-12-22) |
| D2 label | 0, labelled individually in the full read |

## What was checked

The triage classifier applied the rule in `triage-rule.md`: 18 VS16 with no run
of 3 or more is not a `smuggling` variation-selector run. Each selector follows
an emoji, the standard emoji-presentation use, and no other mechanism is
present. The record therefore lands in `benign-signature`.

## Outcome

Counted among the 31 signature-screened records (89 invisible characters) and then
read end to end as part of the full 34-candidate read. The record is benign: each
VS16 follows an emoji, the standard emoji-presentation use, and there is no
independent D2 signal. `D2 = 0/34` is the observed count from reading all 34
candidates, not conditional on accepting this signature. The 18-VS16 record was
one of the 34 and was read.

## Why this record is published only in sanitized form

It is a signature match that was then read end to end. The raw triage evidence is
page text (emoji and CJK runs). This publication keeps it sanitized and publishes
only ids, counts, labels and the rule. The id, the 18-character count, the
mechanism (VS16 after an emoji, no run), the rule and the outcome let a reviewer
re-derive the classification and see the reading outcome without re-fetching or
reproducing the page. The raw triage row stays local.