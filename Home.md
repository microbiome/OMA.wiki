# Roadmap

Welcome to the OMA wiki!


## Additional functionality

- [OGU support](https://www.biorxiv.org/content/10.1101/2021.04.04.438427v1)
- Review [microbiome analysis tools for R](https://microsud.github.io/Tools-Microbiome-Analysis/)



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


### Heatmaps

Survey and examples on recommended heatmap/neatmap visualizations.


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
- Prospective 
- Multi-assay association & integration
- Forensics / source tracking [ref1](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3791591/); [ref2](https://peerj.com/articles/8783/)
- Networks

## Interactivity

- Interactive tables
- 3D visualizations
