# OMA roadmap

Ideas and plans for the [OMA book](https://microbiome.github.io/OMA/). Topics are
listed in the order of the book. Open issues that were moved here link back to
the original issue.

**Contents**

- [Contents to add](#contents-to-add)
  - [Data and containers](#data-and-containers)
  - [Alpha diversity](#alpha-diversity)
  - [Community similarity](#community-similarity)
  - [Clustering and embeddings](#clustering-and-embeddings)
  - [Differential abundance](#differential-abundance)
  - [Phylogenetic trees](#phylogenetic-trees)
  - [Multi-omics](#multi-omics)
  - [Time series](#time-series)
  - [Prospective analysis](#prospective-analysis)
  - [Probabilistic workflows](#probabilistic-workflows)
  - [Sample size and power](#sample-size-and-power)
  - [Machine learning](#machine-learning)
  - [Quantitative microbiome profiling](#quantitative-microbiome-profiling)
  - [Visualization](#visualization)
  - [Resistome](#resistome)
  - [Study designs and other topics](#study-designs-and-other-topics)
- [Tools to review](#tools-to-review)
- [Support in external packages](#support-in-external-packages)
- [Comparison points](#comparison-points)
- [Training material](#training-material)
- [Tasks](#tasks)
- [Manuscript](#manuscript)

# Contents to add

## Data and containers

- [qiitr](https://github.com/yutannihilation/qiitr/issues): add support for
  data retrieval and analysis from QIITA.
- Systematic comparison of TreeSE and phyloseq: main differences and
  similarities, pros and cons of each, conversion, and MAE for combining data.
  Speed comparisons?
- Walkthrough to TreeSE from the microbiome perspective? First review the
  resources in other sources, including SE, TreeSE, SCE, OSCA, scater and
  Seurat.
- Paired metagenome-metabolome demo data: prepare TreeSE/MAE data sets, or
  getter functions, from the
  [curated gut microbiome-metabolome data resource](https://github.com/borenstein-lab/microbiome-metabolome-curated-data)
  (Borenstein lab; MIT licence). It has 14 human faecal data sets (about 2,900
  samples) with shotgun or 16S profiles and metabolite levels, e.g.
  FRANZOSA-IBD-2019, YACHIDA-CRC-2019 and iHMP-IBDMDB-2019. Each data set is
  stored as tables (`metadata`, `genera` and, for shotgun data, `species`,
  with read counts available; `mtb` and `mtb.map` with KEGG/HMDB IDs) in
  `.tsv` and `.RData` under
  [`data/processed_data`](https://github.com/borenstein-lab/microbiome-metabolome-curated-data/tree/main/data/processed_data).
  This could give ready-made examples for the multi-omics chapter (one MAE
  per study, with microbiome and metabolome experiments) and for cross-study
  comparisons. Note the resource's caveats on comparing metabolomics across
  platforms.

## Alpha diversity

- [Coverage](https://search.r-project.org/CRAN/refmans/entropart/html/Coverage.html)
  and especially
  [Good's coverage](https://rdrr.io/github/antonioggsousa/micrUBIfuns/man/good_coverage.html);
  these are simple to implement from scratch.

## Community similarity

- [GUniFrac](https://cran.r-project.org/web/packages/GUniFrac/index.html):
  generalized UniFrac distances, distance-based multivariate methods and
  feature-based univariate methods. Includes GMPR normalization, a
  semiparametric data simulator, and three extensions of PERMANOVA:
  (1) the Freedman-Lane permutation scheme, (2) an omnibus test using multiple
  matrices, and (3) an analytical approximation of the PERMANOVA p-value.
- Multiple testing post-hoc correction for PERMANOVA, for example
  `mctoolsr::calc_pairwise_permanovas`.
- Explain the difference between PLS-DA, dbRDA and related methods
  ([a good short explanation](https://sites.ualberta.ca/~ahamann/teaching/graphics/LabRDA.pdf)),
  and consider adding support for PLS-DA (e.g. from mixOmics).
- RDA and other supervised ordination techniques.
- Horseshoe effects.

## Clustering and embeddings

- [GMEmbeddings](https://www.frontiersin.org/articles/10.3389/fbinf.2022.828703/full):
  an R package to apply embedding techniques to microbiome data.
- [FloDR](https://arxiv.org/abs/2607.26278) (Baraka & Probst, 2026;
  [code](https://github.com/daenuprobst/flodr), Python): an invertible
  dimensionality reduction based on a normalising flow, as an alternative to
  PCA, MDS, t-SNE and UMAP. It plots the first two output coordinates but
  keeps the rest, so the map has an exact inverse and density. These give
  diagnostics of what the 2D embedding hides (how much of the input is
  undetermined at each position, and how much group information is lost),
  checked on held-out data. Benchmarked on single-cell and other data, not on
  microbiome data. To check:
  - Does it work on microbiome data, e.g. after CLR transformation, compared
    with the PCA/PCoA/UMAP examples in the book?
  - Is an R interface feasible (e.g. via `basilisk`/`reticulate`), so that
    the embedding could be stored with `reducedDim()`?

## Differential abundance

- (Probabilistic?) mixed effects model examples.
- LinDA
- songbird
- More examples on [ratio-based tests](https://arxiv.org/abs/2104.07266).
- [ANCOM-II](https://doi.org/10.1038/s41467-022-28034-z) is not mentioned in
  the OMA examples (ANCOM-BC is, but it is not in this review; which one is
  better?).
- [POSTm](https://cran.r-project.org/web/packages/POSTm/index.html):
  phylogeny-guided OTU-specific association test. It borrows information from
  phylogenetically close OTUs in a kernel machine regression framework, allows
  covariates, and handles continuous and binary outcomes.
- Balances: CoDaCoRe
  ([tutorial](https://egr95.github.io/R-codacore/inst/misc/guide.html) |
  [paper](https://academic.oup.com/bioinformatics/article/38/1/157/6366546)).
- Enrichment analyses:
  [BugSigDB](https://www.nature.com/articles/s41587-023-01872-y) and the
  related R packages
  [bugsigdbr](https://bioconductor.org/packages/bugsigdbr) and
  [BugSigDBStats](https://waldronlab.io/BugSigDBStats).

## Phylogenetic trees

- [OGU support](https://www.biorxiv.org/content/10.1101/2021.04.04.438427v1)
- [phylofactor](https://github.com/reptalex/phylofactor): support for
  phylogenetic factorization based on phILR.
- Using tidytree? Trees could be processed and visualized via tidytree,
  treeio, ggtree and ggtreeExtra.
- Examples on tree-based alpha diversity, beta diversity and differential
  abundance (hierarchical tests?).

## Multi-omics

- Sankaran & Holmes (2019)
  [Multitable Methods for Microbiome Data Integration](https://www.frontiersin.org/articles/10.3389/fgene.2019.00627/full)
- [POMS](https://www.biorxiv.org/content/10.1101/2022.02.21.480893v1) for
  integrating phylogenetic and functional data in microbiome studies
  ([R package](https://github.com/gavinmdouglas/POMS)).
- [SOFA](https://tcapraz.github.io/SOFA) (Semi-supervised Omics Factor
  Analysis; Capraz, Vöhringer & Huber,
  [Nature Communications](https://www.huber.embl.de/pub/pdf/s41467-026-74694-6.pdf);
  preprint [doi:10.1101/2024.10.10.617527](https://doi.org/10.1101/2024.10.10.617527)).
  Extends MOFA-type factor analysis: some factors are guided by known
  sample-level covariates and the rest are learned freely. Python package
  [`biosofa`](https://pypi.org/project/biosofa); vignette data as MuData
  (`.h5mu`) on [Zenodo](https://zenodo.org/records/14761127)
  (moved from [#1010](https://github.com/microbiome/OMA/issues/1010)). To check:
  - Is there an R/Bioconductor interface, or plans for one? A quick search
    found only the Python package.
  - Can SOFA take data from `SummarizedExperiment` / `MultiAssayExperiment`,
    for example via MuData (the `MuData` Bioconductor package reads and writes
    `.h5mu` from MAE) or via `basilisk`/`reticulate`, as MOFA2 is used in the
    book?
  - If feasible, add a SOFA example to the multi-omics chapter next to MOFA
    (e.g. with the HintikkaXO data), and/or contact the authors about SE/MAE
    support.

## Time series

- BiomeHorizon for visualizing microbiome time series
  ([paper](https://journals.asm.org/doi/10.1128/msystems.01380-21) |
  [package](https://github.com/blekhmanlab/biomehorizon/) |
  [user guide](https://blekhmanlab.github.io/biomehorizon/)).
- Turnover indices.
- Longitudinal time series analysis and simulation (seqtime/microsimR
  integration)?

## Prospective analysis

- Survival analysis
  ([tutorial](https://www.emilyzabor.com/tutorials/survival_analysis_in_r_tutorial.html#Part_1:_Introduction_to_Survival_Analysis))
  with alpha diversity, distance from a group, or community composition as
  predictors.
- Relevant R packages:
  [rms](https://cran.r-project.org/package=rms),
  [survival](https://cran.r-project.org/package=survival), etc.

## Probabilistic workflows

- [alto](https://lasy.github.io/alto/) nested topic models.
- [fido (stray)](https://jsilve24.github.io/fido/index.html) for Bayesian
  analysis of balances.
- Probabilistic topic models / LDA and differential topic analysis from
  [Holmes & Jeganathan](https://pratheepaj.github.io/diffTop/articles/appendix/09_latent_Dirichlet_allocation.html#input-data-for-lda-1).
- Probabilistic PCA implementation and examples for the miaverse.
- Multiple testing correction vs. hierarchical probabilistic testing.

## Sample size and power

A sample size calculator for microbiome data would be helpful for many.

- mPower by Lu Yang is in the making.
- References:
  [Ref 1](https://www.springerprofessional.de/en/power-and-sample-size-calculations-for-microbiome-data/16946716) |
  [Ref 2](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4514928/)

## Machine learning

- Catboost

## Quantitative microbiome profiling

QMP section based on the QMP data of
[Tito et al. (2024)](https://www.nature.com/articles/s41591-024-02963-2)
(moved from [#470](https://github.com/microbiome/OMA/issues/470)). The data
includes species-level QMP profiles and covariates of general interest
(e.g. calprotectin, moisture).

- [x] Example data as TreeSE: available in mia as
  [`Tito2024QMP`](https://github.com/microbiome/mia/blob/devel/data/Tito2024QMP.rda)
  (minimal version, without tree)
- [ ] Replicate some of the results of the publication for validation
- [ ] Add a section on QMP analyses in OMA

## Visualization

- [microViz](https://david-barnett.github.io/microViz/index.html), e.g. PCoA
  with Aitchison distance.
- Nice palettes: [MetBrewer](https://github.com/BlakeRMills/MetBrewer).
- Plot types: rank abundance curve, forest plot, UpSet plot, density plot,
  volcano plot.
- Table examples.
- Visualization artefacts (enterotypes without colors, forced clustering,
  biased groups, etc.) for educational purposes.

### Heatmaps

- Add a link to
  [iheatmapr](https://docs.ropensci.org/iheatmapr/articles/full_vignettes/iheatmapr.html);
  consider whether an example would be useful in addition to the pheatmap
  examples.
- `meltAssay()` is readily useful to prepare data for ggplot-based heatmaps;
  is there a need for other TreeSE data converters for pheatmap or other
  heatmap packages?
- Check if there are good existing resources for heatmaps on the single-cell
  side (OSCA book?) or elsewhere.
- Consider a heatmap example with philr balances, in addition to typical
  abundance-based heatmaps. First finalize the
  [philr PR](https://github.com/jsilve24/philr/pull/17).
- Add neat & neatsort to miaViz, and then add heatmap examples to OMA using
  these?

### Interactivity

- iSEE, and [iSEEde](https://isee.github.io/iSEEde/articles/methods.html) for
  differential abundance analysis.
- Interactive tables.
- 3D visualizations.
- Interactive heatmap example with
  [heatmaply](https://microbiome.github.io/tutorials/Heatmap.html) after we
  have this on a server?

## Resistome

- Resistome analysis examples, for instance with the
  [Lee2023](https://github.com/microbiome/data/tree/main/Lee2023) data set
  (moved from [#924](https://github.com/microbiome/OMA/issues/924)).

## Study designs and other topics

- Study designs: cross-sectional, case-control, intervention, individual,
  spatial.
- Networks.
- Tipping elements and bimodality.
- Forensics / source tracking
  ([ref1](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3791591/);
  [ref2](https://peerj.com/articles/8783/)).

# Tools to review

Go through for useful functionality, especially tools that support SE/SCE:

- [scater](https://bioconductor.org/packages/scater)
- [scuttle](https://bioconductor.org/packages/scuttle)
- [scran](https://bioconductor.org/packages/scran)
- [btools](https://rdrr.io/github/twbattaglia/btools/)
- [Microbiome analysis tools for R](https://microsud.github.io/Tools-Microbiome-Analysis/)
- [microsud packages](https://microsud.github.io/sudarshanshetty.io/software.html)
- [microeco](https://chiliubio.github.io/microeco/)
- [specificity](https://environmentalmicrobiome.biomedcentral.com/articles/10.1186/s40793-022-00426-0)
- [tidySummarizedExperiment](https://www.bioconductor.org/packages/release/bioc/vignettes/tidySummarizedExperiment/inst/doc/introduction.html):
  potential for OMA examples.
- [tidy single-cell and transcriptomics](https://tidybiology.github.io/tidyomicsWorkshopBioc2023/articles/tidyGenomicsTranscriptomics.html)
- SingleCellExperiment and Seurat tools.

# Support in external packages

Request support for the miaverse data containers in:

- [file2meco](https://github.com/ChiLiubio/file2meco/issues/21)
- MaAsLin2 (Mallick et al., 2020)
- specificity

# Comparison points

- [SCpubr-book](https://enblacar.github.io/SCpubr-book/)
- OSCA
- MSMB
- BiocViews on
  [microbiome](https://bioconductor.org/packages/release/BiocViews.html#___Microbiome)
- [rOpenSci development guide](https://devguide.ropensci.org/)

# Training material

- Summary slides: microbiome workflow, analysis types.

# Tasks

- Check the book
  [Statistical Analysis of Microbiome Data with R](https://link.springer.com/book/10.1007/978-981-13-1534-3)
  by Yinglin Xia, Jun Sun and Ding-Geng Chen (2018); cite it and confirm that
  the key methods are covered by OMA, or that their omission is justified.

# Manuscript

Write the manuscript collaboratively using [Manubot](https://manubot.org/).
