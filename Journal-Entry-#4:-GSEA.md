# Objective   
* Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA preranked analysis using the following parameters.

> started: 2023/03/21 
  
> Finished: 2023/03/21
  
> Time estimated: 1h  
 
> Time took: 2h  

# Procedure
1. Download the [GSEA Java GUI](http://www.gsea-msigdb.org/gsea/downloads.jsp), choose the windows version for my computer.
2. Download the [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk) using GitHub URL.
3. Download the newest Bader lab data [Baderlab geneset](http://download.baderlab.org/EM_Genesets/March_02_2023/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_March_02_2023_symbol.gmt) collection from March 1, 2021 containing GO biological process, no IEA and pathways.
4. Upload using the Load Data icon on GSEA. 
5. Using parameters of maximum geneset size of 200, minimum geneset size of 15, and gene set permutation.
6. Ran GSEA Preranked with the parameters above. 


# Results:
**1. Explain the reasons for using each of the above parameters.**  
* Mesenchymal vs. immunoreactive rank is the actual ranked list of gene expressions we're trying to analyze. It will compare ovarian cancer subtypes: the mesenchymal genes with positive scores to immunoreactive genes with negative scores.
* The Baderlab geneset parameter specifies the geneset used for the GSEA analysis. In this case, we are focusing on collection from March 1, 2021, and "no IEA" would filter those datasets without experiment-validated, allowing more authorized results.
* Setting a maximum geneset size allows us to concentrate on genesets that are pertinent to our research, whereas a minimum geneset size eliminates gene sets that are insignificant due to their small size.   
* The gene set permutation randomly reassigns genes to genesets to recalculate ES.

**2. What is the top gene set returned for the Mesenchymal subtype? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets, answer the below questions: What is its pvalue, ES, NES and FDR associated with it? How many genes in its leading edge? What is the top gene associated with this geneset?**
* The top gene set returned for the **Mesenchymal subtype** is **HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION**:

   pvalue: 1e-10

   ES: 0.86

   NES: 2.57

   FDR: 4.281452e-09

   108 genes in its leading edge.

   The top gene: FBN1.   

* The top gene set returned for the **Immunoreactive subtype** is **HALLMARK_INTERFERON_ALPHA_RESPONSE** :

   pvalue: 1e-10

   ES: -0.86

   NES: -2.98

   FDR: 4.281452e-09

   67 genes in its leading edge.

   The top gene SAMD9.

# Conclusion
* The Gene Set Enrichment Analysis (GSEA) is a powerful tool for analyzing high-throughput gene expression data. By comparing gene expression profiles to a pre-defined set of gene sets, GSEA can identify pathways and biological processes that are differentially regulated between different experimental conditions or phenotypes. 
* GSEA is widely used in both basic and clinical research, and it can provide valuable insights into the molecular mechanisms underlying complex biological phenomena. However, the correct interpretation of GSEA results requires careful consideration of various factors, including the choice of gene sets, the statistical significance threshold, and the biological context of the analysis. Therefore, GSEA should be used in conjunction with other complementary approaches to achieve a more comprehensive understanding of complex biological systems.

# Reference:
Subramanian, A., Kuehn, H., Gould, J., Tamayo, P., & Mesirov, J. P. (2007). GSEA-P: a desktop application for Gene Set Enrichment Analysis. Bioinformatics, 23(23), 3251-3253.

