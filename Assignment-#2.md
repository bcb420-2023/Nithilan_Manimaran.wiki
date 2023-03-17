## Objective
- Use the normalized counts data created in Assignment #1 and rank genes according to differential gene analysis
- Perform thresholded over-representation analysis to highlight dominant themes
- Started: 09/03/2023
- Completed: 16/03/2023
- Estimated time: 10 hrs
- Actual time: 12 hrs
- Link to report - https://github.com/bcb420-2023/Nithilan_Manimaran/blob/main/A2_Nithilan_Manimaran.html

## Process

### Differential Gene Expression
- Revisited MDS plot from assignment 1 and found that different cell lines were clustered together.
- Designed a model based on the different cell lines to calculate p-values.
- Used the Benjamini-Hochberg FDR for multiple hypothesis testing and showed that the p-values after correction are lower.
- Created Volcano plot and Heatmap to visualize the clustering of the differentially expressed genes.

### Thresholded over-representation analysis
- Run enrichment analysisto compare over representation of genes
- Use the GO:BP data set to run enrichment analysis with a threshold of 0.05
- Run the analysis on up and down regulated genes and showed visualizations on a dot plot

## Interpretation
- Answered all questions on the report

## References
- Jin X, Demere Z, Nair K, Ali A et al. A metastasis map of human cancer cell lines. Nature 2020 Dec;588(7837):331-336. PMID: 33299191
- GEO overview. (n.d.). Nih.gov. Retrieved February 14, 2023, from https://www.ncbi.nlm.nih.gov/geo/info/overview.html
- Law CW, Alhamdoosh M, Su S, Dong X, Tian L, Smyth GK, Ritchie ME (2018). “RNA-seq analysis is easy as 1-2-3 with limma, Glimma and edgeR.” F1000Research, 5, 1408.