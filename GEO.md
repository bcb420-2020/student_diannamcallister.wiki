## Table of Contents
* [GEO](#geo)
  * [Duration](#duration)
  * [Summary](#summary)
* [Notes and References](#notes-and-references)
## GEO
### _Duration_
* **Start:** March 17, 2020
* **End:** March 18, 2020
* **Time Took:** 1.5 hours

### _Summary_
* aka Gene Expression Omnibus Database
* A repository where the public is able to access [high-throughput](#notes-and-references) gene expression and other function [genomics](#notes-and-references) datasets
* Contains:
    * Data: Raw, processed data, descriptive metadata
        * DNA microarrays, protein/tissue arrays, high-throughput nucleic acid sequencing, SAGE, RT-PCR
    * Web-based open source tools to visualize, locate and analyze the data
* Keyword searches can be performed, or structured queries using AND, OR, NOT, and [] in the format: `term[field] OPERATOR term[field]`

* GEO data is available in 2 NCBI databases:
    * GEO DataSets
        * Used to search for studies of interest
    * GEO Profiles
        * Used to search for expression profiles of genes
    * Keyword searches work well for either / both of these databases

* Three different formats exist to download data:
    * SOFT
        * Line-based, plain text
    * MINiML
        * XML with separate data tables
    * Series Matrix
        * tad-delimited value-matrix table; good for R



## Notes and References
* [paper on GEO](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4944384/)
* [GEO website](https://www.ncbi.nlm.nih.gov/geo/)
* **High-throughput** : automation of experiments such that large scale repetition becomes feasible
* **Genomics** : DNA