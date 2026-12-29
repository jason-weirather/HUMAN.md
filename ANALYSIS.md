# Bioinformatics Analysis Preferences for Jason L Weirather

This document records my working preferences for bioinformatics and scientific data analysis: project organization, notebooks, environments, provenance, batch handling, and visualization. It is a companion to [CODING.md](CODING.md), which covers implementation style and reusable software.

These are preferred defaults. Explicit task instructions and project-specific requirements take precedence. Keep flexible conventions flexible, and distinguish preferences I have expressed from choices that still need to be made for a particular analysis.

## Project folders

I work within a folder for each project. I generally include the year, month, an abbreviated project name, and the stakeholder in its name. A generic example is:

```text
2026_10-Example-Stakeholder/
```

The exact format is flexible. Follow an existing project's naming convention when extending it; use this pattern as a useful starting point for a new project.

## JupyterLab notebooks and workflow stages

JupyterLab notebooks are my normal analysis workspace. Put reasonably separable steps into separate notebooks, using sequential, zero-padded filenames such as `001. Ingest data.ipynb`.

Choose notebook boundaries around meaningful stages such as ingestion, inspection, analysis, and visualization. Keep related small operations together. When adding work to an existing project, follow its numbering and naming conventions.

Keep analysis code in readable notebook cells. I want to see the inputs, transformations, and intermediate results as I work through the analysis. Define small analysis-specific helpers in the notebook. Avoid standalone Python scripts and loose helper modules that hide the work behind a command or import.

When code warrants reuse or becomes too substantial to keep readable in a notebook, develop it as a proper package following [CODING.md](CODING.md). Keep the analysis decisions and calls to the package visible in the notebook.

For exploratory analysis, give me notebook-ready code with visible intermediate results where useful. [Notebook first when exploring](CODING.md#notebook-first-when-exploring) describes how this fits with developing reusable library code.

## Mamba environments

I run my notebooks from mamba environments. `analysis_env` is my usual environment for the vast majority of analysis work.

When creating an environment, give it a name ending in `_env` so I can distinguish it from a project directory. For example, use `example_env` for a project called `example`.

Use a focused environment when specialized software, bioinformatics tools, or unusual dependencies need a different stack. Reuse `analysis_env` when its dependencies fit the task; choose a separate environment for a concrete tool or dependency requirement.

Make it clear which environment a notebook or external command uses. The notebook kernel and any invoked tool should use their intended environments. Follow [Environment choice](CODING.md#environment-choice) for the broader preferences around environment naming and preserving established scientific runtimes.

## Provenance and deidentified downstream work

I generally separate detailed source provenance from downstream analysis using these directories:

| Directory | Role |
| --- | --- |
| `PROVENANCE/` | Detailed source records, original paths and identifiers, and the mapping between source identities and deidentified labels. |
| `PROCESSING/` | Downstream notebooks, working data, and results that use deidentified labels. |

I am comfortable keeping highly detailed information in `PROVENANCE/`. Put ingestion and label-mapping work that needs original source paths or identifiers here, along with the records needed to trace those sources.

Carry out downstream work in `PROCESSING/` using consistent deidentified labels. Use those labels in joins, tables, filenames, figures, and notebook output. Keep the lookup back to original identities in `PROVENANCE/`.

Keep identifying source details within that boundary. A source path or original identifier can also appear in a DataFrame column, saved cell output, tool log, or output metadata; account for those when preparing material for downstream work.

Keep downstream provenance concise. Retain the scientific context needed to understand a result, such as units, methods, relevant parameters, and deidentified input labels. Detailed source traceability belongs in `PROVENANCE/`. The existing [Scientific provenance and reproducibility](CODING.md#scientific-provenance-and-reproducibility) guidance still applies.

For illustration, the following could live under a generic project folder. These filenames, file formats, and stage boundaries are examples:

| Example path | Purpose |
| --- | --- |
| `PROVENANCE/001. Ingest data.ipynb` | Read source data, establish deidentified labels, and prepare downstream inputs. |
| `PROVENANCE/source_labels.tsv` | Keep the relationship between original identities and downstream labels. |
| `PROCESSING/002. Inspect data.ipynb` | Inspect the prepared data using deidentified labels. |
| `PROCESSING/003. Analyze measurements.ipynb` | Carry out the analysis. |
| `PROCESSING/004. Plot results.ipynb` | Make figures from the downstream results. |

## Batch correction and annotation

I like well-normalized signal data and welcome batch correction when it improves comparability or enables the analysis. I do not treat signal-level batch correction as a prerequisite for every analysis.

When the same biological populations or structures can be reliably identified within each batch, I am comfortable annotating the batches independently using consistent biological definitions and then combining comparable downstream measurements. For example, differences in cytometry marker intensities between batches may be easier to accommodate during cell population annotation than through signal-level correction. The resulting population frequencies may be comparable even when the underlying marker intensities are not.

In these cases, retain batch labels and perform a post-annotation assessment of batch effects on the measurements and scientific contrasts that matter to the study. If meaningful batch-associated bias remains, address it at the appropriate stage of the analysis. Consider the magnitude and uncertainty of any differences, rather than treating a non-significant batch association as proof of comparability. Keep the approach as simple as the scientific question permits.

## Visualization

### Plotting libraries

My preference order is:

1. **plotnine**, using its ggplot syntax.
2. **`matplotlib.pyplot`**.
3. **seaborn**.

Use whichever tool the figure needs, including another library when appropriate. When a figure can be expressed nicely in plotnine, that is my first choice.

In analysis notebooks, I generally use `from plotnine import *` to bring in the ggplot tools. This is an intentional notebook preference; preserve the readable, layered ggplot syntax.

### Color palettes

I often change the default colors and use [ColorBrewer2](https://colorbrewer2.org/) to choose palettes. Choose a palette that suits the figure or project. There is no single palette that should become my permanent default.

Plotnine's [`scale_color_brewer`](https://plotnine.org/reference/scale_color_brewer.html) supports named ColorBrewer palettes. The example below uses `Set2` only to demonstrate the pattern.

### Larger, more visible dots in legends

For dot plots with a categorical legend, I generally like the legend's colored dots to be larger and easier to see. Use [`guide_legend(override_aes=...)`](https://plotnine.org/reference/guide_legend.html) through `guides` to adjust the legend symbols independently of the plotted points.

Here is a small synthetic example. The particular palette, sizes, and opacity values are illustrative:

```python
import pandas as pd
from plotnine import *

points = pd.DataFrame(
    {
        "x": [1, 2, 3, 1, 2, 3],
        "y": [1.1, 1.8, 2.5, 1.6, 2.4, 3.2],
        "group": ["Group A"] * 3 + ["Group B"] * 3,
    }
)

plot = (
    ggplot(points, aes("x", "y", color="group"))
    + geom_point(size=1.3, alpha=0.6)
    + scale_color_brewer(type="qual", palette="Set2")
    + guides(color=guide_legend(override_aes={"size": 4, "alpha": 1}))
    + labs(x="Synthetic x", y="Synthetic y", color="Group")
)
plot
```

The color-legend dots are larger and fully opaque, while the plotted points retain their configured size and transparency. When the relevant legend represents `fill`, apply the override to `fill`. Preserve the meaning of any other mapped aesthetics when choosing overrides.

## Growing this guide

This is a record of my workflow, scientific analysis, and visualization preferences. Expand it with choices I express or confirm, and revise the affected guidance when those choices become clearer.

Statistical tests, model choices, multiple-testing policies, and similar scientific decisions depend on the question and data. Do not turn one project's choices into universal personal defaults or fill gaps in this guide with conventional advice attributed to me.
