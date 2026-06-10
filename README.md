# Academic Slide Minimalist

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-2F6FAE)](academic-slide-minimalist/SKILL.md)

A source-grounded Codex skill for building clear academic presentations, thesis defenses, journal clubs, literature reports, scientific project decks, and engineering competition presentations.

`Academic Slide Minimalist` prioritizes scientific accuracy, evidence traceability, controlled information density, and presentation-ready narrative structure. It is designed for workflows where slides must be visually restrained but technically rigorous.

## What This Skill Does

- Reads papers and supplementary information before designing slides.
- Builds a paper logic tree, terminology table, evidence map, and figure-source manifest.
- Derives project-specific navigation instead of forcing every paper into the same outline.
- Controls slide density for classroom presentations and oral defenses.
- Uses real figures from papers or user-provided sources instead of inventing scientific results.
- Supports literature reports, thesis defenses, journal clubs, project reports, and competition decks.
- Plans speaker notes, likely questions, backup slides, and delivery packages.
- Diagnoses and repairs existing decks without automatically rebuilding everything.
- Audits slide order, figure readability, evidence strength, style consistency, and presentation readiness.

## Core Principles

### 1. Clear Before Beautiful

Every slide should make one defensible claim. Layout and decoration serve the scientific argument.

### 2. Real Scientific Figures Only

The skill forbids fabricated microscopy images, spectra, molecular structures, mechanisms, experimental charts, tables, and other scientific results.

Allowed figure operations are deterministic:

- crop;
- resize;
- align;
- mask margins;
- add short labels;
- add simple arrows, lines, boxes, or callouts.

### 3. Evidence Before Layout

For paper-to-PPT tasks, the workflow first identifies:

```text
background -> unresolved problem -> strategy -> methods -> evidence
-> performance/application -> limitations -> conclusion
```

Only then does it define slide order and visual composition.

### 4. Adaptive Navigation

The section labels come from the paper's actual logic. A mechanism-heavy paper, a clinical study, and an engineering project should not share one rigid navigation bar.

### 5. Defense-Friendly Density

Slides are designed to be explainable aloud. Dense methods, full tables, secondary controls, and likely Q&A material can be moved to backup slides.

## Repository Structure

```text
academic-slide-minimalist/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── academic-slide-minimalist/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── paper-to-ppt-workflow.md
        ├── research-project-report-density.md
        ├── adaptive-navigation.md
        ├── quality-gates.md
        └── ...
```

The installable skill is the nested `academic-slide-minimalist/` directory.

## Installation

### Windows PowerShell

```powershell
git clone https://github.com/bushiAgoni/academic-slide-minimalist.git

$destination = Join-Path $HOME ".codex\skills\academic-slide-minimalist"
New-Item -ItemType Directory -Force -Path (Split-Path $destination) | Out-Null
Copy-Item -Recurse -Force `
  ".\academic-slide-minimalist\academic-slide-minimalist" `
  $destination
```

### macOS or Linux

```bash
git clone https://github.com/bushiAgoni/academic-slide-minimalist.git
mkdir -p ~/.codex/skills
cp -R academic-slide-minimalist/academic-slide-minimalist \
  ~/.codex/skills/academic-slide-minimalist
```

Restart or refresh Codex after installation so the skill can be discovered.

## How to Invoke It

The skill's display name is **Academic Slide Minimalist**. Its invocation name is:

```text
$academic-slide-minimalist
```

You can explicitly invoke it, or describe a matching academic presentation task and allow Codex to select it.

## Usage Examples

### Literature Report from a Paper

```text
Use $academic-slide-minimalist to read this paper and its supplementary
information, then create a 25-slide Chinese journal-club presentation.
Use only figures from the supplied PDFs, include a figure-source manifest,
and prepare speaker notes and likely questions.
```

### Thesis Defense

```text
Use $academic-slide-minimalist to redesign my thesis-defense deck.
Keep the existing scientific results, improve the narrative, reduce text
density, and add backup slides for methods and ablation studies.
```

### Engineering or Competition Project Report

```text
Use $academic-slide-minimalist to create a 16:9 competition-defense deck
for this medical engineering project. Organize it as background, problem,
solution, hardware, algorithm, validation, limitations, and outlook.
```

### Learn from a Reference PPT

```text
Use $academic-slide-minimalist. Treat the attached PPT only as a visual and
rhythm reference. Adapt its navigation to the new paper and do not reuse its
scientific figures or conclusions.
```

### Diagnose an Existing Deck

```text
Use $academic-slide-minimalist to audit this PPT. Classify each slide as:
A - must redraw, B - local repair, or C - keep. Check evidence strength,
figure readability, information density, slide order, and speaker readiness.
```

### Short Deck with Strict Source Control

```text
Use $academic-slide-minimalist to make three slides for a classroom report.
All microscopy, SEM, fluorescence, experimental, and graphical-abstract
images must be cropped from the provided PDFs. Do not use web or AI images.
```

## Recommended Input

For a complete paper-to-PPT workflow, provide:

- the main paper PDF;
- supplementary information, if available;
- an optional sample deck or template;
- desired slide count or speaking duration;
- audience and event type;
- language and output format;
- any constraints on figures, fonts, citations, or editability.

If a required source is missing, the skill instructs the agent to state the limitation instead of pretending it was read.

## Typical Workflow

1. Read the main paper and supplementary information.
2. Build the logic tree and terminology table.
3. Create the main-paper/SI crosswalk.
4. Build the figure-source manifest.
5. Select an evidence-chain pattern for the scientific domain.
6. Derive adaptive navigation and the deck-order map.
7. Write one claim and one page brief per slide.
8. Generate or assemble the deck from real source figures.
9. Add speaker notes, backup slides, and question preparation.
10. Run quality gates and final render audits.

For maximum-quality tasks, the skill maintains traceable planning artifacts such as:

```text
paper_logic_tree.md
terminology_table.md
main_si_crosswalk.md
figure_source_manifest.md
adaptive_navigation_plan.md
deck_order_map.md
slide_outline.md
page_briefs.md
speaker_notes.md
quality_check_report.md
```

## Important Copyright Note

This public repository does not include the original private sample literature-report PPT because that deck contains third-party scientific figures and article content.

To reproduce a particular visual style, upload a reference PPT during your Codex task. The skill will use it only as a style and structure reference unless you explicitly authorize content reuse.

You are responsible for having permission to use and redistribute papers, figures, templates, logos, fonts, and other source materials supplied to the agent.

## Customization

Useful reference files include:

- [`research-project-report-density.md`](academic-slide-minimalist/references/research-project-report-density.md): information-density and defense-readiness rules;
- [`adaptive-navigation.md`](academic-slide-minimalist/references/adaptive-navigation.md): project-specific navigation design;
- [`paper-to-ppt-workflow.md`](academic-slide-minimalist/references/paper-to-ppt-workflow.md): complete paper-to-deck workflow;
- [`quality-gates.md`](academic-slide-minimalist/references/quality-gates.md): final scientific and visual checks;
- [`speaker-notes-template.md`](academic-slide-minimalist/references/speaker-notes-template.md): presentation notes and transitions;
- [`question-prep.md`](academic-slide-minimalist/references/question-prep.md): defense-question preparation.

Edit these references to adapt the skill to your institution, preferred language, slide system, or review process.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Please do not submit copyrighted paper figures, publisher PDFs, confidential decks, private datasets, credentials, or personally identifying information.

## License

The skill instructions and original reference documents in this repository are released under the [MIT License](LICENSE).

The license does not grant rights to third-party materials processed with the skill.

