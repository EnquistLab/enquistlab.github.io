# Markdown Accessibility Audit

An audit of markdown documentation, run on 2026-12-07. Read the executive summary for the verdict, the priorities section for what to do first, and the findings tables for detail.

## Metadata

What was audited, with what, and under which settings.

| Field | Value |
|---|---|
| Date | 2026-12-07 |
| Scope | 1 item |
| Skills run | accessibility-lead |
| Tooling | node v25.9.0, a11y-mcp-server 7.1.0 |
| Scan configuration | defaults, no config file found |
| Checks counted | 10 |

Audited:

- `design-mockup-research.html (new standalone mockup page)`

## Executive summary

Fail. Critical or serious findings must be fixed before this ships.

The headline numbers for this run.

| Measure | Value |
|---|---|
| Score | 90 out of 100 |
| Grade | A |
| Findings | 1 |
| Blocking (critical plus serious) | 1 |
| Verdict | Fail |

## Severity breakdown

Counts by severity, highest impact first.

| Severity | Count | What it means |
|---|---:|---|
| critical | 0 | Blocks a person from completing the task |
| serious | 1 | Major barrier with a difficult workaround |
| moderate | 0 | Real friction, workaround exists |
| minor | 0 | Noticeable but rarely blocking |

## Findings

1 findings, ordered by severity then by rule.

### Serious (1)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `color-contrast` | 1.4.3 AA | design-mockup-research.html (.kicker on limestone/forest, .theme__num, .scales__conn) | Four accent-text styles (ochre #B38B50 / sage #477B70 at small sizes) fell below 4.5:1 on their backgrounds. | FIXED: introduced --ochre-dark #8A6633 for light backgrounds and --ochre-light #D4A96A for forest/charcoal backgrounds; axe re-scan returns zero violations. |

## Remediation priorities

Then the 1 remaining blocking findings, in this order:

1. `color-contrast` at design-mockup-research.html (.kicker on limestone/forest, .theme__num, .scales__conn). FIXED: introduced --ochre-dark #8A6633 for light backgrounds and --ochre-light #D4A96A for forest/charcoal backgrounds; axe re-scan returns zero violations.

## Delta tracking

Movement since the previous report.

| Change | Count |
|---|---:|
| Fixed | 4 |
| New | 1 |
| Persistent | 0 |
| Regressed | 0 |

Score moved from 92 to 90.

## What passed

8 checks ran and found nothing.

- Accessibility tree: slider exposed with accessible name + aria-valuetext; keyboard ArrowRight updates live panel and research link
- All images carry descriptive alt; figures use figcaption
- Click-to-load iframe facade: real button, iframe titled, button disabled with state change text after load
- Diagram: real links for sections, unlinked chips for non-sections; reading order = DOM order
- Heading outline: single h1, sequential h2s, h3 only within scales section
- Landmarks: banner / main / labelled nav / contentinfo; skip link focusable
- axe-core full WCAG 2.2 A/AA scan: 0 violations after fix
- prefers-reduced-motion disables smooth scroll and transitions

## Needs a human

Items a skill could not decide, or could not check automatically.

- **accessibility-lead**: Specialist subagent dispatch unavailable this session (quota, HTTP 402); lead ran axe-core via browser injection plus manual accessibility-tree and keyboard verification instead. Playwright-based MCP scanners not installed in repo.
- **accessibility-lead**: Asset 403s under file:// are expected; /assets/img paths resolve when deployed.

## Next steps

1. Fix the 1 blocking findings above, starting with any repeated component.
2. Re-run this audit and check the delta section for regressions.
3. Wire the scan into continuous integration so the next regression is caught before review.

Automated checks find a minority of accessibility barriers. A passing score is a floor, not a guarantee.

## Findings data

The merged findings, embedded so the next run can compute a delta without parsing this document.

```json a11y-findings
{
  "skills": [
    "accessibility-lead"
  ],
  "scope": [
    "design-mockup-research.html (new standalone mockup page)"
  ],
  "findings": [
    {
      "rule": "color-contrast",
      "wcag": "1.4.3 AA",
      "severity": "serious",
      "location": "design-mockup-research.html (.kicker on limestone/forest, .theme__num, .scales__conn)",
      "summary": "Four accent-text styles (ochre #B38B50 / sage #477B70 at small sizes) fell below 4.5:1 on their backgrounds.",
      "fix": "FIXED: introduced --ochre-dark #8A6633 for light backgrounds and --ochre-light #D4A96A for forest/charcoal backgrounds; axe re-scan returns zero violations.",
      "evidence": "axe-core 4.10.2, wcag2a/wcag2aa/wcag21a/wcag21aa/wcag22aa tags, before: 1 violation class / 4 nodes; after: 0 violations",
      "foundBy": [
        "accessibility-lead"
      ]
    }
  ],
  "passed": [
    "Accessibility tree: slider exposed with accessible name + aria-valuetext; keyboard ArrowRight updates live panel and research link",
    "All images carry descriptive alt; figures use figcaption",
    "Click-to-load iframe facade: real button, iframe titled, button disabled with state change text after load",
    "Diagram: real links for sections, unlinked chips for non-sections; reading order = DOM order",
    "Heading outline: single h1, sequential h2s, h3 only within scales section",
    "Landmarks: banner / main / labelled nav / contentinfo; skip link focusable",
    "axe-core full WCAG 2.2 A/AA scan: 0 violations after fix",
    "prefers-reduced-motion disables smooth scroll and transitions"
  ],
  "notes": [
    {
      "skill": "accessibility-lead",
      "note": "Specialist subagent dispatch unavailable this session (quota, HTTP 402); lead ran axe-core via browser injection plus manual accessibility-tree and keyboard verification instead. Playwright-based MCP scanners not installed in repo."
    },
    {
      "skill": "accessibility-lead",
      "note": "Asset 403s under file:// are expected; /assets/img paths resolve when deployed."
    }
  ],
  "counts": {
    "critical": 0,
    "serious": 1,
    "moderate": 0,
    "minor": 0
  },
  "components": [],
  "score": 90,
  "grade": "A",
  "penalty": 5,
  "checks": 10,
  "generated": "2026-12-07",
  "template": "markdown"
}
```
