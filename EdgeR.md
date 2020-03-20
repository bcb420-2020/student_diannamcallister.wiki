## Table of Contents
* [EdgeR](#edger)
  * [Duration](#duration)
  * [Summary](#summary)
* [Notes and References](#notes-and-references)
## EdgeR
### _Duration_
* **Start:** March 19, 2020
* **End:** March 20, 2020
* **Time Took:** 4 hours

### _Summary_
* EdgeR and DESeq are count-based pipelines
* EdgeR and DESeq can be applied to situations in which observations are counts and the goal is to discover changes in abundance
* EdgeR and DESeq provide a workflow for standard analysis in a complete and easily accessible format
* Metadata recommended to use is: sample IDs, experimental conditions, blocking factors, and file names
* Getting good estimates of dispersion parameters is critical to the interference of differential expression
* Procedure of using EdgeR and DESeq are:
    * Assess sequence quality control with ShortRead
        * This will generate an HTML you can inspect
    * Collect metadata of experimental design
        * The metadata needs to be adapted for each dataset
        * Add all important information to the metadata table
    * Align the reads to the reference genome
        * use R string manipulation to construct the command line commands
    * Organize, sort and index the [BAM files](#notes-and-references) and create [SAM files](#notes-and-references)
        * Organize BAM files and use them to create SAM files
    * Inspect alignments with IGV
        * Select IGV and load BAM files
        * Zoom in on an expressed transcript until you can see individual reads, then check if the reads align at and across exon-exon junctions as expected
        * If any controls are supposed to exhibit differential expression, confirm that the relative read densities show this
    * Count reads using htseq-count
        * When using EdgeR:
            * Estimates are moderated towards a common trend
            * Complex designs' process begins to differ from the simple design, in which a design matrix is needed
        * When using DESeq:
            * Chooses the max of the individual estimate and a smooth fit
            * Complex design's process begins to differ from the simple design, in which it requires a CR-adjusted profile likelihood dispersion

## Notes and References
* [Paper summarized](https://www.nature.com/articles/nprot.2013.099)
* **SAM files**: SAM = sequence alignment and mapping; saves the alignment information of short reads mapped against reference sequences in a file
* **BAM files**: binary versions of SAM files