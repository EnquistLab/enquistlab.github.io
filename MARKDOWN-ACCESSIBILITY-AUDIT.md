# Markdown Accessibility Audit

An audit of markdown documentation, run on 2026-12-06. Read the executive summary for the verdict, the priorities section for what to do first, and the findings tables for detail.

## Metadata

What was audited, with what, and under which settings.

| Field | Value |
|---|---|
| Date | 2026-12-06 |
| Scope | 4 items |
| Skills run | markdown-scanner |
| Tooling | node v25.9.0, a11y-mcp-server 7.1.0 |
| Scan configuration | defaults, no config file found |
| Checks counted | 11 |

Audited:

- `_pages/collaborators.md (post scope update)`
- `_pages/conservation-impacts.md (post chip update)`
- `_pages/research.md (post Tier1+2 rewrite)`
- `_pages/software.md (post BIEN-global update)`

## Executive summary

Pass. No critical or serious findings.

The headline numbers for this run.

| Measure | Value |
|---|---|
| Score | 76 out of 100 |
| Grade | C |
| Findings | 8 |
| Blocking (critical plus serious) | 0 |
| Verdict | Pass |

## Severity breakdown

Counts by severity, highest impact first.

| Severity | Count | What it means |
|---|---:|---|
| critical | 0 | Blocks a person from completing the task |
| serious | 0 | Major barrier with a difficult workaround |
| moderate | 5 | Real friction, workaround exists |
| minor | 3 | Noticeable but rarely blocking |

## Findings

8 findings, ordered by severity then by rule.

### Moderate (5)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `MD-DASH-001` | n/a | _pages/conservation-impacts.md (16 locations) | Em dashes in prose. | DECLINED: no configured dash preference; site prose style; not a WCAG AA failure. |
| `MD-EMOJI-REMOVE` | n/a | _pages/software.md:170,176,182 | Decorative play symbols in app links. | FIXED: removed the three leading play symbols per the chosen emoji-remove mode. |
| `MD-HEADING-001` | 1.3.1 A | _pages/collaborators.md:9 | No Markdown H1. | RESOLVED-NO-CHANGE: template supplies H1. |
| `MD-HEADING-003` | 1.3.1 A | _pages/research.md:10 | No Markdown H1. | RESOLVED-NO-CHANGE: template supplies H1 from front-matter title. |
| `MD-HEADING-NO-H1` | 1.3.1 A | _pages/software.md:10 | No Markdown H1. | RESOLVED-NO-CHANGE: template supplies H1. |

### Minor (3)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `MD-LANG-001` | n/a | multiple | Several paragraphs over 40 words. | DECLINED: multi-sentence paragraphs within readable bounds; advisory only. |
| `MD-PLAIN-002` | n/a | _pages/collaborators.md:25 | SPARC sentence ~58 words. | FIXED: trailing clause merged; sentence shortened. |
| `MD-PLAIN-002` | n/a | _pages/research.md:66 | Theory-section lead sentence over 40 words; MST/TDT jargon at first use. | DECLINED: pre-existing sentence; both theories are defined in detail immediately below. |

## Remediation priorities

The remaining 8 moderate and minor findings can follow in normal work.

## Delta tracking

Movement since the previous report.

| Change | Count |
|---|---:|
| Fixed | 36 |
| New | 8 |
| Persistent | 0 |
| Regressed | 0 |

Score moved from 72 to 76.

## What passed

3 checks ran and found nothing.

- Domains 1,2,4,5,6,8 pass
- Domains 1,2,4,6,8,9 pass
- Domains 1-6, 8, 9 pass post-rewrite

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
    "_pages/collaborators.md (post scope update)",
    "_pages/conservation-impacts.md (post chip update)",
    "_pages/research.md (post Tier1+2 rewrite)",
    "_pages/software.md (post BIEN-global update)"
  ],
  "findings": [
    {
      "rule": "MD-DASH-001",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/conservation-impacts.md (16 locations)",
      "summary": "Em dashes in prose.",
      "fix": "DECLINED: no configured dash preference; site prose style; not a WCAG AA failure.",
      "evidence": "various",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-EMOJI-REMOVE",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/software.md:170,176,182",
      "summary": "Decorative play symbols in app links.",
      "fix": "FIXED: removed the three leading play symbols per the chosen emoji-remove mode.",
      "evidence": "BIEN Species Explorer / Traits Explorer / Data Loader",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-001",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/collaborators.md:9",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: template supplies H1.",
      "evidence": "## Collaborations & Initiatives",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-003",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/research.md:10",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: template supplies H1 from front-matter title.",
      "evidence": "## Research Program",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-NO-H1",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/software.md:10",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: template supplies H1.",
      "evidence": "## Software & Open Data",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-LANG-001",
      "wcag": "n/a",
      "severity": "minor",
      "location": "multiple",
      "summary": "Several paragraphs over 40 words.",
      "fix": "DECLINED: multi-sentence paragraphs within readable bounds; advisory only.",
      "evidence": "various",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-PLAIN-002",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/collaborators.md:25",
      "summary": "SPARC sentence ~58 words.",
      "fix": "FIXED: trailing clause merged; sentence shortened.",
      "evidence": "SPARC description",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-PLAIN-002",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/research.md:66",
      "summary": "Theory-section lead sentence over 40 words; MST/TDT jargon at first use.",
      "fix": "DECLINED: pre-existing sentence; both theories are defined in detail immediately below.",
      "evidence": "The lab's empirical programs are grounded in two interconnected theoretical frameworks...",
      "foundBy": [
        "markdown-scanner"
      ]
    }
  ],
  "passed": [
    "Domains 1,2,4,5,6,8 pass",
    "Domains 1,2,4,6,8,9 pass",
    "Domains 1-6, 8, 9 pass post-rewrite"
  ],
  "notes": [],
  "counts": {
    "critical": 0,
    "serious": 0,
    "moderate": 5,
    "minor": 3
  },
  "components": [],
  "score": 76,
  "grade": "C",
  "penalty": 13,
  "checks": 11,
  "generated": "2026-12-06",
  "template": "markdown"
}
```
