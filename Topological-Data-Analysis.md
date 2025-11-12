## About

[[Topological Data Analysis (TDA)|https://en.wikipedia.org/wiki/Topological_data_analysis]] is a mathematical framework that extracts shape-based features from complex, high-dimensional data, revealing structures that traditional statistics might miss. One common approach is the ball method, where data points are covered with overlapping balls of a chosen radius, and their intersections form simplicial complexes that capture the dataset’s topology. By varying the radius and tracking how these complexes evolve, the ball method uncovers persistent features like clusters, loops, or voids that represent meaningful patterns in the data.

## Demo

* [[Getting started]] page explains how to import your data.
* If you want to use sample data, follow steps 0-3 from [[Covid narratives]] to download and import data.
* Let us do a TDA analysis to see the shape of the data.
* parameters to --tdabm are specified as follows: *outcome:varables:radius*

```bash

crispt --inp crisp_input --tdabm relaxed:self_time,sleep_bal,time_dp,travel_time:0.6 --out crisp_input

````markdown
# Topological Data Analysis

## Overview

Topological Data Analysis (TDA), specifically Ball Mapper (TDABM), in CRISP-T examines the geometric structure of high-dimensional numeric data to reveal connectivity, coverage, and local neighborhoods. This structural perspective can substantively enrich grounded theory by contextualizing qualitative categories within a global shape (e.g., identifying regions of outcome instability or dense thematic convergence).

## Implementation (TDABM)

The CLI provides `--tdabm` via `crispt` and visualization via `crispviz --tdabm`:

```bash
crispt --inp crisp_input --tdabm outcome_var:var1,var2,var3:0.6 --out crisp_input
crispviz --inp crisp_input --tdabm --out viz_out/
```

Format: `Y_VAR:X_VARS:RADIUS` where `RADIUS` (default ~0.3) controls ball overlap. Output includes structural metadata and a PNG visualization.

<p align="center">
  <img src="https://github.com/dermatologist/crisp-t/blob/develop/notes/tdabm.jpg" />
</p>

## Sense-making and Triangulation

Grounded theory benefits from TDA by:

* Locating clusters and bridges: transitional balls may host documents with hybrid themes—use semantic search for boundary narratives.
* Highlighting sparsity: regions with few balls can indicate under-theorized conditions needing further qualitative sampling.
* Mapping outcome gradients: color-coded outcomes across the Ball Mapper graph can validate or challenge hypothesized relationships from regression or decision trees.

### Business Example

In subscription analytics, TDABM reveals a narrow pathway connecting high `feature_adoption` to high `renewal_probability`. Documents (user feedback) attached to balls along the path reference "gradual onboarding." This structural corridor supports a theoretical storyline about staged adoption driving retention.

### Medical Example

For a fatigue dataset, a Ball Mapper graph colored by `fatigue_score` shows a cluster of high fatigue where balls share low `sleep_balance` and high `inflammation_marker`. Narratives in these balls emphasize "restless nights" and "persistent swelling," reinforcing a multi-modal explanatory construct.

## Interpretation Workflow

1. Generate TDABM graph and identify high-density or high-outcome regions.
2. Retrieve documents whose IDs fall within selected balls.
3. Compare their topics and sentiments with numeric gradients.
4. Memo structural patterns: e.g., *"Bridge balls show mixed sleep and travel features with narratives about schedule transitions."*

## Limitations

* Choice of radius critically affects topology; sensitivity analysis recommended.
* Ball Mapper captures structure but not causality; integrate with regression or decision tree findings for confirmatory triangulation.

## Future Enhancements

* Automate radius optimization.
* Overlay topic prevalence heatmaps directly onto graph nodes.
* Export ball-document mappings as JSON for programmatic triangulation.

## References

* Rudkin & Dlotko (2024) — TDABM methodology.
* Chazal, F., & Michel, B. (2017). An introduction to Topological Data Analysis: Fundamental and practical aspects for data scientists. ArXiv. https://arxiv.org/abs/1710.04019
* Smith, A. D., Dłotko, P., & Zavala, V. M. (2021). Topological data analysis: concepts, computation, and applications in chemical engineering. Computers & Chemical Engineering, 146, 107202.

## See Also

* [[Getting Started]]
* [[Clustering]]
* [[Predictive Methods]]
* [[Human-Sense-making-and-triangulation|Human Sense-making and triangulation]]
````