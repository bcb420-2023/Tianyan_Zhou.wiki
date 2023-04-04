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
1. Download the genesets from Bader's lab from `https://download.baderlab.org/EM_Genesets/current_release/Human/symbol/`. I selected the latest file with GOBP and all pathways "Human_GOBP_AllPathways_no_GO_iea_March_02_2023_symbol.gmt". In GSEA, I first loaded two files: the geneset database from Bader's lab and the ranks.rnk file, which was generated in the above step. 

2. Then I ran GSEA using the parameters of 
* Number of permutation: 1000
* Max size: 500
* Min size: 15
<br/>
![image](https://user-images.githubusercontent.com/91225124/229880873-dcbc6860-3bc4-4d58-b921-55a35fa4861e.png)

3. Wait for a few minutes and open the results.
![image](https://user-images.githubusercontent.com/91225124/229881132-4af95c81-11b9-493c-b397-2dcc8cd6edde.png)

## Results:
* The down-regulated genesets are similar to assignment 2's result, focusing on the immune response. However, many up-regulated protein syntheses did not occur in the results of A2. This is a straightforward comparison because the top 20 up-regulated pathways are all made up of different kinds of protein, while the ones in A2 focus on other different ones. 
* An overview of the up-regulated pathways:
![image](https://user-images.githubusercontent.com/91225124/229881834-ee888a35-59a6-44b1-a168-e002b11a1446.png)
![image](https://user-images.githubusercontent.com/91225124/229881721-028b5cf7-3ba8-413f-b5d4-8dbaa6c1f147.png)
* down-regulated pathways:
![image](https://user-images.githubusercontent.com/91225124/229881887-a245e69a-280d-4578-be30-377a786989bf.png)
![image](https://user-images.githubusercontent.com/91225124/229881986-371cbfb9-a1f7-4945-a948-2a5214787122.png)



* Visualize Gene set Enrichment Analysis in Cytoscape:   
1. Download [Cytoscape(3.9.1)](https://cytoscape.org/), and load the GSEA file folder into the network following the pipeline`https://cytoscape.org/cytoscape-tutorials/protocols/enrichmentmap-pipeline/#/`.
2. Adjust the threshold of the network, and record them. I used the threshold for node cutoff of Q-value of 0.01 and edge cutoff of 0.375. The blue nodes are the downregulated pathways, and the reds are the upregulated ones.
3. Annotate the network using Annotate interface, and adjust the network to remove the overlapped regions.
4. Make a publication-ready figure by using the "publication-ready" in the "EnrichmentMap" control panel, and then make a legend using the "show legend" button.
5. Collapse the network to find the themes.

## Result:

![Figure 1. Overview of the original network](https://user-images.githubusercontent.com/91225124/229887047-6f74f048-9f2e-4ea9-bb68-13a3f1b8be9c.png)
**Figure 1:** The basic overview of the geneset pathways generating by the default threshold.
<br/>
![Figure 2. The largest main network](https://user-images.githubusercontent.com/91225124/229887389-8670d306-b344-4566-ab67-088314dcf319.png)
**Figure 2:** The most interconnected focus of the geneset pathways generating by the default threshold.
<br/>
![Figure 3. The annotated network](https://user-images.githubusercontent.com/91225124/229887848-27c643ae-7f88-4fb2-9828-4f253c303e36.png)
**Figure 3:** The annotated gene pathways generated using the AutoAnnotate app.
<br/>
![Figure 4. A publication-ready network](https://user-images.githubusercontent.com/91225124/229888022-43215221-ab55-4ffb-8232-755d0172c245.png)
**Figure 4:** The publication ready figure of the genesets.
<br/>
![Figure 5. The legends for figure 4](https://user-images.githubusercontent.com/91225124/229888192-48cc030a-c771-401c-8012-13965f5dd347.png)
**Figure 5:** The legends for figure 4. 
<br/>







 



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

 




