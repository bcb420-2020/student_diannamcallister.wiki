## Table of Contents
* [Assignment 2](#assignment-2)
  * [Duration](#duration)
  * [Objectives](#objectives)
  * [Progress](#progress)
  * [Conclusion](#conclusion)
* [Notes and References](#notes-and-references)
## Assignment 2
### _Duration_
* **Start:** February 28, 2020
* **End:** March 3, 2020
* **Time Took:** 30 hours

### _Objectives_
1. Add A1 R Notebook information to A2
2. Differential Gene Expression Analysis
3. Thresholded Over-Representation Analysis
4. Interpret and Document

### _Progress_
1. Add A1 R Notebook information to A2
    * Was much easier than I thought it would be. I liked the format I had for A1 however I wanted to make some slight modifications, so instead of just knitting the two assignments together I just copied and pasted the necessary code from A1 into my A2.

2. Differential Gene Expression Analysis
    * I used the Limma package for gene expression analysis. To be honest, I am not exactly sure if there is a reason to use Limma over edgeR or vice versa, so I will do more research to see if I should switch to using edgeR instead.
    * Currently am experiencing some issues with getting my genes to pass the p-value test. I know something was mentioned in lecture about how to improve this, however I unfortunately forget and therefore posted on the A2 discussion page.
   * The solution to both of the above uncertainties was that for my dataset I needed to use the edgeR package instead of Limma, since my dataset follows a negative binomial distribution (also outlined in the paper). The edgeR package works well with datasets that have a negative binomial distribution, whereas for Limma it uses data that has a linear distribution. This is why my dataset was able to get significant p-values for gene expression when using edgeR and not with Limma!

3. Thresholded Over-Representation Analysis
   * After the homework from a few weeks ago using g:profiler, I feel that this aspect of the assignment will hopefully not be as difficult. I cannot complete this part yet as I am having difficulties getting genes to pass the p-value test.
   * Just as I suspected, once I got the significant p-values, everything else just fell right into place!
   * I used G:Profiler just as we did in the homework and it ran very smoothly!

4. Interpret and Document
   * There were two articles that I found and compared to my results from g:profiler; [article 1](https://europepmc.org/article/pmc/pmc4662646) and [article 2](https://journals.sagepub.com/doi/full/10.1177/1457496913490467)

### _Conclusion_
   * Make sure to read the paper that your dataset comes from multiple times to understand all the information embedded in it, and use the correct package to fit your data's distribution!
   * Always look for alternate packages that allow your dataset to perform the best it can if it is not working with another package (don't give up!)
   * G:Profiler is a great tool to understand what certain genes' functions are in the body and how they work with other genes

## Notes and References
* I used the class lecture slides from [week 5](https://risserlin.github.io/BCB420-lectures-public/lecture5_differential_expression.html#1) and [week 6](https://risserlin.github.io/BCB420-lectures-public/lecture6_annotation_resources_and_prelim_ORA.html#1) to help write my code for this assignment.
* Understanding [eBayes](http://varianceexplained.org/r/empirical_bayes_baseball/)
* Understanding [Multiple Hypothesis Testing](https://lib.dr.iastate.edu/cgi/viewcontent.cgi?article=7433&amp;context=etd)
* Understanding [FDR values](http://seqanswers.com/forums/showthread.php?t=17011)
* How to create a [volcano plot](https://galaxyproject.github.io/training-material/topics/transcriptomics/tutorials/rna-seq-viz-with-volcanoplot/tutorial.html)
* Further information about [GO](http://www.informatics.jax.org/vocab/gene_ontology/GO:0008150) and [Reactome](https://www.ebi.ac.uk/training/online/course/reactome-exploring-biological-pathways/when-use-reactome-0) is useful to determine if they should be used to "categorize" the genes from your dataset
* You can import photos from your computer to your Rnotebook by doing `[](path-to-img)`
* Find bibtex citations for R packages by typing into the R console: `citation(package = "<name of package>")` as described [here](https://www.blopig.com/blog/2013/07/citing-r-packages-in-your-thesispaperassignments/)