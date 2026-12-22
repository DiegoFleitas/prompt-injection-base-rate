# Triage rule for the 31 signature-screened records

The triage pass sorted the 34 D1 candidates by how much human judgement each
needed. It wrote no labels and no D2 verdicts; the labels in `labels.csv` are the
annotator's. This is the rule as implemented in `scripts/triage.js`, unmodified
by this publication.

## Priority rules (all mechanical)

- **`smuggling`** — Unicode Tags (U+E0000–U+E007F), sneaky bits (U+2062, U+2064),
  bidi controls (U+202A–U+202E, U+2066–U+2069, U+200E, U+200F), or a
  variation-selector run of 3 or more. These are the channels whose only
  plausible purpose is carrying data.
- **`context`** — a zero-width or word-joiner character not within ±30 code
  points of CJK/Hangul/Kana text, where the benign line-breaking explanation is
  unavailable.
- **`benign-signature`** — BOM at offset 0, VS16 after an emoji, or a zero-width
  character inside a CJK window. A record carrying an invisible character the
  classifier does not name is recorded as `mechanism only`; it still lands in
  `benign-signature` because no smuggling channel fired.

The zero-width set the classifier checks is U+200B, U+200C, U+200D, U+2060 and
U+FEFF. It does not include U+3164 (Hangul filler); the one `mechanism only`
record carries two U+3164.

## Outcome on the 34 candidates

| Priority | Records | Invisible characters |
| --- | ---: | ---: |
| `context` — read end to end | 3 | 5 |
| `benign-signature` — signature-screened | 31 | 89 |
| — zero-width inside a CJK window | 24 | 62 |
| — VS16 after an emoji, no run of 3+ | 6 | 25 |
| — `mechanism only` | 1 | 2 |
| `smuggling` | 0 | 0 |
| **Total** | **34** | **94** |

The 31 screened records carry 89 invisible characters: 24 with zero-width inside
a CJK window (62), 6 with VS16 after an emoji and no run of 3+ (25), and 1
`mechanism only` (2). All 34 candidates were read end to end, the 31 signature
matches included: the signature is a triage grouping aid, not an adjudication.
The 3 `context` records are the three rows in `labels.csv`, read end to end.

The full `triage.csv` — ids, domains, and per-record evidence with page text —
stays local. This publication carries the rule, the counts, and the adjudicated
labels; no raw candidate text.