## Table of Contents
* [GSEA](#gsea)
  * [Duration](#duration)
  * [Summary](#summary)
* [Notes and References](#notes-and-references)
## GSEA
### _Duration_
* **Start:** March 22, 2020
* **End:** March 22, 2020
* **Time Took:** 1 hour

### _Summary_
* GSEA is a free software package
* GSEA's goal is to determine whether members of a gene set occur toward the top or bottom of a ranked list
    * If this occurs, then the gene set is correlated with the phenotypic class
* It is a useful package as it:
    * Eases interpretation of a large-side experiment by identifying process and pathways
    * Researchers can use this package to focus on gene sets in lieu of high scoring genes
        * This leads to more reproducible and interpretable results
* Is used to **interpret** gene expression data by looking at gene sets
* It is able to interpret gene expression data by focusing on:
    * Biological function
    * Chromosomal location
    * Regulation
* It uses two classes of samples of genomewide expression profiles
* The three important elements to the method are:
    * Calculate enrichment score
        * The enrichment score reflects how much a gene set is over-represented at the top or bottom of the ranked list
    * Estimation of significance (p-value) of the enrichment score
        * It permutes the phenotype labels to provide a more biologically reasonable assessment of significance
    * Adjustment for multiple hypothesis testing
        * The estimated significance level must be adjusted when an entire database of gene sets is evaluated
        * This step used to use FWER, but it seemed that that approach was too conservative and would often not show any significance when there should be, so now the software uses FDR
* Examining the [leading edge](#notes-and-references) set can reveal a biologically important subset within a gene set



## Notes and References
* [Paper summarized](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1239896/)
* **Leading edge**: those genes in the gene set that appear in the ranked list or before the point where the running sum reaches it's max deviation from 0