# Markdown Accessibility Audit

An audit of markdown documentation, run on 2026-12-17. Read the executive summary for the verdict, the priorities section for what to do first, and the findings tables for detail.

## Metadata

What was audited, with what, and under which settings.

| Field | Value |
|---|---|
| Date | 2026-12-17 |
| Scope | 1 item |
| Skills run | markdown-scanner |
| Tooling | node v25.9.0, a11y-mcp-server 7.1.0 |
| Scan configuration | defaults, no config file found |
| Checks counted | 10 |

Audited:

- `_pages/open-positions.md`

## Executive summary

Pass. No critical or serious findings.

The headline numbers for this run.

| Measure | Value |
|---|---|
| Score | 96 out of 100 |
| Grade | A |
| Findings | 1 |
| Blocking (critical plus serious) | 0 |
| Verdict | Pass |

## Severity breakdown

Counts by severity, highest impact first.

| Severity | Count | What it means |
|---|---:|---|
| critical | 0 | Blocks a person from completing the task |
| serious | 0 | Major barrier with a difficult workaround |
| moderate | 1 | Real friction, workaround exists |
| minor | 0 | Noticeable but rarely blocking |

## Findings

1 findings, ordered by severity then by rule.

### Moderate (1)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `md-heading-h1` | n/a | open-positions.md:0 | No H1 heading found. Documents should have exactly one top-level heading. | No source change is needed; the Jekyll page layout renders the single H1 from page.title, and the page body correctly starts at H2. |

## Remediation priorities

The remaining 1 moderate and minor findings can follow in normal work.

## Delta tracking

Movement since the previous report.

| Change | Count |
|---|---:|
| Fixed | 0 |
| New | 0 |
| Persistent | 1 |
| Regressed | 0 |

Score moved from 96 to 96.

## What passed

5 checks ran and found nothing.

- Manual review: all seven image alternatives and captions describe the Greenland, drone, and Colorado photos.
- No tables, diagrams, or emoji are present.
- Rendered heading hierarchy is one template H1 followed by page H2 and H3 headings.
- Specialist review confirmed the Colorado transect alt text lists the five labeled elevations and inset location map; its caption summarizes the Colorado elevation range.
- The contact link has descriptive text and a valid mailto target.

## Needs a human

Items a skill could not decide, or could not check automatically.

- **markdown-scanner**: The Markdown scanner reports a missing H1 in the source file; this is a source-only warning, not a rendered-page defect, because the Jekyll page layout provides the single H1.
- **markdown-scanner**: The user supplied the Greenland and drone photos; the Colorado photos are existing Rocky Mountain Biological Laboratory assets. Alt text describes visible content without asserting uncertain species identification.
- **markdown-scanner**: A specialist noted redundant generic wording in the first wildlife caption; the final alt text and caption were tightened, without guessing the species.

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
    "_pages/open-positions.md"
  ],
  "findings": [
    {
      "rule": "md-heading-h1",
      "wcag": "n/a",
      "severity": "moderate",
      "confidence": "high",
      "location": "open-positions.md:0",
      "summary": "No H1 heading found. Documents should have exactly one top-level heading.",
      "fix": "No source change is needed; the Jekyll page layout renders the single H1 from page.title, and the page body correctly starts at H2.",
      "evidence": "_layouts/page.liquid outputs <h1 class=\"post-title\">{{ page.title }}</h1> before the page content.",
      "foundBy": [
        "markdown-scanner"
      ]
    }
  ],
  "passed": [
    "Manual review: all seven image alternatives and captions describe the Greenland, drone, and Colorado photos.",
    "No tables, diagrams, or emoji are present.",
    "Rendered heading hierarchy is one template H1 followed by page H2 and H3 headings.",
    "Specialist review confirmed the Colorado transect alt text lists the five labeled elevations and inset location map; its caption summarizes the Colorado elevation range.",
    "The contact link has descriptive text and a valid mailto target."
  ],
  "notes": [
    {
      "skill": "markdown-scanner",
      "note": "The Markdown scanner reports a missing H1 in the source file; this is a source-only warning, not a rendered-page defect, because the Jekyll page layout provides the single H1."
    },
    {
      "skill": "markdown-scanner",
      "note": "The user supplied the Greenland and drone photos; the Colorado photos are existing Rocky Mountain Biological Laboratory assets. Alt text describes visible content without asserting uncertain species identification."
    },
    {
      "skill": "markdown-scanner",
      "note": "A specialist noted redundant generic wording in the first wildlife caption; the final alt text and caption were tightened, without guessing the species."
    }
  ],
  "counts": {
    "critical": 0,
    "serious": 0,
    "moderate": 1,
    "minor": 0
  },
  "components": [],
  "score": 96,
  "grade": "A",
  "penalty": 2,
  "checks": 10,
  "generated": "2026-12-17",
  "template": "markdown"
}
```
