# Objective

- Use the ranked data created in Assignment #2 in order to perform non-thresholded pathway analysis and summarize with visuals.
- Started: 30/03/2023
- Completed: 04/04/2023
- Estimated time: 8 hrs
- Actual time: 12 hrs
- Link to report - https://github.com/bcb420-2023/Nithilan_Manimaran/blob/main/A3_Nithilan_Manimaran.html

# Process

**Non-thresholded Gene set Enrichment Analysis**

Using the ranked data from Assignment #2, ran a non thresholded gene set enrichment analysis using the GSEA CLI version 4.3.2. The CLI was  downloaded and used directly from R. The resulting data is stored and used for further analysis.

**Visualize your Gene set Enrichment Analysis in Cytoscape**

Using the Cytoscape program and RCy3 package, connected to the Cytoscape api through r to create an enrichment map.
Some pre-requisites here were to download the Cytoscape app and the enrichment app suite onto it. Further problems occurred when trying to connect from a docker container, so had to use custom urls in the Cytoscape link methods to connect onto the localhost.

**Answered all questions on the report**

## References
- Jin X, Demere Z, Nair K, Ali A et al. A metastasis map of human cancer cell lines. Nature 2020 Dec;588(7837):331-336. PMID: 33299191
- GEO overview. (n.d.). Nih.gov. Retrieved February 14, 2023, from https://www.ncbi.nlm.nih.gov/geo/info/overview.html
- Law CW, Alhamdoosh M, Su S, Dong X, Tian L, Smyth GK, Ritchie ME (2018). “RNA-seq analysis is easy as 1-2-3 with limma, Glimma and edgeR.” F1000Research, 5, 1408.
- Otasek, et al., Cytoscape Automation: empowering workflow-based network analysis Genome Biology, 20:185 (2019)
- Subramanian, Tamayo, et al. (2005, PNAS) and Mootha, Lindgren, et al. (2003, Nature Genetics).