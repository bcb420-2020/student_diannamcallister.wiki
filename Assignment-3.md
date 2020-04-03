## Table of Contents
* [Assignment 3](#assignment-3)
  * [Duration](#duration)
  * [Objectives](#objectives)
  * [Progress](#progress)
  * [Conclusion](#conclusion)
* [Notes and References](#notes-and-references)
## Assignment 3
### _Duration_
* **Start:** March 28, 2020
* **End:** April 3, 2020
* **Time Took:** 20 hours

### _Objectives_
1. Add A1 and A2 R Notebook information to A2
2. Non-thresholded Gene Set Enrichment Analysis
3. Visualize your Gene set Enrichment Analysis in Cytoscape
4. Interpretation and detailed view of results

### _Progress_
1. Add A1 and A2 R Notebook information to A2
    * Was much easier than I thought it would be. I liked the format I had for A1 and A2 however I wanted to make some slight modifications, so instead of just knitting the two assignments together I just copied and pasted the necessary code from A1 and A2 into my A3.

2. Non-thresholded Gene Set Enrichment Analysis
    * The process for this section was very similar to the [GSEA homework](https://github.com/bcb420-2020/student_diannamcallister/wiki/GSEA-Homework), making it mostly simple to complete
    * I used the same .gmt file as was used in the GSEA homework
    * I used the ranks from the genes as performed in A2 and exported them to a .rnk file
    * I performed a preranked GSEA using the two files listed above.

3. Visualize your Gene set Enrichment Analysis in Cytoscape
    * I took the results from part 2 and used them to create my enrichment map
    * At first I used the threshold of 0.05 for the FDR and p-value, but it only showed results for down-regulated genes and no up-regulated genes
    * To show up-regulated and down-regulated genes, I continued to use 0.05 for the p-value, but altered the FDR value to 0.25; this way I had a few hits for up-regulated genes.
    * I then spread out all of the genes and annotated all of the sets of genes using AppAnnotation
        * Some of the labels are very small so I want to find a way to make them larger - easy fix! I just deleted the annotations and when I re-added them a side bar opened which allows you to increase the font!

4. Interpretation and detailed view of results
    * I chose to go into more detail about a certain pathway- the pathway in my case being the folate metabolism
        * I really thought this part of the assignment was going to be "painful" (something I wasn't interested in as I would be confused as to what I was looking for / what I was even looking at) but it turned out to be the COMPLETE opposite!!! I think that this was my ABSOLUTE FAVOURITE part of the assignment and maybe even the entirety of the course
        * I found it really exciting to be able to combine my knowledge from courses of bioinformatics, anatomy, biochemistry and so many other courses that I didn't even notice I learned important things from that I could apply to this assignment! Who would've known that my meticulous studying in BCH311 of lipoproteins would help me to understand and make valuable interpretations in a bioinformatics course?! I thought that was a really amazing way to wrap up this course and to acknowledge what I was studying in university and what I was learning was valuable and would help me in the future!

### _Conclusion_
* Your dataset may never be "perfect", however there should and will usually be trends that you can find and interpret from your dataset!
* Knowledge outside of the one field you are focusing in (in this case, bioinformatics) for a given project can be used to understand what is happening with the data / results and can be leveraged for deeper interpretation of results

## Notes and References
* I used the class lecture slides from [week 6](https://risserlin.github.io/BCB420-lectures-public/lecture6_annotation_resources_and_prelim_ORA.html#1) and all other lecture sources from this course after week 6 to help write my code for this assignment.