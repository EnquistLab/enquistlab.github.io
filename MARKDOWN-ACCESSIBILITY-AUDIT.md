# Markdown Accessibility Audit

An audit of markdown documentation, run on 2026-12-06. Read the executive summary for the verdict, the priorities section for what to do first, and the findings tables for detail.

## Metadata

What was audited, with what, and under which settings.

| Field | Value |
|---|---|
| Date | 2026-12-06 |
| Scope | 1 item |
| Skills run | markdown-scanner |
| Tooling | node v25.9.0, a11y-mcp-server 7.1.0 |
| Scan configuration | defaults, no config file found |
| Checks counted | 10 |

Audited:

- `_pages/research.md (post Phase A science corrections)`

## Executive summary

Pass. No critical or serious findings.

The headline numbers for this run.

| Measure | Value |
|---|---|
| Score | 92 out of 100 |
| Grade | A |
| Findings | 3 |
| Blocking (critical plus serious) | 0 |
| Verdict | Pass |

## Severity breakdown

Counts by severity, highest impact first.

| Severity | Count | What it means |
|---|---:|---|
| critical | 0 | Blocks a person from completing the task |
| serious | 0 | Major barrier with a difficult workaround |
| moderate | 1 | Real friction, workaround exists |
| minor | 2 | Noticeable but rarely blocking |

## Findings

3 findings, ordered by severity then by rule.

### Moderate (1)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `MD-HEADING-001` | 1.3.1 A | _pages/research.md:10 | No Markdown H1. | RESOLVED-NO-CHANGE: al-folio layout supplies H1 from front-matter title. |

### Minor (2)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `MD-PLAIN-001` | n/a | _pages/research.md:477 | Transplant sentence over 40 words. | DECLINED: pre-existing sentence outside Phase A scope; queued for the Phase B restructure. |
| `MD-PLAIN-002` | n/a | _pages/research.md:420 | SDMs allegedly unexpanded at first use. | FALSE POSITIVE: 'species distribution models (SDMs)' is expanded at line 173, before this use. |

## Remediation priorities

The remaining 3 moderate and minor findings can follow in normal work.

## Delta tracking

Movement since the previous report.

| Change | Count |
|---|---:|
| Fixed | 8 |
| New | 3 |
| Persistent | 0 |
| Regressed | 0 |

Score moved from 76 to 92.

## What passed

1 checks ran and found nothing.

- Domains 1,2,4,5,6,7,8 pass post Phase A

## Next steps

1. Keep the current checks in continuous integration so this does not regress.
2. Re-audit when the interface changes materially, or quarterly.
3. Confirm the automated result with a manual screen reader and keyboard pass.

Automated checks find a minority of accessibility barriers. A passing score is a floor, not a guarantee.

## Findings data

The merged findings, embedded so the next run can compute a delta without parsing this document.

```json a11y-findings
{
  "skills": [
    "markdown-scanner"
  ],
  "scope": [
    "_pages/research.md (post Phase A science corrections)"
  ],
  "findings": [
    {
      "rule": "MD-HEADING-001",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/research.md:10",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: al-folio layout supplies H1 from front-matter title.",
      "evidence": "## Research Program",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-PLAIN-001",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/research.md:477",
      "summary": "Transplant sentence over 40 words.",
      "fix": "DECLINED: pre-existing sentence outside Phase A scope; queued for the Phase B restructure.",
      "evidence": "Beginning in 2017, intact 0.5 m2 meadow turf blocks...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-PLAIN-002",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/research.md:420",
      "summary": "SDMs allegedly unexpanded at first use.",
      "fix": "FALSE POSITIVE: 'species distribution models (SDMs)' is expanded at line 173, before this use.",
      "evidence": "correlative SDMs",
      "foundBy": [
        "markdown-scanner"
      ]
    }
  ],
  "passed": [
    "Domains 1,2,4,5,6,7,8 pass post Phase A"
  ],
  "notes": [],
  "counts": {
    "critical": 0,
    "serious": 0,
    "moderate": 1,
    "minor": 2
  },
  "components": [],
  "score": 92,
  "grade": "A",
  "penalty": 4,
  "checks": 10,
  "generated": "2026-12-06",
  "template": "markdown"
}
```
