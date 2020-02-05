## Table of Contents
* [Assignment 1](#assignment-1)
  * [Duration](#duration)
  * [Objectives](#objectives)
  * [Progress](#progress)
  * [Conclusion](#conclusion)
* [Notes and References](#notes-and-references)
## Repo Setup and Docker Installation
### _Duration_
* **Start:** January 26, 2020
* **End:** February 4, 2020
* **Time Took:** 55 hours

### _Objectives_
1. Select an Expression Data Set
2. Clean the data and map to HUGO symbols
3. Apply Normalization
4. Interpret and Document

### _Progress_
1. Select an Expression Data Set
    * Install necessary packages and other useful commands by performing: 
    ```
     if (!requireNamespace("BiocManager", quietly = TRUE))
        install.packages("BiocManager")
     if (!requireNamespace("GEOmetadb", quietly = TRUE))
        BiocManager::install("GEOmetadb")
     library(GEOmetadb)
     if(!file.exists('GEOmetadb.sqlite')) getSQLiteFile()
     con <- dbConnect(SQLite(),'GEOmetadb.sqlite')
    ```
    * I knew I wanted something related to fitness or surgery as those are two things that interest me, therefore I took those interests into account when , and performed two commands:
    ```
     sql_muscle <- paste("SELECT DISTINCT gse.title,gse.gse, gpl.title,",
             " gse.submission_date,",
             " gse.supplementary_file",
             "FROM",
             "  gse JOIN gse_gpl ON gse_gpl.gse=gse.gse",
             "  JOIN gpl ON gse_gpl.gpl=gpl.gpl",
             "WHERE",
             "  gse.submission_date > '2015-01-01' AND",
             "  gse.title LIKE '%muscle%' AND", 
             "  gpl.organism LIKE '%Homo sapiens%' AND",
             "  gpl.title LIKE '%HiSeq%' ",
             "  ORDER BY gse.submission_date DESC",sep=" ")

     sql_surgery <- paste("SELECT DISTINCT gse.title,gse.gse, gpl.title,",
             " gse.submission_date,",
             " gse.supplementary_file",
             "FROM",
             "  gse JOIN gse_gpl ON gse_gpl.gse=gse.gse",
             "  JOIN gpl ON gse_gpl.gpl=gpl.gpl",
             "WHERE",
             "  gse.submission_date > '2015-01-01' AND",
             "  gse.title LIKE '%surgery%' AND", 
             "  gpl.organism LIKE '%Homo sapiens%' AND",
             "  gpl.title LIKE '%HiSeq%' ",
             "  ORDER BY gse.submission_date DESC",sep=" ")
    ```
    * Then to get more information about the datasets I found, I performed the following commands:
    ```
    rs_muscle <- dbGetQuery(con,sql_muscle)
    rs_surgery <- dbGetQuery(con,sql_surgery)
    unlist(lapply(rs_muscle$supplementary_file,
              FUN = function(x){x <- unlist(strsplit(x,";")) ;
              x <- x[grep(x,pattern="txt",ignore.case = TRUE)];
                tail(unlist(strsplit(x,"/")),n=1)})) [1:10]
    unlist(lapply(rs_surgery$supplementary_file,
              FUN = function(x){x <- unlist(strsplit(x,";")) ;
              x <- x[grep(x,pattern="txt",ignore.case = TRUE)];
                tail(unlist(strsplit(x,"/")),n=1)})) [1:10]
    ```
    * Then for all of the datasets that showed up, I searched each of their GEO Accession numbers in the GEO website and found two that interested me: one was [related to surgery: GSE66306](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi) while the other was [related to multisystematic disease: GSE108589](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi). I want to discuss both datasets with Dr.Isserlin before proceeding.
    * I ended up choosing dataset GSE66306, as I was equally interested in both datasets and the only difference between the two was that this dataset had more samples, which is better to work with!

2. Clean the data and map to HUGO symbols
    * I have been following the general steps from [week 4 lecture](https://risserlin.github.io/BCB420-lectures-public/lecture4_data_exploration_and_normalization.html#1) to be able to clean my data.
    * I am having an issue with mapping to HUGO symbols - my dataset is missing some ensembl gene ids, and has a column of gene names which are either current or archived HUGO symbols, or alias names. I have looked into multiple ways but have yet to find a solution yet.
    * I found a few solutions, like removing LOC from some gene names and using those numbers as entrez gene ids, using the gene names given to find the real gene names and then use the real gene names to find the ensembl gene ids.
    * The genes that originally had no ensembl gene ids ended up being duplicates! However, I kept them as they were such a small portion of my dataset.

3. Apply Normalization
    * Again, I followed the general steps from [week 4 lecture](https://risserlin.github.io/BCB420-lectures-public/lecture4_data_exploration_and_normalization.html#1), and I did some [research](#notes-and-references) on the different graphs to know when to use which graphs

### _Conclusion_
* Datasets are DIFFICULT to clean!
* Be aware of the possibility of missing data / identifiers you need, and trying to find alternative solutions
* Even by the end, the data will never be "perfect!"

## Notes and References
* [Mean-Variance plots](https://rdrr.io/bioc/edgeR/man/meanvar.html)
* [MA plot](https://www.researchgate.net/post/How_to_explain_the_MA_plot_for_differential_expression_analysis_in_RNA-seq_data)
* [Box-Plot](https://towardsdatascience.com/understanding-boxplots-5e2df7bcbd51)