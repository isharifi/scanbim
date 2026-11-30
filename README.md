<h1 align="center">Open-Vocabulary Material Pseudo-Labeling of Indoor Point Clouds Using Structured Object Context</h1>

<p align="center">
  <strong>Iman Sharifirad</strong><sup>1</sup> &nbsp;·&nbsp;
  <strong>Carl Peter Leslie Schultz</strong><sup>2</sup> &nbsp;·&nbsp;
  <strong>Aliakbar Kamari</strong><sup>1</sup>
</p>

<p align="center">
  <sup>1</sup>Aalborg University, Denmark &nbsp;·&nbsp; <sup>2</sup>Aarhus University, Denmark
</p>

<p align="center">
  <a href="https://isharifi.github.io/scanbim/"><strong>Interactive 3D Demo</strong></a> &nbsp;|&nbsp;
  <a href="#methodology">Methodology</a> &nbsp;|&nbsp;
  <a href="#results">Results</a> &nbsp;|&nbsp;
  <a href="#citation">Citation</a>
</p>

<p align="center">
  <img src="media/workflow.svg" alt="Overview of the structured material pseudo-labeling workflow" width="100%">
</p>

<p align="center"><em>Study workflow, adapted from Figure 1 of the manuscript.</em></p>

## Overview

Material information is important for enriching as-is building representations and supporting the assessment of existing buildings at renovation, deconstruction, and end of life. However, raw indoor point clouds do not explicitly provide material attributes, and independently verified material annotations remain scarce.

This study investigates how structured architectural and object information can guide open-vocabulary material pseudo-labeling. It compares global material prompting with object-conditioned prompting under the same pretrained OpenScene configuration, using provided SpatialLM-format element regions and classes.

The research question is how structured object context affects pseudo-label consistency and semantic plausibility relative to global material prompting. The resulting material assignments are model-generated hypotheses about visible surface materials, not verified material annotations.

The workflow establishes an intermediate step toward material-aware semantic enrichment for subsequent Scan-to-BIM and existing-building applications.

## Interactive 3D demo

<p align="center">
  <a href="https://isharifi.github.io/scanbim/"><strong>Launch the interactive ScanBIM viewer</strong></a>
</p>

The browser-based explorer allows readers to inspect selected indoor point clouds and switch between the following representations. The current gallery contains 25 experimental scenes. No local installation or GPU inference is required to use the viewer.

| View | Description |
| --- | --- |
| Original RGB | Original point-cloud appearance |
| Method A | Global material pseudo-labels over the processed scene |
| Method B | Object-conditioned pseudo-labels within annotated structured regions |
| Hybrid | Global coverage with object-conditioned labels replacing global labels in annotated regions |

Rotate, zoom and pan the scene, change the displayed point size, switch visualization modes, enter fullscreen, or save screenshots. Use keys 1, 2, 3 and 4 to switch modes. The viewer omits unassigned points in Method B; the manuscript's qualitative figures may instead retain the original RGB appearance in those areas. The current web assets were exported for interactive display, and some are subsampled.

The hybrid representation is a composition of Methods A and B, not a third independently evaluated inference method.

## Methodology

Both strategies use XYZRGB point clouds and the same pretrained [OpenScene](https://github.com/pengsongyou/openscene) checkpoint and input-processing configuration. The eight visible-material categories are **wood, metal, concrete, glass, plastic, fabric, plasterboard, and tile**.

**Method A: Global material prompting.** Each processed point is compared against the full eight-material vocabulary in the shared point-text embedding space. The resulting labels cover the processed scene without conditioning on element identity.

**Method B: Object-conditioned prompting.** Provided SpatialLM-format architectural and object annotations establish spatial regions and element classes. Points extracted from those regions are evaluated with relational prompts of the form `<object class> made of <material>`, using class-specific candidate-material sets. The approach reuses dense scene-level features across element queries. A SpatialLM model is not run to predict the regions in this experiment.

**Hybrid representation.** Method A provides global scene coverage, and Method B replaces labels within structured regions. No additional inference is involved.

Point-level assignments are aggregated into element and point-pooled class material distributions. Evaluation separates internal consistency from compatibility with a specified heuristic material reference. The prediction candidate sets and evaluation reference sets are distinct, but both encode object-material knowledge.

## Experimental setup

| Item | Evaluation population |
| --- | ---: |
| Matched room-level observations | 20,000 |
| Distinct parent-scene identifiers | 10,135 |
| Evaluated structured elements | 374,647 |
| Represented semantic class labels | 95 |
| Visible-material categories | 8 |
| Repeated evaluation sizes | 200, 2,000, 20,000 |

The population uses synthetic indoor point clouds from [SpatialLM-Dataset](https://huggingface.co/datasets/manycore-research/SpatialLM-Dataset), restricted to configuration 0 (eight panoramic views). The completed predictions were evaluated at three observation counts. Smaller cohorts use 100 matched nested random selections from the fixed population; the full 20,000-observation endpoint is evaluated once. Separate comparisons between disjoint observation-ID subsets examine repeatability.

The matched Method A/B inference runs were executed using NVIDIA A40 GPUs on AAU AI Cloud, with Slurm and a Singularity software environment. Subsequent evaluation-scale analysis reuses the saved predictions and does not require retraining or additional model inference.

## Results

<p align="center">
  <img src="media/results.svg" alt="Comparison of the eight reported consistency and heuristic alignment metrics at 20,000 observations" width="100%">
</p>

<p align="center"><em>Visualization of the reported full-cohort values in Tables 2 and 3 of the manuscript. These measures are not material accuracy scores.</em></p>

### Internal consistency

The study uses point-weighted concentration and element-to-class agreement measures. Object conditioning produces more concentrated class distributions and closer agreement between elements and the corresponding class patterns.

| Metric | Method A | Method B |
| --- | ---: | ---: |
| Top-1 material fraction (higher) | 0.685 | **0.806** |
| Dominant-material agreement (higher) | 0.790 | **0.875** |
| Normalized entropy (lower) | 0.459 | **0.258** |
| Instance-to-class JSD (lower) | 0.131 | **0.069** |

### Heuristic reference alignment

Reference compatibility is evaluated by equally averaging class-level comparisons, using point-pooled predicted distributions.

| Metric | Method A | Method B |
| --- | ---: | ---: |
| Prior JSD similarity | 0.537 | **0.780** |
| Prior L1 similarity | 0.403 | **0.610** |
| Plausible material mass | 0.518 | **0.949** |
| Prior dominant-material match | 0.284 | **0.453** |

These scores compare predictions with class-specific heuristic expectations rather than measured material compositions.

### Repeatability and candidate-space robustness

The comparative ordering persists across the three evaluation sizes. At the two smaller sizes, the reported measures summarize repeated selections from the completed predictions rather than new inference runs.

| Observations per disjoint subset | Mean class JSD A | Mean class JSD B | Dominant-material retention A | Dominant-material retention B |
| ---: | ---: | ---: | ---: | ---: |
| 200 | 0.077 | **0.042** | 0.738 | **0.845** |
| 2,000 | 0.045 | **0.025** | 0.812 | **0.909** |

Values are medians over 100 subset-pair repetitions. Disjoint observation identifiers do not guarantee disjoint parent scenes.

After excluding seven single-candidate classes, 88 represented labels and 348,860 elements remain. Method B retains higher dominant-material agreement (0.859 versus 0.816), lower instance-to-class JSD (0.078 versus 0.126), and higher prior L1 similarity (0.579 versus 0.398). The reduced gaps illustrate the influence of candidate restriction while showing that the observed ordering is not confined to single-candidate classes.

### Qualitative interpretation

The manuscript's development-stage scene examples illustrate the differences in spatial coverage. Global prompting can produce fragmented labels across semantically unrelated surfaces; object conditioning yields more coherent patterns within structured regions. The hybrid view preserves scene-wide coverage while introducing local refinement. The window-curtain example illustrates geometric overlap and ambiguity at element boundaries.

Explore these types of spatial behavior in the [interactive 3D demo](https://isharifi.github.io/scanbim/). The gallery and development-stage illustrations complement, but do not constitute, the 20,000-observation statistical analysis.

## Interpretation and limitations

The findings characterize material pseudo-label organization, compatibility with a heuristic reference, and repeatability within the selected synthetic population. They do not establish verified material-label accuracy or generalization to real buildings. Candidate restriction and reference definitions both encode domain knowledge. Controlled prompt/candidate ablations, independent material annotations, predicted structured regions and real-scan evaluation remain important directions for further work.

## Research resources

- [Interactive visualization](https://isharifi.github.io/scanbim/)
- [Viewer source and export utilities](https://github.com/isharifi/isharifi.github.io/tree/main/scanbim)
- [OpenScene](https://github.com/pengsongyou/openscene)
- [SpatialLM-Dataset](https://huggingface.co/datasets/manycore-research/SpatialLM-Dataset)

This repository presents the research and visualization resources. The complete experimental implementation and manuscript are not distributed here at this stage.

## Citation

Iman Sharifirad, Carl Peter Leslie Schultz, and Aliakbar Kamari. *Open-Vocabulary Material Pseudo-Labeling of Indoor Point Clouds Using Structured Object Context.*

Formal publication details and a DOI will be added when available.

## Acknowledgments

This study builds on OpenScene (Peng et al.) and SpatialLM / SpatialLM-Dataset (Mao et al.). The visualizer displays model-generated material pseudo-labels on sampled SpatialLM point clouds. See the [dataset page](https://huggingface.co/datasets/manycore-research/SpatialLM-Dataset) and its license for source-data terms.

The project page is maintained as a research companion to the manuscript.
