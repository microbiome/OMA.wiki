# Roadmap

Welcome to the OMA wiki!


## Additional functionality

- [OGU support](https://www.biorxiv.org/content/10.1101/2021.04.04.438427v1)
- Robust centered log-ratio (rclr); this just the clr on non-zero  relabundances (see Pawlowsky-Glahn et al. 2006 Compositional data and their analysis: an introduction)
- [Optimized Faith's index](): Efficient computation of Faith's phylogenetic diversity with applications in characterizing microbiomes
- Review [microbiome analysis tools for R](https://microsud.github.io/Tools-Microbiome-Analysis/)
- Review [tidySummarizedExperiment](https://www.bioconductor.org/packages/release/bioc/vignettes/tidySummarizedExperiment/inst/doc/introduction.html) potential for OMA examples

## Preprocessing

- 16S workflow, for instance inspired by [Callahan et al. 2016](https://f1000research.com/articles/5-1492)


## Probabilistic workflows

- [fido (stray)](https://jsilve24.github.io/fido/index.html) for Bayesian analysis of balances
- Probabilistic topic models / LDA and differential topic analysis from [Holmes & Jeganathan](https://pratheepaj.github.io/diffTop/articles/appendix/09_latent_Dirichlet_allocation.html#input-data-for-lda-1)
- Probabilistic PCA implementation and examples for `miaverse`
- Multiple testing correction vs. hierarchical probabilistic testing

# New packages to miaverse?

- miaTime: for time series analysis; starting with some real and simulated case data examples
- miaSim: for time series simulations; starting with `TreeSE` integration for [microsimR](https://github.com/gheysenemma/microsimR)


## Tasks

- Speed comparisons between miaverse & phyloseq: varying data sizes; 1) PCoA; 2) psmelt vs. meltAssay; 3) taxa & tree agglomeration; 4) transformations and carbon footprint evaluation with [Green algorithms](https://pubmed.ncbi.nlm.nih.gov/34194954/)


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



### Biclustering

Biclustering workflow examples and possibly recommended packages / procedures. Some relevant references include:

- Model-based biclustering for overdispersed count data with application in microbial ecology by [Aubert et al. (2021)](https://besjournals.onlinelibrary.wiley.com/doi/full/10.1111/2041-210X.13582)

Some R packages for biclustering:
- [biclust](https://github.com/Biclustering/biclust), with [toy example](https://github.com/antagomir/scripts/blob/master/R/biclust.R)
- [QUBIC](https://github.com/zy26/QUBIC)
- [rqubic](http://bioconductor.org/packages/release/bioc/html/rqubic.html)
- [BicARE](https://www.bioconductor.org/packages/2.3/bioc/html/BicARE.html)

Validation could be done with simulated biclusters as in e.g. [FABIA](https://academic.oup.com/bioinformatics/article/26/12/1520/287036?login=true) as was done in e.g. [Röttjers & Faust (2020)](https://journals.asm.org/doi/full/10.1128/mSystems.00903-19?permanently=true)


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
