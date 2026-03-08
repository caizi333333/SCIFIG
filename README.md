# SCI Figure Toolkit

Publication-ready figure quality control for scientific research.

`SCI Figure Toolkit` is a Python toolkit for people who already draw figures with Matplotlib and want a faster way to move from “works” to “submission-ready”.

It focuses on three recurring jobs:

1. apply journal-oriented figure defaults,
2. audit existing plotting code for common problems,
3. reuse layout patterns that appear repeatedly in paper figures.

## What this project is

- a **Matplotlib-first** toolkit for scientific figures,
- a **quality-control layer** for common publication issues,
- a **pattern library** for legends, labels, and panel formatting,
- a **CLI + Python API** project that can be used incrementally.

## What this project is not

- not a GUI figure editor,
- not a complete replacement for Matplotlib,
- not a universal solution for every journal workflow,
- not yet a fully stabilized production package.

Current status: **beta**. The package is usable, but the API and validation coverage are still evolving.

## Core capabilities

### 1. Journal-oriented standards

The toolkit ships with built-in standards for major publication families, including:

- Nature / Nature Communications
- Science / Science Advances
- Cell / Cell Reports
- ACS journals
- RSC journals
- Elsevier journals
- Wiley journals
- IEEE journals
- PNAS
- Custom standards

### 2. Figure auditing

The audit layer is intended to catch common problems before submission, such as:

- redundant legends across subplots,
- non-standard figure size,
- font inconsistency,
- label placement problems,
- accessibility and readability issues.

### 3. Reusable design patterns

The current pattern set includes:

- unified legends for multi-panel figures,
- title annotations,
- inline labels for reference lines,
- smart labels for positive and negative bar values.

## Installation

### From source

```bash
git clone https://github.com/caizi333333/SCIFIG.git
cd SCIFIG
python -m pip install -e .
```

### Development install

```bash
git clone https://github.com/caizi333333/SCIFIG.git
cd SCIFIG
python -m pip install -e ".[dev]"
```

### Requirements

- Python `>= 3.8`
- `matplotlib >= 3.5`
- `numpy >= 1.20`

`PyPI` packaging is planned, but the current reliable path is source installation.

## Quick start

### A. Apply a journal style

```python
from sci_figure_toolkit import set_style, create_figure

set_style("nature")
fig, axes = create_figure(nrows=1, ncols=2, width="double", journal="nature")
```

Use this mode when you are starting a new figure and want the layout to be closer to paper conventions from the beginning.

### B. Audit an existing plotting file

```bash
sci-figure-audit path/to/figure_script.py --journal nature
```

Useful when you already have a plotting script and want a fast quality check before polishing the figure.

### C. Reuse a pattern instead of hand-tuning

```python
from sci_figure_toolkit import UnifiedLegend, InlineLabel

legend = UnifiedLegend.apply(fig, axes, ncol=3)
InlineLabel.add(ax, y=0.9, label="Threshold", position="right")
```

Use this mode when the figure is structurally correct, but the final presentation still feels inconsistent or cluttered.

## Command-line interface

The repository currently exposes one CLI entry point:

```bash
sci-figure-audit --help
```

Supported CLI actions today:

- audit one Python plotting file,
- select a target journal,
- list available journals,
- print a basic report in the terminal.

## Python API overview

Main public imports are grouped into four areas:

### Standards

- `FigureSpec`
- `JournalStandard`
- `get_standard()`
- `list_journals()`
- `register_standard()`

### Styling

- `set_style()`
- `apply_style()`
- `create_figure()`
- `get_figure_size()`

### Auditing

- `FigureAuditor`
- `CodeAuditor`
- `Issue`
- `IssueType`
- `Severity`

### Patterns and utilities

- `UnifiedLegend`
- `TitleAnnotation`
- `InlineLabel`
- `smart_bar_labels()`
- `save_figure()`
- `colorblind_palette()`

## Repository layout

```text
SCIFIG/
├── src/sci_figure_toolkit/   # package source
├── tests/                   # test suite
├── docs/                    # focused documentation and case studies
├── examples/                # example assets and scripts
├── pyproject.toml           # packaging and tool config
└── README.md
```

## Documentation currently included

This repository already includes:

- [Journal standards reference](docs/journal-standards.md)
- [Case studies](docs/case-studies.md)
- visual before/after examples under `docs/images/`

## Typical use cases

This project is a good fit if you want to:

- normalize figure sizing before submission,
- reduce repeated legend and label cleanup work,
- standardize figure style across a paper or thesis,
- audit existing Matplotlib code instead of redrawing by hand,
- keep exported figures editable in a code-driven workflow.

## Development notes

Run the development checks with:

```bash
python -m pip install -e ".[dev]"
pytest
python -m sci_figure_toolkit.cli --help
```

The repository already contains a working package structure, tests, and CLI entry point. Future work should prioritize:

- improving audit coverage,
- stabilizing public API behavior,
- aligning tests with actual implementation,
- adding batch and workflow-oriented tooling.

## Roadmap

Planned or desirable next steps include:

- better batch-processing support,
- stronger automatic fix coverage,
- richer journal presets,
- better documentation around real figure workflows,
- deeper validation for publication-facing figure checks.

## License

MIT License. See [LICENSE](LICENSE).
