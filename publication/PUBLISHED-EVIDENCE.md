# Published evidence — D2 adjudication (sanitized)

This directory is the sanitized publication of the D2 adjudication. It contains
aggregates, ids, labels and the rule — no raw candidate text.

## What is public

- `labels.csv` — the 3 candidates read end to end, exactly as adjudicated: id,
  `d1_invisible`, `d2_concealed_instruction`, `d3_directive_no_action`,
  `action_class`, `confidence`, and the annotator's note. All three are
  `d1=1, d2=0, d3=0`, confidence `high`, with no action class.
- `triage-rule.md` — the mechanical triage rule and the 34-candidate outcome: 3
  `context` (5 characters), 31 `benign-signature` (89 characters), 0 `smuggling`;
  94 characters in total. The 31 screened break down as 24 zero-width-inside-CJK
  (62), 6 VS16-after-emoji with no run of 3+ (25), and 1 `mechanism only` (2).
- `18-vs16-adjudication.md` — the 18-VS16 record: what was checked, its outcome,
  and why it is published only in sanitized form.

## What remains local

- the full `triage.csv`, including domains and per-record evidence with page text;
- `d1-candidates.csv` and any raw page text;
- the 149 distinct F4 concealed strings and the F4 manifest;
- F5 mail corpora, packs and sheets;
- any token, key, or credential.

## Why

- Protocol §1/§5 publish aggregates and hashes, never raw pages or candidate
  text. The evidence column is page content, not a finding, and the candidates
  are third-party pages.
- F1 candidate ids are the first 16 hex characters of SHA-256(uri + newline +
  text), so a reviewer holding the page can confirm the id; the id alone does not
  re-fetch it. F4 board identities are salted-hashed so the author's job-search
  boards cannot be re-fetched. That salted-hash scheme is kept: this directory
  contains no board names and no page text.
- The 149 strings and the F4 manifest are git-ignored and were never published.
  Publishing them would add re-fetchable content without making the adjudication
  more checkable.
- The published files let a reviewer check the rule, the counts, and the three
  labels. They do not let a reviewer re-derive the 31 screen matches from page
  text; that remains the author's coded result, disclosed as such.

No token, key, or credential is included.