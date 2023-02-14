# Objectives
Select human RNAseq data from GEO and process the data to prepare for further analyses.<be>

***

Date started: 2/10/2023<br>
Date finished: 2/14/2023<br>
Time estimated: 48h<br>
Time took: 48h<br>

# Progress
1. Select a GEO dataset from GEOmetadb.
2. Access the basic statistics of the chosen GEO dataset.
3. Do mapping, data cleaning, and grouping for the dataset.
4. Normalization and creating charts.

#Dataset Selection
* The following code is used in step 1 to choose my GEO dataset from GEOmetadb

`#Setting up GEPmetadb
```{r}
if(!file.exists('GEOmetadb.sqlite')) getSQLiteFile()
```
#Connect to the newly downloaded GEO meta data database
```{r}
con <- dbConnect(SQLite(),'GEOmetadb.sqlite')
```
#Data selection
I create a sql searches in the GEOmetadb.sqlite, looking for dataset with submission date after 2013, associated with diabetes, homo sapians, and high-throughput sequencing.
```{r}
sql <- paste("SELECT DISTINCT gse.title,gse.gse, gpl.title,",
             " gse.submission_date,",
             " gse.supplementary_file",
             "FROM",
             "  gse JOIN gse_gpl ON gse_gpl.gse=gse.gse",
             "  JOIN gpl ON gse_gpl.gpl=gpl.gpl",
             "WHERE",
             "  gse.submission_date > '2013-01-01' AND",
             "  gse.title LIKE '%diabetes%' AND", 
             "  gpl.organism LIKE '%Homo sapiens%' AND",
             "  gpl.technology LIKE '%high-throughput seq%' ",
             "  ORDER BY gse.submission_date DESC",sep=" ")

rs <- dbGetQuery(con,sql) ##put the result of search into a variable
head(rs) #Show the 6 top results
```
#Break the file names up and just get the actual file name
```{r}
unlist(lapply(rs$supplementary_file,
              FUN = function(x){x <- unlist(strsplit(x,";")) ;
              x <- x[grep(x,pattern="txt",ignore.case=TRUE)];
                tail(unlist(strsplit(x,"/")),n=1)})) [1:30]

counts_files <- rs$supplementary_file[grep(rs$supplementary_file,
                                           pattern = "count", ignore.case = TRUE)]

```

#The datasets choosed is GSE150621. The following step is data exploration of the dataset chose. `

* The results are:
`[1] "GSE162689_raw_counts_all.txt.gz"                  "GSE160472_islet_snATAC.cluster_labels.txt.gz"     "GSE160472_islet_snATAC.cluster_labels.txt.gz"    
 [4] "GSE160473_KCNQ1enh_deletion.counts.txt.gz"        "GSE156121_THP1-DRAIR_rep2-1e-5_peaks.txt.gz"      "GSE156061_raw_counts.txt.gz"                     
 [7] "GSE150621_read_counts.txt.gz"                     "GSE142385_raw_gene_counts.txt.gz"                 "GSE140627_UrineSedimentNormalizedCounts.txt.gz"  
[10] "GSE137136_matrix.htseq-count.txt.gz"              "GSE136053_RNAseq-FPKM.txt.gz"                     "GSE135076_scRNA_barcode_16bps.txt.gz"            
[13] "GSE131320_readme.txt.gz"                          "GSE129112_scRNA-seq_ps-data.txt.gz"               "GSE128289_raw_methylationMatrix.txt.gz"          
[16] "GSE120024_RADAR_diffPeaks.txt.gz"                 "GSE117454_RNA_seq_matrix.txt.gz"                  "GSE116369_Combined_Normalized_counts.txt.gz"     
[19] "GSE114051_Processed_gene_expression_RPKMs.txt.gz" "GSE112594_raw_counts_TN-05.txt.gz"                "GSE112341_Treg_transcripts_fpkm.txt.gz"          
[22] "GSE110914_raw_counts_T1D_neutrophils.txt.gz"      "GSE106177_matrix.txt.gz"                          "GSE104674_rawCounts.txt.gz"                      
[25] "GSE96562_raw_counts_clone_single_cell.txt.gz"     "GSE96563_raw_counts_clone_bulk.txt.gz"            "GSE96564_raw_counts_influenza_CD8.txt.gz"        
[28] "GSE96568_raw_counts_T1D_single_cell.txt.gz"       "GSE90028_processed_data_file.txt.gz"              "GSE85527_metrics_AbATE_single_cell_libs.txt.gz"  `
* I chosed the 7th dataset: **GSE150621**.

#Data Accessing, Cleaning, Mapping, and the Normalization:
* See the R notebook: [assignment 1 html](https://github.com/bcb420-2023/Tianyan_Zhou/blob/main/A1.html)

# Conclusion and Outlook:
* Data cleaning and normalization are essential steps before doing any downstream analysis.
* Density plot and box plot can be used to demonstrate the distribution of dataset.
* Outlook: learn how to map the updated alias of HUGO symbols to their current versions, and start the expression analysis study for the next assignment.




