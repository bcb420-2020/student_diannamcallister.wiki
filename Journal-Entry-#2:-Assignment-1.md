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
* **End:** TBD
* **Time Took:** TBD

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

### _Conclusion_
* TBD

## Notes and References
* TBD