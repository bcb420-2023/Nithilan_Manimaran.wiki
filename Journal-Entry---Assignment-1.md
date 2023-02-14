## Objective
Selecting an expression dataset that is of interest\
Started: 10/02/2023\
Completed: 14/02/2023\
Estimated time: 10 hrs\
Actual time: 15 hrs

## Procedure
- Look through the GEO database to find relevant studies that:
  - Focus on human cells
  - Use high throughput sequencing
  - Have a supplementary counts matrix
  - and, has been published recently (within the last 10 yrs)
  - This step had to be done twice as the initial selected dataset had to publicaiton
- Retrieve the supplemental files and clean the data as needed
  - The counts data was already attached to different gene tags
  - No outliers were able to be removed since there was not enough evidence to set them apart
  - The data for each cell line was merged to get counts
- Normalize the counts data
  - The counts matrix that was cleaned up was normalized using the TMM method since this allows to show the differentiation of how each cell line is represented.
- Interpretation
  - The counts data was used to plot a MDS graph to show the disperssion between cell lines
  - The normalized counts were used to plot histograms for each cell line to show the distribution between gene types.
## Conclusion
The counts data from the paper was processed by the author but additional normalization has been added and the normalized data is ready for further analysis.
## References
- Jin X, Demere Z, Nair K, Ali A et al. A metastasis map of human cancer cell lines. Nature 2020 Dec;588(7837):331-336. PMID: 33299191
- GEO overview. (n.d.). Nih.gov. Retrieved February 14, 2023, from https://www.ncbi.nlm.nih.gov/geo/info/overview.html
- Law CW, Alhamdoosh M, Su S, Dong X, Tian L, Smyth GK, Ritchie ME (2018). “RNA-seq analysis is easy as 1-2-3 with limma, Glimma and edgeR.” F1000Research, 5, 1408.
- Lectures 4, 5 on data selection and processing