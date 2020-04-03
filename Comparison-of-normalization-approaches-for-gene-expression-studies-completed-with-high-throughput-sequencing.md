## Table of Contents
* [Comparison of normalization approaches for gene expression studies completed with high-throughput sequencing](#normalization-approaches)
  * [Duration](#duration)
  * [Summary](#summary)
* [Notes and References](#notes-and-references)
## Comparison of normalization approaches for gene expression studies completed with high-throughput sequencing
### _Duration_
* **Start:** March 19, 2020
* **End:** March 19, 2020
* **Time Took:** 1.5 hours

### _Summary_
* Normalization of RNA-Seq is important to rid data of technical variation to create accurate inferences and replication of findings
* To normalize gene length:
    * use [RPKM/FPKM](#notes-and-references)
    * use [TPM](#notes-and-references) to take into account the gene and sequence length corrections
    * Normalizing the gene lengths by rescaling gene counts

* To normalize [library size](#notes-and-references):
    * Upper Quartile
        * Removes genes with 0 read counts
        * (remaining gene counts) / (upper quartile of counts in computational of normalization factors) x (mean upper quartile across all samples of dataset)
        * Is implemented in edgeR and EDASeq
    * TMM
        * Hypothesis: most genes are NOT differentially expressed
        * If TMM results are very different from 1, then you can use this values as an estimate of the correction factor that should be applied to the library sizes
    * Relative log expressions
        * Hypothesis: most genes are NOT differentially expressed (same as TMM)
        * The scaling factor is calculated as the median of the ratio, which is used as a correction factor to all read counts
        * Is implemented in DESeq and DESeq2

* Across sample normalization is used to improve data quality and ability to detect biologically relevant genes

* Latent factors are used to catch the sources of variation. Methods used to calculate the latent factors are:
    * RUV
        * perform factor analysis on sets of negative control genes / samples by keeping the primary factor of interest
        * RUVg and RUVs can be used when we have negative controls
        * RUVr does not require negative controls
    * SVA
        * Apply SVD (Singular Value Decomposition analysis) on the computation residual matrix and select the significant eigenvectors
    * PCA
        * Apply SVD (Singular Value Decomposition analysis) on the scaled residual matrix

## Notes and References
* [Paper summarized](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6209231/)
* **RPKM/FPKM**: reads/fragments per kilo-base per million
* **TPM**: transcripts per million
* **Library size**: total number of reads generated for a given sample