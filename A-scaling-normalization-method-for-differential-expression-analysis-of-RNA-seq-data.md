## Table of Contents
* [A scaling normalization method for differential expression analysis of RNA-seq data](#scaling-normalization)
  * [Duration](#duration)
  * [Summary](#summary)
* [Notes and References](#notes-and-references)
## A scaling normalization method for differential expression analysis of RNA-seq data
### _Duration_
* **Start:** March 18, 2020
* **End:** March 19, 2020
* **Time Took:** 1 hour

### _Summary_
* RNA-seq is likely to be used as the platform for interrogating steady state RNA
    * It can examine expression levels of genes without specific prior knowledge
    * It can compare expression levels between genes within a sample

* Normalization of data is important since it allows for accurate estimation and detection of differential expression
    * It works by removing systematic technical effects in the data to decrease the amount of technical bias in the results

* A fundamental issue of current analysis methods is the appropriate metric of expression to compare across samples

* Methods to standardize / normalize RNA-seq:
    * Scale the number of reads in a given lane or library to a common value across all sequence libraries in the experiment
        * This does not work as it is too simple for many biological applications
    * [Spike-in controls](#notes-and-references)
        * This does not work since it is difficult to keep spike-in controls constant throughout the experiment (lack of consistency leads to biased estimation of normalization factors)
    * TMM (trimmed mean of M values)
        * Simple and effective method for estimating relative RNA production levels from RNA-seq data
        * Estimates scale factors between samples that can be incorporated into differential expression statistical methods
        * In this method, RNA-seq data does NOT need to be modified (unlike usual microarray and other RNA-seq methods), and so the data found can be used in further applications

## Notes and References
* [Paper summarized](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2864565/)
* **Spike-in controls**: small but known amounts of nucleic acids are added to each sample at specific concentrations to constitute internal standards for next generation sequencing workflows