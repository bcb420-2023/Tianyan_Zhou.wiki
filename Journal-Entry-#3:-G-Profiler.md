# Objective   

The goal is to explore the usage of [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) using the dataset [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) provided on Quercus. 

> started: 2023/03/07 
  
> Finished: 2023/03/07 
  
> Time estimated: 1h  
 
> Time took: 2h  

# Procedure
1. Go to **[g:profiler](https://biit.cs.ut.ee/gprofiler/gost)**, copy the list from **[genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt)** into the **Query** section. In the **Data source** section under the** Options** section, select **GO biological process, Reactome, and WikiPathways **, then run the query.
2. Look at each data source's top hit term.
3. press the arrow on the right to the **stats** section in the results, and check the number of each genelist. T refers to "term", Q refers to "query," and T intersects Q refers to the intersected genes occurred both in the term and my query.
4. Under the **Term size** section, change the default value from  1-10000 to **5-200**, and then observe the changes in the top hit of each data source. 
5. I google the four ovarian cancer subtypes and determine which subtype this gene list would most likely refer to according to the returning top-hit terms. 
6. Looking at the rightmost individual gene expression section of the running result, record the relevant terms to the first gene, "TFEC." 

# Results:
**1. What is the top term returned in each data source?**   

**Reactome**: Immune System, REAC:R-HSA-168256   
 
**GO biological process**: immune system process, [GO:0002376]   

**Wiki pathways**: Allograft rejection, WP:WP2328   


**2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**

[REAC:R-HSA-168256](https://biit.cs.ut.ee/gprofiler/convert?organism=hsapiens&query=REAC:R-HSA-168256): 2041  

[GO:0002376](https://biit.cs.ut.ee/gprofiler/convert?organism=hsapiens&query=GO:0002376): 2683

[WP:WP2328](https://biit.cs.ut.ee/gprofiler/convert?organism=hsapiens&query=WP:WP2328): 88


**3. How many genes from our query are found in the above genesets?**

[REAC:R-HSA-168256](https://biit.cs.ut.ee/gprofiler/convert?organism=hsapiens&query=REAC:R-HSA-168256): 220  

[GO:0002376](https://biit.cs.ut.ee/gprofiler/convert?organism=hsapiens&query=GO:0002376): 290

[WP:WP2328](https://biit.cs.ut.ee/gprofiler/convert?organism=hsapiens&query=WP:WP2328): 32 

**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

The top hit for **Reactome** changed to Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell(REAC:R-HSA-198933), and for **GO biological process** changed to antigen processing and presentation (GO:0019882). 
The top hit for **wiki pathway** did not change. 


**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

Primary ovarian high-grade serous carcinoma (HGSC) has been classified into 4 molecular subtypes: Immunoreactive, Proliferative, Differentiated, and Mesenchymal (Mes), of which the Mes subtype (Mes-HGSC) is associated with the worst clinical outcomes.
The top hits of Reactome, biological process and wiki pathway of this list are all related to the immune system, therefore, I think it represents the immunoreactive subtype of ovarian cancer most likely. 


**6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

Limiting the term size to be between 1-10000, TFEC is found to be related to several GO:BP processes, relating to:
response to stimulus   
response to stress   
cellular response to stimulus   
positive regulation of biological process   
positive regulation of cellular process   
positive regulation of macromolecule metabolic process   
positive regulation of metabolic process   
negative regulation of cellular process   
negative regulation of biological process   
regulation of gene expression   
regulation of macromolecule metabolic process   
regulation of metabolic process   
positive regulation of nitrogen compound metabolic process   
negative regulation of metabolic process   
positive regulation of cellular metabolic process   
response to abiotic stimulus   
positive regulation of cellular biosynthetic process

# Reference:
Kolberg, L., Pinheiro, B. A., Reimand, J., & Vilo, J. (2021). GOSt: a tool for identifying the most significant biological processes groups and ranking their relative importance. BMC bioinformatics, 22(1), 1-11. doi: 10.1186/s12859-021-04222-4

Hu, Y., Raz, Y., Haro, M., Recouvreux, M. S., Taylan, E., Lester, J., Millstein, J., Walts, A. E., Karlan, B. Y., & Orsulic, S. (2020). Are Epithelial Ovarian Cancers of the Mesenchymal Subtype Actually Intraperitoneal Metastases to the Ovary? Frontiers in Cell and Developmental Biology, 8. https://doi.org/10.3389/fcell.2020.00647