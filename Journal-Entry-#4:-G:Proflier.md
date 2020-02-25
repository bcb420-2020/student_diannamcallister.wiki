## Table of Contents
* [G:Profiler](#g:profiler)
  * [Duration](#duration)
  * [Objectives](#objectives)
  * [Progress](#progress)
## G:Profiler
### _Duration_
* **Start:** February 16, 2020
* **End:** February 25, 2020
* **Time Took:** 1 hour

### _Objectives_
1. Go to [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost)
2. Copy and paste raw [gene list file](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) and adjust the settings as described by the [homework page](https://github.com/bcb420-2020/Student_Wiki/wiki#Homework_Assignment__Due_February_25_2020)
3. Answer the specified questions

### _Progress_
1. Go to g:Profiler
    * g:Profiler access was very easy to get to and navigate

2. Copy and paste raw gene list file and adjust the settings as described by the homework page
    * Open advanced settings and select Benjamini-Hochberg FDR under the significance threshold
    * Under data sources, only have GO biological process, Reactome and WikiPathways selected

3. Answer the specified questions:
    * What is the top term returned in each data source?
        * GO biological process: immune response, GO:0006955
        * Reactome: immune system, REAC:R-HSA-168256
        * WikiPathways: TYROBP Causal Network, WP:WP3945
    * How many genes are in each of the above genesets returned?
        * GO - immune response: 2286
        * Reactome - immune system: 2146
        * WikiPathways - TYROBP: 61
    * How many genes from our query are found in the above genesets?
        * GO - immune response: 280
        * Reactome - immune system: 217
        * WikiPathways - TYROBP: 27
    * Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
        * GO: Now the top term is response to interferon-gamma - GO:0034341
        * Reactome: Now the top term is Immunoregulatory interactions between a Lymphoid... - REAC:R-HSA-198933
        * WikiPathways - The top term remains the same as before as the amount of genes included in it is below 500 (it is 61)
        * Overall, some genesets were removed from GO and Reactome that contained more than 500 genes as well as any genesets that contained less than 5 genesets 
    * Which of the 4 ovarian cancer expression subtypes do you think this list represents?
        * After much research to find out what the 4 ovarian cancer expression subtypes were and stumbling upon [this research article](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5373021/) which listed that the four subtypes were mesenchymal, immunoreactive, proliferative, and differentiated.
        * Since the top term returned from GO and Reactome involved something with immune, it leads me to believe that the subtype is immunoreactive 
    * The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?
        * 