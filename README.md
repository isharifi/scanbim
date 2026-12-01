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
  <img src="media/paper/overview.png" alt="Conceptual organization of the study, showing global and object-conditioned prompting, hybrid visualization, and distributional evaluation" width="100%">
</p>

<p align="center"><em>Figure 1. Conceptual organization of the study. Methods A and B use the same OpenScene checkpoint and input-processing configuration. Provided ground-truth SpatialLM-format annotations define element regions and classes. Global and object-conditioned queries produce point labels for element- and class-level analyses of consistency, heuristic-reference compatibility, and stability. The hybrid view combines global coverage with object-conditioned refinement.</em></p>

## Overview

Material information is important for enriching as-is building representations and supporting the assessment of existing buildings at renovation, deconstruction, and end of life. However, raw indoor point clouds do not explicitly provide material attributes, and independently verified material annotations remain scarce.

This study investigates how structured architectural and object information can guide open-vocabulary material pseudo-labeling. It compares global material prompting with object-conditioned prompting under the same pretrained OpenScene configuration, using provided ground-truth SpatialLM-format element regions and classes.

The research question is how structured object context affects pseudo-label consistency and semantic plausibility relative to global material prompting. The resulting material assignments are model-generated hypotheses about visible surface materials, not verified material annotations.

The workflow establishes an intermediate step toward material-aware semantic enrichment for subsequent Scan-to-BIM and existing-building applications.

## Interactive 3D demo

<p align="center">
  <a href="https://isharifi.github.io/scanbim/"><strong>Launch the interactive ScanBIM viewer</strong></a>
</p>

The browser-based explorer allows readers to inspect a selected indoor point cloud and switch between the following representations. The current gallery presents one selected experimental scene. No local installation or GPU inference is required to use the viewer.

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

### Qualitative scene-level results

The manuscript's development-stage scene examples illustrate the differences in spatial coverage. Global prompting can produce fragmented labels across semantically unrelated surfaces; object conditioning yields more coherent patterns within structured regions. The hybrid view preserves scene-wide coverage while introducing local refinement.

<table>
  <thead><tr><th>Representation</th><th>Scene 1</th><th>Scene 2</th><th>Scene 3</th><th>Scene 4</th></tr></thead>
  <tbody>
    <tr>
      <th>Original RGB</th>
      <td><a href="media/paper/living3-o.png"><img src="media/paper/living3-o.png" alt="Scene 1, Original RGB" width="100%"></a></td>
      <td><a href="media/paper/living-o.png"><img src="media/paper/living-o.png" alt="Scene 2, Original RGB" width="100%"></a></td>
      <td><a href="media/paper/living2-o.png"><img src="media/paper/living2-o.png" alt="Scene 3, Original RGB" width="100%"></a></td>
      <td><a href="media/paper/bathroom-o.png"><img src="media/paper/bathroom-o.png" alt="Scene 4, Original RGB" width="100%"></a></td>
    </tr>
    <tr>
      <th>Method A</th>
      <td><a href="media/paper/living3-a.png"><img src="media/paper/living3-a.png" alt="Scene 1, Method A" width="100%"></a></td>
      <td><a href="media/paper/living-a.png"><img src="media/paper/living-a.png" alt="Scene 2, Method A" width="100%"></a></td>
      <td><a href="media/paper/living2-a.png"><img src="media/paper/living2-a.png" alt="Scene 3, Method A" width="100%"></a></td>
      <td><a href="media/paper/bathroom-a.png"><img src="media/paper/bathroom-a.png" alt="Scene 4, Method A" width="100%"></a></td>
    </tr>
    <tr>
      <th>Method B</th>
      <td><a href="media/paper/living3-b.png"><img src="media/paper/living3-b.png" alt="Scene 1, Method B" width="100%"></a></td>
      <td><a href="media/paper/living-b.png"><img src="media/paper/living-b.png" alt="Scene 2, Method B" width="100%"></a></td>
      <td><a href="media/paper/living2-b.png"><img src="media/paper/living2-b.png" alt="Scene 3, Method B" width="100%"></a></td>
      <td><a href="media/paper/bathroom-b.png"><img src="media/paper/bathroom-b.png" alt="Scene 4, Method B" width="100%"></a></td>
    </tr>
    <tr>
      <th>Hybrid</th>
      <td><a href="media/paper/living3-h.png"><img src="media/paper/living3-h.png" alt="Scene 1, Hybrid" width="100%"></a></td>
      <td><a href="media/paper/living-h.png"><img src="media/paper/living-h.png" alt="Scene 2, Hybrid" width="100%"></a></td>
      <td><a href="media/paper/living2-h.png"><img src="media/paper/living2-h.png" alt="Scene 3, Hybrid" width="100%"></a></td>
      <td><a href="media/paper/bathroom-h.png"><img src="media/paper/bathroom-h.png" alt="Scene 4, Hybrid" width="100%"></a></td>
    </tr>
    <tr>
      <th>SpatialLM classes</th>
      <td><a href="media/paper/living3-s.png"><img src="media/paper/living3-s.png" alt="Scene 1, SpatialLM classes" width="100%"></a></td>
      <td><a href="media/paper/living-s.png"><img src="media/paper/living-s.png" alt="Scene 2, SpatialLM classes" width="100%"></a></td>
      <td><a href="media/paper/living2-s.png"><img src="media/paper/living2-s.png" alt="Scene 3, SpatialLM classes" width="100%"></a></td>
      <td><a href="media/paper/bathroom-s.png"><img src="media/paper/bathroom-s.png" alt="Scene 4, SpatialLM classes" width="100%"></a></td>
    </tr>
  </tbody>
</table>

<p align="center"><em>Figure 2. Illustrative development-stage scene views. Columns correspond to four scenes; rows show original point-cloud appearance, Method A, Method B, the hybrid representation, and provided SpatialLM-format class annotations. Unassigned areas in the Method B display may retain their original RGB appearance. These illustrations explain spatial coverage and composition separately from the 20k quantitative analysis.</em></p>

### Spatial ambiguity at element boundaries

The window-curtain example illustrates geometric overlap and ambiguity at element boundaries. Closely spaced and partially occluding surfaces can contribute overlapping point support to an annotated region.

<table>
  <thead><tr><th>Exterior-facing view</th><th>Interior-facing view</th></tr></thead>
  <tbody><tr>
    <td><a href="media/paper/exterior.png"><img src="media/paper/exterior.png" alt="Window and curtain overlap, exterior-facing view" width="100%"></a></td>
    <td><a href="media/paper/interior.png"><img src="media/paper/interior.png" alt="Window and curtain overlap, interior-facing view" width="100%"></a></td>
  </tr></tbody>
</table>

<p align="center"><em>Figure 3. Illustrative window-curtain overlap viewed from opposite sides. The green rectangle denotes the annotated window region. Closely spaced and partially occluding surfaces complicate the separation of curtain fabric, glazing, and frame materials within geometric regions.</em></p>

Explore these types of spatial behavior in the [interactive 3D demo](https://isharifi.github.io/scanbim/). The gallery and development-stage illustrations complement, but do not constitute, the 20,000-observation statistical analysis.

### Object-class material distributions

The two plots show material pseudo-label fractions within annotated element regions for the same 20 selected semantic classes in the 20,000-observation evaluation. The methods share the evaluation population, selected class order, material colours and fraction scale.

<p align="center">
  <a href="media/paper/method-a-distributions.pdf"><img src="media/paper/method-a-distributions.png" alt="Stacked material pseudo-label distributions for Method A across 20 selected semantic classes" width="100%"></a>
</p>

<p align="center"><em>Figure 4. Material distributions from Method A using global material prompting.</em> [<a href="media/paper/method-a-distributions.pdf">Original PDF</a>]</p>

<p align="center">
  <a href="media/paper/method-b-distributions.pdf"><img src="media/paper/method-b-distributions.png" alt="Stacked material pseudo-label distributions for Method B across the same 20 selected semantic classes" width="100%"></a>
</p>

<p align="center"><em>Figure 5. Material distributions from Method B using relational prompts and class-specific material candidate sets.</em> [<a href="media/paper/method-b-distributions.pdf">Original PDF</a>]</p>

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

<p align="center">
  <img src="media/paper/heuristic-reference.png" alt="Specified heuristic material reference distributions for the same 20 semantic classes" width="100%">
</p>

<p align="center"><em>Figure 6. Specified heuristic material reference distributions for the same 20 classes and class order as Figures 4 and 5. The distributions encode typical relationships between object classes and materials and provide a common semantic reference for both methods. They are not measured material compositions of the evaluated instances.</em></p>

| Metric | Method A | Method B |
| --- | ---: | ---: |
| Prior JSD similarity | 0.537 | **0.780** |
| Prior L1 similarity | 0.403 | **0.610** |
| Plausible material mass | 0.518 | **0.949** |
| Prior dominant-material match | 0.284 | **0.453** |

These scores compare predictions with class-specific heuristic expectations rather than measured material compositions.

### Repeatability across observation subsets

The comparative ordering persists across the three evaluation sizes. At the two smaller sizes, the reported measures summarize repeated selections from the completed predictions rather than new inference runs.

<p align="center">
  <a href="media/paper/distribution-repeatability.pdf"><img src="media/paper/distribution-repeatability.png" alt="Class-distribution JSD and dominant-material retention across disjoint subsets of 200 or 2,000 observations" width="100%"></a>
</p>

<p align="center"><em>Figure 7. Repeatability between two disjoint observation-ID subsets of 200 or 2,000 observations each. Lines show medians over 100 subset-pair repetitions; bands show the 2.5th to 97.5th percentiles. Within each subset, class distributions pool point counts; comparisons between common classes receive equal weight.</em> [<a href="media/paper/distribution-repeatability.pdf">Original PDF</a>]</p>

| Observations per disjoint subset | Mean class JSD A | Mean class JSD B | Dominant-material retention A | Dominant-material retention B |
| ---: | ---: | ---: | ---: | ---: |
| 200 | 0.077 | **0.042** | 0.738 | **0.845** |
| 2,000 | 0.045 | **0.025** | 0.812 | **0.909** |

Values are medians over 100 subset-pair repetitions. Disjoint observation identifiers do not guarantee disjoint parent scenes.

### Computational runtime

A separate steady-state inference comparison uses 250 randomly selected observations on an NVIDIA A10 GPU with 24 GB of memory. The timing excludes initial model loading and text embedding preparation, including generation and caching of object-specific embeddings.

| Runtime metric (seconds per observation) | Method A | Method B |
| --- | ---: | ---: |
| Mean inference time | 0.1256 | 0.5321 |
| Standard deviation | 0.0502 | 0.3619 |
| Median inference time | 0.1116 | 0.4191 |
| 95th percentile | 0.2390 | 1.4197 |
| Mean OpenScene feature extraction | 0.1218 | 0.1210 |
| Mean material processing | 0.0038 | 0.4111 |

Method B requires approximately 4.24 times the mean inference time of Method A, with the additional runtime concentrated in material processing.

### Multi-candidate robustness

After excluding seven single-candidate classes, 88 represented labels and 348,860 elements remain. Method B retains higher dominant-material agreement (0.859 versus 0.816), lower instance-to-class JSD (0.078 versus 0.126), and higher prior L1 similarity (0.579 versus 0.398). The reduced gaps illustrate the influence of candidate restriction while showing that the observed ordering is not confined to single-candidate classes.

<p align="center">
  <a href="media/paper/multi-candidate-consistency.pdf"><img src="media/paper/multi-candidate-consistency.png" alt="Multi-candidate consistency metrics at 200, 2,000 and 20,000 observations" width="100%"></a>
</p>

<p align="center"><em>Figure 8. Multi-candidate consistency at three observation counts using the point-weighted definitions of the main analysis. Lines show medians across 100 selections at 200 and 2,000 observations and the complete-cohort value at 20,000. Bands describe the 2.5th to 97.5th percentiles across the smaller selections; the full-cohort endpoint is evaluated once.</em> [<a href="media/paper/multi-candidate-consistency.pdf">Original PDF</a>]</p>

<p align="center">
  <a href="media/paper/multi-candidate-prior.pdf"><img src="media/paper/multi-candidate-prior.png" alt="Heuristic-reference alignment after excluding single-candidate classes" width="100%"></a>
</p>

<p align="center"><em>Figure 9. Heuristic-reference alignment after excluding single-candidate classes. Predicted class distributions pool point counts; metric values are subsequently averaged equally across represented classes. The median-and-percentile convention matches Figure 8. The comparison concerns compatibility with the specified reference rather than independently verified material accuracy.</em> [<a href="media/paper/multi-candidate-prior.pdf">Original PDF</a>]</p>

## Interpretation and limitations

The findings characterize material pseudo-label organization, compatibility with a heuristic reference, and repeatability within the selected synthetic population. They do not establish verified material-label accuracy or generalization to real buildings. Candidate restriction and reference definitions both encode domain knowledge. Controlled prompt/candidate ablations, independent material annotations, predicted structured regions and real-scan evaluation remain important directions for further work.

## Research resources

- [Interactive visualization](https://isharifi.github.io/scanbim/)
- [OpenScene](https://github.com/pengsongyou/openscene)
- [SpatialLM-Dataset](https://huggingface.co/datasets/manycore-research/SpatialLM-Dataset)

This repository presents the research and visualization resources. The complete experimental implementation and manuscript are not distributed here at this stage.

## Citation

Iman Sharifirad, Carl Peter Leslie Schultz, and Aliakbar Kamari. *Open-Vocabulary Material Pseudo-Labeling of Indoor Point Clouds Using Structured Object Context.*

Formal publication details and a DOI will be added when available.

## Acknowledgments

This study builds on OpenScene (Peng et al.) and SpatialLM / SpatialLM-Dataset (Mao et al.). The visualizer displays model-generated material pseudo-labels on sampled SpatialLM point clouds. See the [dataset page](https://huggingface.co/datasets/manycore-research/SpatialLM-Dataset) and its license for source-data terms.

The project page is maintained as a research companion to the manuscript.
