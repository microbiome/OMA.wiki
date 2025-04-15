# Roadmap

## Contents to add

- (Probabilistic?) mixed effects model examples in the DAA section?
- Catboost


## External resources

- Tomaz Bastiaanssen microbiome tutorials & packages provide good references for standard methods.

## Enrichment analyses

- [BugSigDB](https://www.nature.com/articles/s41587-023-01872-y) and related R packages [bugsigdbr](https://bioconductor.org/packages/release/bioc/html/bugsigdbr.html) and [BugSigDBStats](https://waldronlab.io/BugSigDBStats)

## Comparison points

- [SCpubr-book](https://enblacar.github.io/SCpubr-book/)
- OSCA
- MSMB
- BiocViews on [microbiome](https://bioconductor.org/packages/release/BiocViews.html#___Microbiome)
- [rOpenSci development guide](https://devguide.ropensci.org/)

## Additional functionality

- [microsud packages](https://microsud.github.io/sudarshanshetty.io/software.html)
- [microeco](https://chiliubio.github.io/microeco/)

- [specificity](https://environmentalmicrobiome.biomedcentral.com/articles/10.1186/s40793-022-00426-0?s=03)

- [OGU support](https://www.biorxiv.org/content/10.1101/2021.04.04.438427v1)

- [Optimized Faith's index](): Efficient computation of Faith's phylogenetic diversity with applications in characterizing microbiomes. "Our BSD-licensed implementation of this algorithm is available in the `unifrac` package (via PyPI and bioconda (Grüning et al. 2018)), which has 50,714 total conda downloads and 34,141 conda downloads since the introduction of SFPhD, as of the time of writing (May 13, 2021). The package produces a C/C++ shared library with Python bindings and is additionally linkable by any programming language (https://github.com/biocore/unifrac)."

## Sample size

Sample size calculator for microbiome data would be helpful for many.

- mPower by Lu Yang is now in the making 

- [Ref 1](https://www.springerprofessional.de/en/power-and-sample-size-calculations-for-microbiome-data/16946716)
- [Ref 2](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4514928/)

- Multiple testing post-hoc correction for PERMANOVA, examples (CR): `mctoolsr::calc_pairwise_permanovas`



## Distances and clustering

[GUniFrac: Generalized UniFrac Distances, Distance-Based Multivariate Methods and Feature-Based Univariate Methods for Microbiome Data Analysis](https://cran.r-project.org/web/packages/GUniFrac/index.html) CRAN package with A suite of methods for powerful and robust microbiome data analysis including data normalization, data simulation, community-level association testing and differential abundance analysis. It implements generalized UniFrac distances, Geometric Mean of Pairwise Ratios (GMPR) normalization, semiparametric data simulator, distance-based statistical methods, and feature-based statistical methods. The distance-based statistical methods include three extensions of PERMANOVA: (1) PERMANOVA using the Freedman-Lane permutation scheme, (2) PERMANOVA omnibus test using multiple matrices, and (3) analytical approach to approximating PERMANOVA p-value. Feature-based statistical methods include linear model-based methods for differential abundance analysis of zero-inflated high-dimensional compositional data.

[POSTm: Phylogeny-Guided OTU-Specific Association Test for Microbiome Data](https://cran.r-project.org/web/packages/POSTm/index.html) - Implements the Phylogeny-Guided Microbiome OTU-Specific Association Test method, which boosts the testing power by adaptively borrowing information from phylogenetically close OTUs (operational taxonomic units) of the target OTU. This method is built on a kernel machine regression framework and allows for flexible modeling of complex microbiome effects, adjustments for covariates, and can accommodate both continuous and binary outcomes. 

## Embeddings

[GMEmbeddings: An R Package to Apply Embedding Techniques to Microbiome Data](https://www.frontiersin.org/articles/10.3389/fbinf.2022.828703/full?&utm_source=Email_to_authors_&utm_medium=Email&utm_content=T1_11.5e1_author&utm_campaign=Email_publication&field=&journalName=Frontiers_in_Bioinformatics&id=828703)

## Probabilistic workflows

- [alto](https://lasy.github.io/alto/) nested topic models
- [fido (stray)](https://jsilve24.github.io/fido/index.html) for Bayesian analysis of balances
- Probabilistic topic models / LDA and differential topic analysis from [Holmes & Jeganathan](https://pratheepaj.github.io/diffTop/articles/appendix/09_latent_Dirichlet_allocation.html#input-data-for-lda-1)
- Probabilistic PCA implementation and examples for `miaverse`
- Multiple testing correction vs. hierarchical probabilistic testing
- Power calculations

## Differential abundance

- LinDA
- songbird
- More examples on [ratio-based tests](https://arxiv.org/abs/2104.07266)
- [ANCOM-II](https://doi.org/10.1038/s41467-022-28034-z) not mentioned in OMA examples (ANCOM-BC is but it is not in this review; which one is better..?)

## Balances

- CoDaCoRe [tutorial](https://egr95.github.io/R-codacore/inst/misc/guide.html) | [paper](https://academic.oup.com/bioinformatics/article/38/1/157/6366546)

## Tasks

- Check the book [Statistical Analysis of Microbiome Data with R](https://link.springer.com/book/10.1007/978-981-13-1534-3) by Yinglin XiaJun SunDing-Geng Chen (2018); cite and confirm that key methods are covered by OMA, or omission justified


## Phylogenetic tree support

- [OGU support](https://www.biorxiv.org/content/10.1101/2021.04.04.438427v1)
- [phylofactor](https://github.com/reptalex/phylofactor); support for phylogenetic factorization based on phILR
- Using tidytree? Could be processed and visualized via tidytree, treeio, ggtree and ggtreeExtra

### Heatmaps

Add a link to [iheatmapr](https://docs.ropensci.org/iheatmapr/articles/full_vignettes/iheatmapr.html); consider if an example would be useful (or not) in addition to pheatmap examples.

Generic points on heatmaps:

- meltAssay is readily useful to prepare data for ggplot-based heatmaps; is there a need for other tse data converters for pheatmap or some other heatmap packages?

- Check if there are good existing resources for heatmaps on the single cell experiment side (OSCA book?) or other

- Consider heatmap example with philr balances, in addition to typical abundance-based heatmaps. First finalize the [philr PR](https://github.com/jsilve24/philr/pull/17), however.

4) Add neat & neatsort in miaViz and then also add heatmap examples to OMA using these?


## Data resources

- [qiitr](https://github.com/yutannihilation/qiitr/issues); add support for data retrieval and analysis from QIITA


## Multi-assay association & integration

Sankaran & Holmes (2019) [Multitable Methods for Microbiome Data Integration](https://www.frontiersin.org/articles/10.3389/fgene.2019.00627/full)

[POMS](https://www.biorxiv.org/content/10.1101/2022.02.21.480893v1) for Integrating phylogenetic and functional data in microbiome studies.  Available as an [R package](https://github.com/gavinmdouglas/POMS)

## Prospective analysis

- https://www.emilyzabor.com/tutorials/survival_analysis_in_r_tutorial.html#Part_1:_Introduction_to_Survival_Analysis
- alpha diversity
- distance from a group
- community composition
- Relevant R packages: [rms](https://www.rdocumentation.org/packages/rms/versions/6.2-0); [survival]().. etc.

## Interactivity
- iSEE
- [iSEEde](https://isee.github.io/iSEEde/articles/methods.html) for DA analysis

- Interactive tables
- 3D visualizations
- Interactive heatmap example with [heatmaply](https://microbiome.github.io/tutorials/Heatmap.html) after we have this on a server?


## Review

- [microbiome analysis tools for R](https://microsud.github.io/Tools-Microbiome-Analysis/)

- [tidySummarizedExperiment](https://www.bioconductor.org/packages/release/bioc/vignettes/tidySummarizedExperiment/inst/doc/introduction.html) potential for OMA examples

- [tidy single cell and transT](https://tidybiology.github.io/tidyomicsWorkshopBioc2023/articles/tidyGenomicsTranscriptomics.html)

- SingleCellExperiment & seurat tools

## Time series

[BiomeHorizon: Visualizing Microbiome Time Series Data in R](https://journals.asm.org/doi/10.1128/msystems.01380-21)
[biomehorizon pkg](https://github.com/blekhmanlab/biomehorizon/)
[biomehorizon user guide](https://blekhmanlab.github.io/biomehorizon/)

Turnover indices

## Visualization

- [microViz](https://david-barnett.github.io/microViz/index.html) e.g. PCoA with Aitchison

- Very nice palettes to use [MetBrewer](https://github.com/BlakeRMills/MetBrewer)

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
- Cross-sectional
- Case-control
- Intervention
- Individual
- Longitudinal time series analysis & simulation (seqtime/microsimR integration)? 
- Spatial 
- Networks
- Tipping elements & bimodality
- Forensics / source tracking [ref1](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3791591/); [ref2](https://peerj.com/articles/8783/)



# Request support to external packages

- [file2meco](https://github.com/ChiLiubio/file2meco/issues/21)
- maaslin2 (Mallick H et al., 2020) 
- specificity

# Manuscript

Write the manuscript collaboratively using [Manubot](https://manubot.org/)


# Training material and additional content


## Containers

- Add comparison between TreeSE vs. phyloseq systematically; what are the main differences, what are key similarities, what are the pros & cons of each, how to convert? MAE to bind.

- Speed comparisons?

## Beta diversity

Explain Difference between PLS-DA, (dbRDA), ... [good short explanation](https://sites.ualberta.ca/~ahamann/teaching/graphics/LabRDA.pdf) and considering adding support for PLS-DA (from mixOmics for instance)

## Power calculations


## Tree-based methods

- Examples on tree based alpha, beta, diffab (hierarchical tests?)

## Summary slides 

- microbiome workflow 
- analysis types

## Packages with useful tools

Go through for useful functionality (supporting SE/SCE):

- [scater]
- [scuttle]
- [scran](https://bioconductor.org/packages/devel/bioc/manuals/scran/man/scran.pdf)
- [btools](https://rdrr.io/github/twbattaglia/btools/)
- [Tools-Microbiome-Analysis/](https://microsud.github.io/Tools-Microbiome-Analysis/)



## Alpha indices

- [Coverage](https://search.r-project.org/CRAN/refmans/entropart/html/Coverage.html) and especially [Good's coverage](https://rdrr.io/github/antonioggsousa/micrUBIfuns/man/good_coverage.html); these are simple to implement from scratch 











