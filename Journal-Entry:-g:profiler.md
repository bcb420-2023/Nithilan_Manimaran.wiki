## Objective

Run an enrichment analysis on https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt using g:profiler and answer given questions listed below.

Estimated time: 1 hour
Actual time: 1 hour

## Procedure

- Copy the given gene list from https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt into the g:profiler query box
- Select datasources to be only Reactome, Go biological process, and WikiPathways
- Set hypothesis testing to Benjamini hochberg
- Answer questions from analyzing the given results from running the query

## Questions

### What is the top term returned in each data source?
GO: immune system process 
Reactome: immune system 
WikiPathways: Allograft rejection

### How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

GO: 2683 
Reactome: 2041
WikiPathways: 88

### How many genes from our query are found in the above genesets?

GO: 1449
Reactome: 131
WikiPathways: 59

### Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes. the updated results are - 
GO: Antigen processing and presentation
Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell
WikiPathways: Allograft rejection

### Which of the 4 ovarian cancer expression subtypes do you think this list represents?

This list could represent immunoreactive ovarian cancer based on the gene list having pathways related to the immune system.

References

Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo: g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update) Nucleic Acids Research 2019; [doi:10.1093/nar/gkz369](https://doi.org/10.1093/nar/gkz369) [[PDF](https://biit.cs.ut.ee/gprofiler/gprofiler_nar_2019.pdf)].