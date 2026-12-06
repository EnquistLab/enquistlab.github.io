# Web Accessibility Audit

An audit of web content, run on 2026-12-04. Read the executive summary for the verdict, the priorities section for what to do first, and the findings tables for detail.

## Metadata

What was audited, with what, and under which settings.

| Field | Value |
|---|---|
| Date | 2026-12-04 |
| Scope | 1 item |
| Skills run | alt-text-headings, keyboard-navigator |
| Tooling | node v25.9.0, a11y-mcp-server 7.1.0 |
| Scan configuration | defaults, no config file found |
| Checks counted | 17 |

Audited:

- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/news.md`

## Executive summary

Pass. No critical or serious findings.

The headline numbers for this run.

| Measure | Value |
|---|---|
| Score | 92 out of 100 |
| Grade | A |
| Findings | 4 |
| Blocking (critical plus serious) | 0 |
| Verdict | Pass |

## Severity breakdown

Counts by severity, highest impact first.

| Severity | Count | What it means |
|---|---:|---|
| critical | 0 | Blocks a person from completing the task |
| serious | 0 | Major barrier with a difficult workaround |
| moderate | 3 | Real friction, workaround exists |
| minor | 1 | Noticeable but rarely blocking |

## Findings

4 findings, ordered by severity then by rule.

### Moderate (3)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `ALT-001-functional-image-redundant` | 1.1.1 A | _pages/news.md:34 | Image inside a text link carried verbose alt duplicating the link title plus an editorial claim. | RESOLVED in this session: Made image decorative within the link: alt="" (anchor already contains date, source, and full title). |
| `ALT-002-image-text-mismatch` | 1.1.1 A | _pages/news.md:50 | Feature image alt described silhouetted saguaros at orange sunset; served image shows sunlit golden-hour saguaros, trail, mountains, blue sky. | RESOLVED in this session: Replaced with alt matching the served image: 'A hiking trail winds through a forest of giant saguaro cacti lit by the sunset, with mountains and a clear blue sky behind'. |
| `ALT-002-image-text-mismatch` | 1.1.1 A | _pages/news.md:58 | WIRED card alt described sun-scorched cacti under intense light; served image shows dark silhouetted saguaros against clouded dusk sky. | RESOLVED in this session: Replaced with 'Saguaro cacti silhouetted against dark storm clouds at dusk'. |

### Minor (1)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `ALT-003-terse-inconsistent-alt` | 1.1.1 A | _pages/news.md:61 | Demoted ScienceDaily card used terse alt 'Forest from above' while the identical image elsewhere uses 'Forest canopy viewed from above'. | RESOLVED in this session: Unified to 'Forest canopy viewed from above'. |

## Remediation priorities

Fix these components first. Each one carries the same defect in several places, so one fix clears every instance.

| Component | Instances | Worst severity | Rules |
|---|---:|---|---|
| news-card | 2 | moderate | `ALT-002-image-text-mismatch`, `ALT-003-terse-inconsistent-alt` |

The remaining 4 moderate and minor findings can follow in normal work.

## Delta tracking

Movement since the previous report.

| Change | Count |
|---|---:|
| Fixed | 0 |
| New | 4 |
| Persistent | 0 |
| Regressed | 0 |

Score moved from 100 to 92.

## What passed

13 checks ran and found nothing.

- 2.1.1 Keyboard (A): every new element is a native <a href>, reachable by Tab and activated by Enter
- 2.1.4 Character Key Shortcuts (A): no key handlers added
- 2.4.3 Focus Order (A): tab order follows DOM order, which matches visual order in strip, feature, and card grid
- All images in the changed region have alt attributes
- Heading hierarchy correct: layout h1, section h2, h3.news-title per feature/card; no skipped levels
- IUCN card alt visually verified (bat at cactus flower at night); unverifiable 'white' flower descriptor removed
- No empty headings; headings contain links
- No focus-indicator suppression in the diff (2.4.7 unaffected)
- No icon fonts, SVGs, or CSS background images conveying information in the changed content
- No keyboard trap: static anchors only; no focus-capturing script or widget added
- No tabindex introduced; no positive-tabindex reordering
- Only inline handler is onerror on <img> (error-recovery, not user interaction)
- Scrollable strip remains keyboard-operable: every child is a focusable anchor

## Needs a human

Items a skill could not decide, or could not check automatically.

- **alt-text-headings**: All new links use target=_blank rel=noopener with no new-window indication in accessible name — pre-existing site-wide pattern, not introduced by this change (3.2.5 is AAA).
- **alt-text-headings**: Hotlinked images use onerror fallbacks; adjacent link text preserves meaning on image failure.
- **keyboard-navigator**: Static review from DOM order and stylesheet; no CSS order/row-reverse/float reordering found for the affected containers.
- **keyboard-navigator**: target=_blank without warning is a pre-existing site-wide pattern (AAA concern only).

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
    "alt-text-headings",
    "keyboard-navigator"
  ],
  "scope": [
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/news.md"
  ],
  "findings": [
    {
      "rule": "ALT-001-functional-image-redundant",
      "wcag": "1.1.1 A",
      "severity": "moderate",
      "location": "_pages/news.md:34",
      "summary": "Image inside a text link carried verbose alt duplicating the link title plus an editorial claim.",
      "fix": "RESOLVED in this session: Made image decorative within the link: alt=\"\" (anchor already contains date, source, and full title).",
      "component": "news-latest__item",
      "foundBy": [
        "alt-text-headings"
      ]
    },
    {
      "rule": "ALT-002-image-text-mismatch",
      "wcag": "1.1.1 A",
      "severity": "moderate",
      "location": "_pages/news.md:50",
      "summary": "Feature image alt described silhouetted saguaros at orange sunset; served image shows sunlit golden-hour saguaros, trail, mountains, blue sky.",
      "fix": "RESOLVED in this session: Replaced with alt matching the served image: 'A hiking trail winds through a forest of giant saguaro cacti lit by the sunset, with mountains and a clear blue sky behind'.",
      "component": "news-feature",
      "foundBy": [
        "alt-text-headings"
      ]
    },
    {
      "rule": "ALT-002-image-text-mismatch",
      "wcag": "1.1.1 A",
      "severity": "moderate",
      "location": "_pages/news.md:58",
      "summary": "WIRED card alt described sun-scorched cacti under intense light; served image shows dark silhouetted saguaros against clouded dusk sky.",
      "fix": "RESOLVED in this session: Replaced with 'Saguaro cacti silhouetted against dark storm clouds at dusk'.",
      "component": "news-card",
      "foundBy": [
        "alt-text-headings"
      ]
    },
    {
      "rule": "ALT-003-terse-inconsistent-alt",
      "wcag": "1.1.1 A",
      "severity": "minor",
      "location": "_pages/news.md:61",
      "summary": "Demoted ScienceDaily card used terse alt 'Forest from above' while the identical image elsewhere uses 'Forest canopy viewed from above'.",
      "fix": "RESOLVED in this session: Unified to 'Forest canopy viewed from above'.",
      "component": "news-card",
      "foundBy": [
        "alt-text-headings"
      ]
    }
  ],
  "passed": [
    "2.1.1 Keyboard (A): every new element is a native <a href>, reachable by Tab and activated by Enter",
    "2.1.4 Character Key Shortcuts (A): no key handlers added",
    "2.4.3 Focus Order (A): tab order follows DOM order, which matches visual order in strip, feature, and card grid",
    "All images in the changed region have alt attributes",
    "Heading hierarchy correct: layout h1, section h2, h3.news-title per feature/card; no skipped levels",
    "IUCN card alt visually verified (bat at cactus flower at night); unverifiable 'white' flower descriptor removed",
    "No empty headings; headings contain links",
    "No focus-indicator suppression in the diff (2.4.7 unaffected)",
    "No icon fonts, SVGs, or CSS background images conveying information in the changed content",
    "No keyboard trap: static anchors only; no focus-capturing script or widget added",
    "No tabindex introduced; no positive-tabindex reordering",
    "Only inline handler is onerror on <img> (error-recovery, not user interaction)",
    "Scrollable strip remains keyboard-operable: every child is a focusable anchor"
  ],
  "notes": [
    {
      "skill": "alt-text-headings",
      "note": "All new links use target=_blank rel=noopener with no new-window indication in accessible name — pre-existing site-wide pattern, not introduced by this change (3.2.5 is AAA)."
    },
    {
      "skill": "alt-text-headings",
      "note": "Hotlinked images use onerror fallbacks; adjacent link text preserves meaning on image failure."
    },
    {
      "skill": "keyboard-navigator",
      "note": "Static review from DOM order and stylesheet; no CSS order/row-reverse/float reordering found for the affected containers."
    },
    {
      "skill": "keyboard-navigator",
      "note": "target=_blank without warning is a pre-existing site-wide pattern (AAA concern only)."
    }
  ],
  "counts": {
    "critical": 0,
    "serious": 0,
    "moderate": 3,
    "minor": 1
  },
  "components": [
    {
      "component": "news-card",
      "count": 2,
      "worst": "moderate",
      "rules": [
        "ALT-002-image-text-mismatch",
        "ALT-003-terse-inconsistent-alt"
      ]
    }
  ],
  "score": 92,
  "grade": "A",
  "penalty": 7,
  "checks": 17,
  "generated": "2026-12-04",
  "template": "web"
}
```
