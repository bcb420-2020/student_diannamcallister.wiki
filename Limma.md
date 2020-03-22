## Table of Contents
* [Limma](#limma)
  * [Duration](#duration)
  * [Summary](#summary)
* [Notes and References](#notes-and-references)
## Limma
### _Duration_
* **Start:** March 22, 2020
* **End:** March 22, 2020
* **Time Took:** 1 hour

### _Summary_
* Limma is an R / Bioconductor software package that can be used to analyze data from gene experiments
* Includes features to:
    * Handle complex experimental designs
    * Overcome problems with using small sample sizes
* It is different from other softwares as it:
    * Allows data to be analyzed as a whole, instead of making "piece meal declarations" between pairs of treatment
        * This allows for information to be shared between samples and for correlations to be found
    * Is the only software that allows the use of quantitative weights in [loess normalization](#notes-and-references)
* It can be used on microarray, PCR, and RNA-Seq data
* It needs an input of raw counts and then operates on a matrix of expression values where the rows represent genes / genomic features and the columns represent RNA samples
* It fits a linear model to each row of data
    * This allows for general analyses to be made and gives researchers the possibility to test flexible hypothesis


## Notes and References
* [Paper summarized](ncbi.nlm.nih.gov/pmc/articles/PMC4402510/)
* **Loess normalization**: locally estimated scatterplot smoothing; functions to estimate the non-linear bias and remove it