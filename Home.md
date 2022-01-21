# Roadmap

Welcome to the OMA wiki!


## Additional functionality

- [OGU support](https://www.biorxiv.org/content/10.1101/2021.04.04.438427v1)
- [Optimized Faith's index](): Efficient computation of Faith's phylogenetic diversity with applications in characterizing microbiomes. "Our BSD-licensed implementation of this algorithm is available in the `unifrac` package (via PyPI and bioconda (Grüning et al. 2018)), which has 50,714 total conda downloads and 34,141 conda downloads since the introduction of SFPhD, as of the time of writing (May 13, 2021). The package produces a C/C++ shared library with Python bindings and is additionally linkable by any programming language (https://github.com/biocore/unifrac)."

- Review [microbiome analysis tools for R](https://microsud.github.io/Tools-Microbiome-Analysis/)
- Review [tidySummarizedExperiment](https://www.bioconductor.org/packages/release/bioc/vignettes/tidySummarizedExperiment/inst/doc/introduction.html) potential for OMA examples

## Distances and clustering

[GUniFrac: Generalized UniFrac Distances, Distance-Based Multivariate Methods and Feature-Based Univariate Methods for Microbiome Data Analysis](https://cran.r-project.org/web/packages/GUniFrac/index.html) CRAN package with A suite of methods for powerful and robust microbiome data analysis including data normalization, data simulation, community-level association testing and differential abundance analysis. It implements generalized UniFrac distances, Geometric Mean of Pairwise Ratios (GMPR) normalization, semiparametric data simulator, distance-based statistical methods, and feature-based statistical methods. The distance-based statistical methods include three extensions of PERMANOVA: (1) PERMANOVA using the Freedman-Lane permutation scheme, (2) PERMANOVA omnibus test using multiple matrices, and (3) analytical approach to approximating PERMANOVA p-value. Feature-based statistical methods include linear model-based methods for differential abundance analysis of zero-inflated high-dimensional compositional data.

[POSTm: Phylogeny-Guided OTU-Specific Association Test for Microbiome Data](https://cran.r-project.org/web/packages/POSTm/index.html) - Implements the Phylogeny-Guided Microbiome OTU-Specific Association Test method, which boosts the testing power by adaptively borrowing information from phylogenetically close OTUs (operational taxonomic units) of the target OTU. This method is built on a kernel machine regression framework and allows for flexible modeling of complex microbiome effects, adjustments for covariates, and can accommodate both continuous and binary outcomes. 


## Probabilistic workflows

- [fido (stray)](https://jsilve24.github.io/fido/index.html) for Bayesian analysis of balances
- Probabilistic topic models / LDA and differential topic analysis from [Holmes & Jeganathan](https://pratheepaj.github.io/diffTop/articles/appendix/09_latent_Dirichlet_allocation.html#input-data-for-lda-1)
- Probabilistic PCA implementation and examples for `miaverse`
- Multiple testing correction vs. hierarchical probabilistic testing


## Differential abundance

- More examples on [ratio-based tests](https://arxiv.org/abs/2104.07266)
- [ANCOM-II](https://doi.org/10.1038/s41467-022-28034-z) not mentioned in OMA examples (ANCOM-BC is but it is not in this review; which one is better..?)

## Tasks

- Check the book [Statistical Analysis of Microbiome Data with R](https://link.springer.com/book/10.1007/978-981-13-1534-3) by Yinglin XiaJun SunDing-Geng Chen (2018); cite and confirm that key methods are covered by OMA, or omission justified
- Speed comparisons: carbon footprint evaluation with [Green algorithms](https://pubmed.ncbi.nlm.nih.gov/34194954/)


## Phylogenetic tree support

- [OGU support](https://www.biorxiv.org/content/10.1101/2021.04.04.438427v1)
- [phylofactor](https://github.com/reptalex/phylofactor); support for phylogenetic factorization based on phILR
- Using tidytree? Could be processed and visualized via tidytree, treeio, ggtree and ggtreeExtra

### Heatmaps

Survey recommended heatmap/neatmap visualizations.

1) Visualization of community composition:

- The existing plot in [9.1.2](https://microbiome.github.io/OMA/microbiome-community.html#community-composition) should be centered to zero with white colour (symmetric neg and pos limits!) and transformSamples(clr) before transformFeatures(Z). See examples in [microbiome tutorial](https://microbiome.github.io/tutorials/Heatmap.html)

- Add some example/s with [pheatmap](https://davetang.org/muse/2018/05/15/making-a-heatmap-in-r-with-the-pheatmap-package/), including one that indicates row or column side information; consider adding TreeSE support (and how) for this package in miaViz? 

- Add a link to [iheatmapr](https://docs.ropensci.org/iheatmapr/articles/full_vignettes/iheatmapr.html); consider if an example would be useful (or not) in addition to pheatmap examples.

2) Cross-correlating heatmaps: in addition to visualizing community composition (taxa x samples), heatmaps are often used to cross-associate data sets. 

- See [Association Heatmaps in here](https://microbiome.github.io/tutorials/Heatmap.html) for an example. Replicate that example, starting from the TreeSE version of the same data (peerj32) in microbiomeDataSets package (rows and cols do not need to be in same order if difficult) and utilizing the source code in [microbiome::heat](https://github.com/microbiome/microbiome/blob/master/R/heat.R). Then let us consider if we should add TreeSE support to this function and move it to miaViz; or is it better to just provide the raw code example in OMA. The latter might be justified because data set properties can vary a lot. But it would be handy to have a simple function for fast cross-association visualizations..

- Also consider showing example of a symmetric association matrix (e.g. Euclidean similarity matrix between samples in CLR transformed data?)

3) Generic points on heatmaps:

- meltAssay is readily useful to prepare data for ggplot-based heatmaps; is there a need for other tse data converters for pheatmap or some other heatmap packages?

- Are there major differences in speed between different heatmap solutions?

- Check if there are good existing resources for heatmaps on the single cell experiment side (OSCA book?) or other good(!) heatmap packages that would bring added value

- Later: consider adding heatmap example with philr balances, in addition to typical abundance-based heatmaps. First finalize the [philr PR](https://github.com/jsilve24/philr/pull/17), however.


4) Add neat & neatsort in miaViz and then also add heatmap examples to OMA using these?

5) Interactive heatmap example with [heatmaply](https://microbiome.github.io/tutorials/Heatmap.html) after we have this on a server?




## Data resources

- [qiitr](https://github.com/yutannihilation/qiitr/issues); add support for data retrieval and analysis from QIITA


## Support for external packages

Several external packages could incorporate `TreeSE` support. Ideally, the support is included in the external packages (by original authors, or through PRs) but in some cases we could add independent support wrappers in miaverse although this is less ideal from the maintenance perspective.

## Additional documentation

- Walkthrough to TreeSE from microbiome perspective? First review resources in other sources, including SE, TreeSE, SCE, OSCA, scater, seurat etc.
- Rank abundance curve
- Forest plot 
- UpSet plots
- Power calculations
- RDA & other supervised ordination techniques
- Table examples
- Density plot
- Volcano plot
- Horseshoe effects
- Visualization artefacts (enterotype w/o colors; forced clustering; biased groups etc.) for educational purposes
- Tipping elements & bimodality
- Cross-sectional
- Case-control
- Intervention
- Individual
- Longitudinal time series analysis & simulation (seqtime/microsimR integration)? 
- Spatial 
- Forensics / source tracking [ref1](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3791591/); [ref2](https://peerj.com/articles/8783/)
- Networks

## Multi-assay association & integration

[MOFA](https://biofam.github.io/MOFA2/) a factor analysis model that provides a general framework for the integration of multi-omic data sets in an unsupervised fashion.

Sankaran & Holmes (2019) [Multitable Methods for Microbiome Data Integration](https://www.frontiersin.org/articles/10.3389/fgene.2019.00627/full)


## Prospective 

Features:

- alpha diversity
- distance from a group
- community composition

Relevant R packages: [rms](https://www.rdocumentation.org/packages/rms/versions/6.2-0); [survival]().. etc.

## Interactivity

- Interactive tables
- 3D visualizations
