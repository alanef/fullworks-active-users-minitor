# Independent review: 1.2.1

- Reviewer: independent second-reader agent (general-purpose, read-only brief; given the range and the intent, not the author's conclusions), 2026-12-28
- Range: v1.2.0..b1cd25a
- Verdict: PASS
- Notes: first read FAIL at a11c1af (1.2.0 changelog and upgrade notice described the fixed flaws; dangling CHANGELOG.md pointer; no 1.2.1 readme entry); fixed in b1cd25a and re-read PASS. fputcsv arguments equal the old defaults, so CSV output is unchanged; works on PHP 7.4.
