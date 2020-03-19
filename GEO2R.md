## Table of Contents
* [GEO2R](#geo2r)
  * [Duration](#duration)
  * [Summary](#summary)
* [Notes and References](#notes-and-references)
## GEO2R
### _Duration_
* **Start:** March 18, 2020
* **End:** March 18, 2020
* **Time Took:** 30 min

### _Summary_
* GEO2R is an R-based web application that allows users to identify and visualized differential gene expression of GEO data
* Does not rely on curated DataSet records; instead directly takes original submitter-supplied data
    * This allows for expansion of utility of the database to a wider audience; so GEO data could be analyzed quicker and with more flexibility
* GEO2R's backend uses Bioconductor R packages
* The results table from GEOquery contains:
    * Statistics
        * P-values, t-statistics, fold change
    * Gene annotations
        * Gene symbols, gene names, GO terms, and chromosomal location

## Notes and References
* [paper on GEO2R](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3531084/)
* [GEO2R website](https://www.ncbi.nlm.nih.gov/geo/geo2r/)