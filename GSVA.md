## Table of Contents
* [GSVA](#gsva)
  * [Duration](#duration)
  * [Summary](#summary)
* [Notes and References](#notes-and-references)
## GSVA
### _Duration_
* **Start:** March 22, 2020
* **End:** March 22, 2020
* **Time Took:** 1 hour

### _Summary_
* GSVA is an open source software package that can be used in R and is part of the Bioconductor project
* It is a gene set enrichment method that estimates the variation of pathway activity over a sample population
* It works in a non-parametric and unsupervised manner
* It allows researchers to build pathway-centre models of biology

* The various types of null hypothesis:
    * When performing a competitive test: there are no differences between genes inside and outside of the gene set
    * When performing a self-contained test: there is no differential expression for the gene set
        * It only takes one gene from the gene set that has differential expression to not accept the null hypothesis

* The various types of inputs:
    * For microarray data: a matrix of normalized expression values
    * For RNA-seq: RNA-seq counts and a database of the gene sets

* The different [kernels](#notes-and-references) used:
    * With microarray data: Gaussian kernel
    * With RNA-seq data: Poisson kernel

## Notes and References
* [Paper summarized](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3618321/)
* **Kernel**: null space