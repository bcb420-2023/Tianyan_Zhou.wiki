# Objectives
* Using the ranked dataset obtained in [Assignment 2](https://github.com/bcb420-2023/Tianyan_Zhou/blob/main/A2_TianyanZhou.Rmd), perform non-threshold analysis using [GSEA](https://www.gsea-msigdb.org/gsea/index.jsp) and visualize the network using [Cytoscape](https://cytoscape.org/)
<be>
* Document the work done for [Assignment 3](https://github.com/bcb420-2023/Tianyan_Zhou/blob/main/A3_TianyanZhou.Rmd)

Date started: 4/1/2023<br>
Date finished: 4/4/2023<br>
Time estimated: 4days<br>
Time took: 4days<br>

# Introduction: recap from assignment 1 and assignment 2
1. introduce the basic information of [GSE150621](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE150621), and the basic statistics from assignment 1 and assignment 2. 
2. Re-demonstrate the truck of codes in assignment 2, which performs differential gene expression analysis using the EdgeR method on a dataset obtained from GEO (Gene Expression Omnibus). The dataset is read from a text file containing normalized counts, and the samples are classified into groups based on their labels. The top differentially expressed genes are then identified using the EdgeR method, and the results are exported as a ranked list in a tab-separated text file.This ranked file is going to be used for the GSEA analysis for the next steps. 

#  Non-thresholded Gene set Enrichment Analysis
1. Download 

# Results:

* A simple limma model only considering the case/control group:
![image](https://user-images.githubusercontent.com/91225124/225381506-1aa6099e-c4ce-490c-8452-c9ed9e320c74.png)

* A limma model created with the addition of the gender variable into the model:
![image](https://user-images.githubusercontent.com/91225124/225381864-38715273-745d-43ed-a6ed-c9631bb3ec45.png)

* A model with the QLF model:
![image](https://user-images.githubusercontent.com/91225124/225382095-c1c38cb3-bdc6-4f00-a63b-29d3048d0a3e.png)

* Volcano plot of the amount of differentially expressed genes, with the interested gene IFI4 shown in green.
![image](https://user-images.githubusercontent.com/91225124/225468751-6cd4d071-f388-4422-96ad-8fc588b896b6.png)

* Heatmaps: 2 heatmaps were created based on the limma model considering groups and genders, QLF model 
![image](https://user-images.githubusercontent.com/91225124/225381714-77c27078-4662-42fd-bcc1-3bd9f7fb244f.png)
![image](https://user-images.githubusercontent.com/91225124/225382386-c2cd1162-e2c0-42fb-b754-bba2beb6f957.png)

* The top 30 Down-regulated genes:
![image](https://user-images.githubusercontent.com/91225124/225380932-0566a65a-c1c2-4a76-aafd-80c77fc2673b.png)
* The top 20 up-regulated genes:
![image](https://user-images.githubusercontent.com/91225124/225381238-0445ae5f-d5e9-467c-aedd-dddc5f20a1e9.png)

* G-Profiler:   
 
Results using both the upregulated and downregulated genes:   
The top-hit for GO:BP term is negative regulation of the viral process, interferon alpha/beta signaling for Reactome, and type I interferon induction and signaling during SARS-CoV-2 infection.   
      
Results only using the upregulated genes:   
Positive regulation of BMP signaling pathway FOR GO:BP, Loss of Function of FBXW7 in Cancer and NOTCH1 Signaling for Reactome, and Clock-controlled autophagy in bone metabolism for wikiPathways.   

Results only using the downregulated genes:   
Negative regulation of viral process for GO:BP, Interferon alpha/beta signaling for Reactome, and Type I interferon induction and signaling during SARS-CoV-2 infection.



# Conclusion and Outlook:
* The original paper shows that the top 10 differentially expressed genes are all in my down-regulated gene list, which supports my approach.
* It shows that the most likely pathways involved have very closed related to the role of pattern recognition of bacteria and viruses, Interferon signaling, cytokines and chemokines in inflammation, the role of cytokines in mediating communication between immune cells. And these results are also supported by the original paper's conclusion. 
* Differential models, p-value, and method selected in the analytic process lead to slightly different but overall similar results of gene lists.

# References:
Bayer, Avraham, Nicholas J Lennemann, Yingshi Ouyang, John C Bramley, Stefanie Morosky, Ernesto Torres De Azeved Marques, Sara Cherry, Yoel Sadovsky, and Carolyn B Coyne. 2016. “Type III Interferons Produced by Human Placental Trophoblasts Confer Protection Against Zika Virus Infection.” Cell Host & Microbe 19 (5): 705–12.  

Benjamini, Yoav, and Yosef Hochberg. 1995. “Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing.” Journal of the Royal Statistical Society: Series B (Methodological) 57 (1): 289–300.   

Pinney, Sara E, Apoorva Joshi, Victoria Yin, So Won Min, Cetewayo Rashid, David E Condon, and Paul Zhipang Wang. 2020. “Exposure to Gestational Diabetes Enriches Immune-Related Pathways in the Transcriptome and Methylome of Human Amniocytes.” The Journal of Clinical Endocrinology & Metabolism 105 (10): 3250–64.   

Kolberg, Liis, Uku Raudvere, Ivan Kuzmin, Jaak Vilo, and Hedi Peterson. 2020. “Gprofiler2–an r Package for Gene List Functional Enrichment Analysis and Namespace Conversion Toolset g: Profiler.” F1000Research 9.

* For complete references, including the R packages, please refer to the a2.bib file. 

 




