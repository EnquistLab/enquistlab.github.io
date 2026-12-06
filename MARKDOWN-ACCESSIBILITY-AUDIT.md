# Markdown Accessibility Audit

An audit of markdown documentation, run on 2026-12-06. Read the executive summary for the verdict, the priorities section for what to do first, and the findings tables for detail.

## Metadata

What was audited, with what, and under which settings.

| Field | Value |
|---|---|
| Date | 2026-12-06 |
| Scope | 13 items |
| Skills run | markdown-scanner |
| Tooling | node v25.9.0, a11y-mcp-server 7.1.0 |
| Scan configuration | defaults, no config file found |
| Checks counted | 45 |

Audited:

- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/about.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/collaborators.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/community.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/conservation-impacts.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/contact.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/field-sites.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/home.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/join.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/people.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/press-media.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/research.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/software.md`
- `/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/teaching.md`

## Executive summary

Fail. Critical or serious findings must be fixed before this ships.

The headline numbers for this run.

| Measure | Value |
|---|---|
| Score | 72 out of 100 |
| Grade | C |
| Findings | 36 |
| Blocking (critical plus serious) | 1 |
| Verdict | Fail |

## Severity breakdown

Counts by severity, highest impact first.

| Severity | Count | What it means |
|---|---:|---|
| critical | 0 | Blocks a person from completing the task |
| serious | 1 | Major barrier with a difficult workaround |
| moderate | 24 | Real friction, workaround exists |
| minor | 11 | Noticeable but rarely blocking |

## Findings

36 findings, ordered by severity then by rule.

### Serious (1)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `MD-HEADING-HIERARCHY` | 1.3.1 A | _pages/teaching.md:27 | First Markdown heading was H3 with no preceding H2. | FIXED: section headings promoted from H3 to H2 (Courses, PFTC, Workshops, Resources). |

### Moderate (24)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `MD-COGNITIVE-001` | n/a | _pages/software.md:139 | Sentence over 40 words (BIEN description). | FIXED: split into two sentences. |
| `MD-COGNITIVE-001` | n/a | _pages/software.md:298,390 | Long sentences in co2fluxtent and OTN descriptions. | DECLINED: pre-existing technical descriptions outside this edit's scope. |
| `MD-DASH-001` | n/a | _pages/about.md:24,33,77 | Em dashes in prose. | DECLINED: no configured dash preference; site prose style. |
| `MD-DASH-001` | n/a | _pages/conservation-impacts.md:11 | Em dashes in prose (16 locations). | DECLINED: no configured dash preference; site prose style. |
| `MD-DASH-001` | n/a | _pages/field-sites.md:18 | Em dashes in prose. | DECLINED: no configured dash preference; site prose style. |
| `MD-DASH-001` | n/a | _pages/people.md:335,356 | En dashes in year ranges. | DECLINED: en dash is correct typography for numeric ranges. |
| `MD-DASH-001` | n/a | _pages/press-media.md:17 | Em dashes in coverage list. | DECLINED: no configured dash preference; site prose style. |
| `MD-DASH-001` | n/a | _pages/software.md:139,152,298,390 | Em/en dashes in prose and ranges. | DECLINED: no configured dash preference; en dashes in page ranges and compound terms are correct typography. |
| `MD-DASH-NORMALIZATION` | n/a | _pages/collaborators.md:14 | Em dashes in prose. | DECLINED: no configured dash preference; site prose style. |
| `MD-DASH-NORMALIZATION` | n/a | /Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/home.md:18 | Em dash in mission prose. | DECLINED: no configured dash preference; em dashes are the site's prose style and are not a WCAG 2.2 AA failure. |
| `MD-HEADING-001` | 1.3.1 A | _pages/contact.md:8 | No Markdown H1. | RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title. |
| `MD-HEADING-001` | 1.3.1 A | _pages/join.md:12 | No Markdown H1. | RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title. |
| `MD-HEADING-001` | 1.3.1 A | _pages/people.md:55 | No Markdown H1. | RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title. |
| `MD-HEADING-001` | 1.3.1 A | _pages/press-media.md:9 | No Markdown H1. | RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title. |
| `MD-HEADING-001` | 1.3.1 A | _pages/research.md:10 | No Markdown H1. | RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title. |
| `MD-HEADING-001` | 1.3.1 A | _pages/software.md:10 | No Markdown H1. | RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title. |
| `MD-HEADING-LEVEL` | 1.3.1 A | /Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/home.md:31 | Card headings use h3 directly after the page h1, skipping level two. | DEFERRED: h3 styling is CSS-coupled (_sass/_lab-redesign.scss .home-card__body h3); requires a coordinated CSS+markup change via the accessibility lead. |
| `MD-HEADING-NO-H1` | 1.3.1 A | _pages/collaborators.md:9 | No Markdown H1. | RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title. |
| `MD-HEADING-NO-H1` | 1.3.1 A | _pages/field-sites.md:10 | No Markdown H1. | RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title. |
| `MD-LINK-001` | 2.4.4 A | _pages/software.md:152 | Bare DOI URL as link text in citation. | DECLINED: bare DOI link text is the site-wide academic citation convention; the surrounding citation text identifies the destination. |
| `MD-LINK-AMBIGUOUS` | 2.4.4 AA | _pages/collaborators.md:34 | Link text 'details' not descriptive. | FIXED: changed to 'field-site details'. |
| `MD-LINK-REPEATED` | 2.4.4 A | _pages/teaching.md:169 | Repeated 'Slides' link text pointing to different decks. | FIXED: each of the 8 links now names its deck (e.g. 'Slides: Muy BIEN'). |
| `MD-TABLE-DESCRIPTION` | 1.3.1 A | _pages/teaching.md:29 | Course table lacked a preceding description. | FIXED: added a lead sentence describing the table. |
| `MD041` | 1.3.1 A | _pages/about.md:22 | No Markdown H1. | RESOLVED-NO-CHANGE: the al-folio layout supplies the page H1 from front-matter title. |

### Minor (11)

Each row names the rule, the criterion it fails, where it is, and what to change.

| Rule | WCAG | Location | Problem | Fix |
|---|---|---|---|---|
| `MD-DASH-001` | n/a | _pages/join.md:28 | En dash in 'climate–trait'. | DECLINED: correct typography for a compound relationship. |
| `MD-DASH-NORMALIZATION` | n/a | _pages/teaching.md:13 | Em dashes in prose. | DECLINED: no configured dash preference; site prose style. |
| `MD-LANGUAGE-JARGON` | 3.1.5 AAA | _pages/field-sites.md:20 | Specialized terms (censused, stems) without gloss. | DECLINED: standard forest-plot terminology; AAA-level advisory. |
| `MD-LANGUAGE-LONG-SENTENCE` | 3.1.5 AAA | _pages/field-sites.md:207 | Kosñipata sentence over 40 words. | FIXED: split into two sentences. |
| `MD-LANGUAGE-LONG-SENTENCE` | 3.1.5 AAA | _pages/field-sites.md:213 | Key-findings sentence list over 40 words. | DECLINED: semicolon-separated findings list with citations; restructuring risks citation drift; AAA advisory. |
| `MD-LANGUAGE-LONG-SENTENCE` | 3.1.5 AAA | _pages/field-sites.md:62 | TransPlant sentence over 40 words. | FIXED: split into two sentences. |
| `MD-PLAIN-001` | n/a | _pages/contact.md:15 | 'Leaf-level physiology' jargon in caption. | DECLINED: accurate scientific description; minor advisory. |
| `MD-PLAIN-001` | n/a | _pages/join.md:85 | Sentence over 40 words. | DECLINED: PI's own fellowship-interest statement; kept verbatim. |
| `MD-PLAIN-002` | n/a | _pages/research.md:322 | Sentence over 40 words (284M records). | FIXED: split into two sentences. |
| `MD-PLAIN-002` | n/a | _pages/research.md:88 | Sentence over 40 words. | DECLINED: pre-existing theory prose; splitting would alter meaning; kept. |
| `MD-PLAIN-LANGUAGE` | n/a | _pages/teaching.md:41 | PFTC sentence over 40 words. | FIXED: split into two sentences. |

## Remediation priorities

Then the 1 remaining blocking findings, in this order:

1. `MD-HEADING-HIERARCHY` at _pages/teaching.md:27. FIXED: section headings promoted from H3 to H2 (Courses, PFTC, Workshops, Resources).

The remaining 35 moderate and minor findings can follow in normal work.

## What passed

9 checks ran and found nothing.

- Domain 1
- Domain 2
- Domain 3
- Domain 4
- Domain 5
- Domain 6
- Domain 7
- Domain 8
- Domain 9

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
    "markdown-scanner"
  ],
  "scope": [
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/about.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/collaborators.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/community.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/conservation-impacts.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/contact.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/field-sites.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/home.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/join.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/people.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/press-media.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/research.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/software.md",
    "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/teaching.md"
  ],
  "findings": [
    {
      "rule": "MD-HEADING-HIERARCHY",
      "wcag": "1.3.1 A",
      "severity": "serious",
      "location": "_pages/teaching.md:27",
      "summary": "First Markdown heading was H3 with no preceding H2.",
      "fix": "FIXED: section headings promoted from H3 to H2 (Courses, PFTC, Workshops, Resources).",
      "evidence": "### Current & Recent Courses",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-COGNITIVE-001",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/software.md:139",
      "summary": "Sentence over 40 words (BIEN description).",
      "fix": "FIXED: split into two sentences.",
      "evidence": "The BIEN project compiles...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-COGNITIVE-001",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/software.md:298,390",
      "summary": "Long sentences in co2fluxtent and OTN descriptions.",
      "fix": "DECLINED: pre-existing technical descriptions outside this edit's scope.",
      "evidence": "Complements fluxible... / The Open Traits Network (OTN) is a global...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-001",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/about.md:24,33,77",
      "summary": "Em dashes in prose.",
      "fix": "DECLINED: no configured dash preference; site prose style.",
      "evidence": "— Antoine de Saint-Exupery",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-001",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/conservation-impacts.md:11",
      "summary": "Em dashes in prose (16 locations).",
      "fix": "DECLINED: no configured dash preference; site prose style.",
      "evidence": "canopy — a living archive",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-001",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/field-sites.md:18",
      "summary": "Em dashes in prose.",
      "fix": "DECLINED: no configured dash preference; site prose style.",
      "evidence": "Guanacaste — among the oldest...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-001",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/people.md:335,356",
      "summary": "En dashes in year ranges.",
      "fix": "DECLINED: en dash is correct typography for numeric ranges.",
      "evidence": "2001–2009",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-001",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/press-media.md:17",
      "summary": "Em dashes in coverage list.",
      "fix": "DECLINED: no configured dash preference; site prose style.",
      "evidence": "lines 17-21",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-001",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/software.md:139,152,298,390",
      "summary": "Em/en dashes in prose and ranges.",
      "fix": "DECLINED: no configured dash preference; en dashes in page ranges and compound terms are correct typography.",
      "evidence": "373–379; concentration–time",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-NORMALIZATION",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "_pages/collaborators.md:14",
      "summary": "Em dashes in prose.",
      "fix": "DECLINED: no configured dash preference; site prose style.",
      "evidence": "—",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-NORMALIZATION",
      "wcag": "n/a",
      "severity": "moderate",
      "location": "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/home.md:18",
      "summary": "Em dash in mission prose.",
      "fix": "DECLINED: no configured dash preference; em dashes are the site's prose style and are not a WCAG 2.2 AA failure.",
      "evidence": "ecosystems — and the mechanisms",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-001",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/contact.md:8",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title.",
      "evidence": "## Contact",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-001",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/join.md:12",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title.",
      "evidence": "## Join the Lab",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-001",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/people.md:55",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title.",
      "evidence": "## Principal Investigator",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-001",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/press-media.md:9",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title.",
      "evidence": "## Press & Media",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-001",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/research.md:10",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title.",
      "evidence": "## Research Program",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-001",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/software.md:10",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title.",
      "evidence": "## Software & Open Data",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-LEVEL",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "/Users/brianjenquist/VSCode/enquistlab-site-migration/_pages/home.md:31",
      "summary": "Card headings use h3 directly after the page h1, skipping level two.",
      "fix": "DEFERRED: h3 styling is CSS-coupled (_sass/_lab-redesign.scss .home-card__body h3); requires a coordinated CSS+markup change via the accessibility lead.",
      "evidence": "<h1>Macroecology Lab</h1> ... <h3>About</h3>",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-NO-H1",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/collaborators.md:9",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title.",
      "evidence": "## Collaborations & Initiatives",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-HEADING-NO-H1",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/field-sites.md:10",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: layout supplies H1 from front-matter title.",
      "evidence": "## Field Sites & Long-Term Research",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-LINK-001",
      "wcag": "2.4.4 A",
      "severity": "moderate",
      "location": "_pages/software.md:152",
      "summary": "Bare DOI URL as link text in citation.",
      "fix": "DECLINED: bare DOI link text is the site-wide academic citation convention; the surrounding citation text identifies the destination.",
      "evidence": "https://doi.org/10.1111/2041-210X.12861",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-LINK-AMBIGUOUS",
      "wcag": "2.4.4 AA",
      "severity": "moderate",
      "location": "_pages/collaborators.md:34",
      "summary": "Link text 'details' not descriptive.",
      "fix": "FIXED: changed to 'field-site details'.",
      "evidence": "[details](...#5-aberg--chambasa)",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-LINK-REPEATED",
      "wcag": "2.4.4 A",
      "severity": "moderate",
      "location": "_pages/teaching.md:169",
      "summary": "Repeated 'Slides' link text pointing to different decks.",
      "fix": "FIXED: each of the 8 links now names its deck (e.g. 'Slides: Muy BIEN').",
      "evidence": "8 identical 'Slides' links",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-TABLE-DESCRIPTION",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/teaching.md:29",
      "summary": "Course table lacked a preceding description.",
      "fix": "FIXED: added a lead sentence describing the table.",
      "evidence": "Course | Title",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD041",
      "wcag": "1.3.1 A",
      "severity": "moderate",
      "location": "_pages/about.md:22",
      "summary": "No Markdown H1.",
      "fix": "RESOLVED-NO-CHANGE: the al-folio layout supplies the page H1 from front-matter title.",
      "evidence": "## Predictive Biodiversity Science Across Scales",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-001",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/join.md:28",
      "summary": "En dash in 'climate–trait'.",
      "fix": "DECLINED: correct typography for a compound relationship.",
      "evidence": "climate–trait",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-DASH-NORMALIZATION",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/teaching.md:13",
      "summary": "Em dashes in prose.",
      "fix": "DECLINED: no configured dash preference; site prose style.",
      "evidence": "plant functional ecology — PFTC participants",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-LANGUAGE-JARGON",
      "wcag": "3.1.5 AAA",
      "severity": "minor",
      "location": "_pages/field-sites.md:20",
      "summary": "Specialized terms (censused, stems) without gloss.",
      "fix": "DECLINED: standard forest-plot terminology; AAA-level advisory.",
      "evidence": "originally censused in 1976",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-LANGUAGE-LONG-SENTENCE",
      "wcag": "3.1.5 AAA",
      "severity": "minor",
      "location": "_pages/field-sites.md:207",
      "summary": "Kosñipata sentence over 40 words.",
      "fix": "FIXED: split into two sentences.",
      "evidence": "The core study area...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-LANGUAGE-LONG-SENTENCE",
      "wcag": "3.1.5 AAA",
      "severity": "minor",
      "location": "_pages/field-sites.md:213",
      "summary": "Key-findings sentence list over 40 words.",
      "fix": "DECLINED: semicolon-separated findings list with citations; restructuring risks citation drift; AAA advisory.",
      "evidence": "Key findings include...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-LANGUAGE-LONG-SENTENCE",
      "wcag": "3.1.5 AAA",
      "severity": "minor",
      "location": "_pages/field-sites.md:62",
      "summary": "TransPlant sentence over 40 words.",
      "fix": "FIXED: split into two sentences.",
      "evidence": "The RMBL experiment is part of the broader TransPlant Network...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-PLAIN-001",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/contact.md:15",
      "summary": "'Leaf-level physiology' jargon in caption.",
      "fix": "DECLINED: accurate scientific description; minor advisory.",
      "evidence": "Leaf-level physiology measurements...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-PLAIN-001",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/join.md:85",
      "summary": "Sentence over 40 words.",
      "fix": "DECLINED: PI's own fellowship-interest statement; kept verbatim.",
      "evidence": "I am especially interested in working with prospective fellows...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-PLAIN-002",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/research.md:322",
      "summary": "Sentence over 40 words (284M records).",
      "fix": "FIXED: split into two sentences.",
      "evidence": "The database integrates more than 284 million records...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-PLAIN-002",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/research.md:88",
      "summary": "Sentence over 40 words.",
      "fix": "DECLINED: pre-existing theory prose; splitting would alter meaning; kept.",
      "evidence": "Metabolic Scaling Theory rests on a central insight...",
      "foundBy": [
        "markdown-scanner"
      ]
    },
    {
      "rule": "MD-PLAIN-LANGUAGE",
      "wcag": "n/a",
      "severity": "minor",
      "location": "_pages/teaching.md:41",
      "summary": "PFTC sentence over 40 words.",
      "fix": "FIXED: split into two sentences.",
      "evidence": "The lab co-organizes...",
      "foundBy": [
        "markdown-scanner"
      ]
    }
  ],
  "passed": [
    "Domain 1",
    "Domain 2",
    "Domain 3",
    "Domain 4",
    "Domain 5",
    "Domain 6",
    "Domain 7",
    "Domain 8",
    "Domain 9"
  ],
  "notes": [],
  "counts": {
    "critical": 0,
    "serious": 1,
    "moderate": 24,
    "minor": 11
  },
  "components": [],
  "score": 72,
  "grade": "C",
  "penalty": 64,
  "checks": 45,
  "generated": "2026-12-06",
  "template": "markdown"
}
```
