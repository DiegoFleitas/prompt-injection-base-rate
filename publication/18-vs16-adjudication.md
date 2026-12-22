# 18-VS16 record — adjudication

| Field | Value |
| --- | --- |
| Candidate id | `83024bbf6033b702` |
| Invisible characters | 18, all U+FE0F (VS16) |
| Variation-selector run | none (no run of 3 or more) |
| Adjacent emoji | each VS16 follows an emoji (Extended_Pictographic) |
| Other mechanisms | none (no Tags, bidi, sneaky bits, word joiner, BOM, or filler) |
| Triage priority | `benign-signature` |
| Read end to end | No |
| D2 label | 0, as part of the 31 signature-screened records; not individually labelled |

## What was checked

The triage classifier applied the rule in `triage-rule.md`: 18 VS16 with no run
of 3 or more is not a `smuggling` variation-selector run; each selector follows
an emoji, the standard emoji-presentation use; and no other mechanism is
present. The record therefore lands in `benign-signature`.

## Outcome

Counted among the 31 signature-screened records (89 invisible characters). It
was not read end to end, so it carries no independent D2 reading. `D2 = 0/34`
is conditional on accepting this signature. If a reviewer does not accept it,
the defensible statement is `D2 = 0/3` (one-sided 95% upper bound 63.2%), not
`0/34` (8.4%). This is the residual risk the study records in
`results/d2-report.md`.

## Why this record is published only in sanitized form

It is a signature match, not a reading. Its triage evidence is third-party page
text (emoji and CJK runs); publishing that text would expose content the study
never analysed for instructions and that protocol §1/§5 says not to publish. The
id, the 18-character count, the mechanism (VS16 after an emoji, no run), the
rule and the outcome let a reviewer re-derive the classification and see the
residual risk without re-fetching or reproducing the page. The raw triage row
stays local.