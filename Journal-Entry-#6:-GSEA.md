## Table of Contents
* [GSEA](#gsea)
  * [Duration](#duration)
  * [Objectives](#objectives)
  * [Progress](#progress)
* [Notes and References](#notes-and-references)
## GSEA
### _Duration_
* **Start:** March 8, 2020
* **End:** March 9, 2020
* **Time Took:** To analyze results: 20 min; to be able to run the program; 5+ hours

### _Objectives_
1. Download necessary files
2. Download GSEA
3. Run a GSEA query with the given parameters
4. Answer the interpretation questions

### _Progress_
1. Download necessary files
    * Very easy to download the .rnk file; just got it from the GitHub page
    * I had to first find the URL for the .gmt file that I was going to download, and at first had some difficulty trying to download it
    * I had to use the script outlined in the [lecture slides](https://risserlin.github.io/BCB420-lectures-public/lecture7_review_intro_to_GSEA.html#35) to download the .gmt file; I saved this R script on my laptop as ```GSEA_homework.R```

2. Download GSEA
    * Since the Java that my computer (Mac) has / says that I need is Java 8, Dr.Isserlin gave me an older version of GSEA that I could use (GSEA 3.0)

3. Run a GSEA query with the given parameters
   * I had SO much trouble running the query!
   * One of the issues was that I was trying to run it with Java 8 instead of Java 11- Dr.Isserlin gave me an older version (GSEA 3.0) to use
   * The major issue that I was having was that I kept getting an error: ```protocol = http host = null```. This was due to my large error of trying to copy the URL to the .gmt file into the Gene sets database parameter, instead of clicking on the "..." and scrolling to Gene matrix (local gmx/gmt) and selecting the .gmt file. Doing this easily got it to work - I apologize for bothering Dr.Isserlin so much when this was only the issue!

4. Answer the interpretation questions
   * **Explain the reasons for using each of the above parameters.**
        * Maximum geneset size of 200: Genesets of too large quantity will make running the program extremely slow and it is unnecessary for us as we do not want to observe genesets that are too large
        * Minimum geneset size of 15: Genesets smaller than 15 are unreliable, and will not be of accurate results
        * Gene set permutation: this allows for different genes to attempt to be "matched" with others to create gene sets. So the more permutations performed, the more genes matched with others, which will increase the normalization of accurate results since genes that should be matched in gene sets have a greater chance of doing so
    * **What is the top gene set returned for the Mesenchymal sub type?**
        * HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE
    * **What is its pvalue, ES, NES and FDR associated with the top Mesenchymal sub type?**
        * pvalue = 0.000, ES = -0.86, NES = -3.05, FDR = 0.000
    * **How many genes in the top Mesenchymal sub type's leading edge?**
        * 94
    * **What is the top gene associated with the top Mesenchymal sub type?**
        * PROCR
    * **What is the top gene set returned for the Immunoreactive sub type?**
        * HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
    * **What is its pvalue, ES, NES and FDR associated with the top Immunoreactive sub type?**
        * pvalue = 0.000, ES = 0.86, NES = 2.65, FDR = 0.000
    * **How many genes in the top Immunoreactive sub type's leading edge?**
        * 193
    * **What is the top gene associated with the top Immunoreactive sub type?**
        * FBN1

## Notes and References
* [reasons for min / max geneset cutoff](https://www.biostars.org/p/283734/)
* Click on the 'Status' field when it says Success to access the index.html file (or you can go to where it was saved, but the first way is more efficient)
* To get further details about the positive and negative "divisions", click on "Detailed enrichment results in html format" in the index.html file for each positive and negative divisions