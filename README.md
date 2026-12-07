# Jaxlyssagwen_project
Alyssa, Gwen, and Jackson's bioinformatics project for a handbook of the following: bash/linux, R/DGE, and Python. 

#this is the R/DGE branch by Gwen<img width="750" height="1500" alt="DGEtutorial_labeledvolcano" src="https://github.com/user-attachments/assets/1be5eab3-c36c-4348-b2d0-6ad2e30e2625" />
<img width="750" height="1500" alt="DGEtutorial_labeledvolcano" src="https://github.com/user-attachments/assets/d00e82ab-fc5a-4b3f-9b2a-5c89e6dd5be1" />



[DGEtutorial_markdown.md](https://github.com/user-attachments/files/35965052/DGEtutorial_markdown.md)

#this is a markdown file for a recent DGE project I did that I'm turning into a tutorial
#R is great for making data more readable with tons of available packages that can help visualize data with plots,charts,figures, etc.
#the packages I used are below and are pretty common
#Glimma is especially useful for differntial gene expression because of the volcano plot which can show a list of genes and their relative levels of expression per sample

install.packages("tidyr")
BiocManager::install(c("Glimma", "limma", "edgeR"))

#you will also want to library these packages so they are readily usable in R

library (Glimma, limma, edgeR, tidyr)

#for DGE you will need raw sample metadata and a count matrix with genes as rows and samples as columns with the raw counts as values.
#a gene annotation file is useful as well for helping to interpret results
#all of this can usually be downloaded together from research posted to ncbi and presented as bulk rna seq files.
#this is where I found the data I used https://www.ncbi.nlm.nih.gov/geo/download/?acc=GSE181452
#you will want to set your working directory to where all these files are located
#then you can unpack/read these files into R

#first the annotation file

>annot <- read.delim("Human.GRCh38.p13.annot.tsv.gz",
+                     stringsAsFactors = FALSE, quote = "", comment.char = "")
> dim(annot)   # 39376 x 18
[1] 39376    18

#then the per-sample file

> untar("GSE181452_RAW.tar", exdir = "raw")
> files <- list.files("raw", full.names = TRUE)
> basename(files)                 #

should list 10 files
 [1] "GSM5502595_Raw_counts_thyroid_organoids_day16_rep1.csv.gz"
 [2] "GSM5502596_Raw_counts_thyroid_organoids_day16_rep2.csv.gz"
 [3] "GSM5502597_Raw_counts_thyroid_organoids_day23_rep1.csv.gz"
 [4] "GSM5502598_Raw_counts_thyroid_organoids_day23_rep2.csv.gz"
 [5] "GSM5502599_Raw_counts_thyroid_organoids_day31_rep1.csv.gz"
 [6] "GSM5502600_Raw_counts_thyroid_organoids_day31_rep2.csv.gz"
 [7] "GSM5502601_Raw_counts_thyroid_organoids_day38_rep1.csv.gz"
 [8] "GSM5502602_Raw_counts_thyroid_organoids_day38_rep2.csv.gz"
 [9] "GSM5502603_Raw_counts_thyroid_organoids_day45_rep1.csv.gz"
[10] "GSM5502604_Raw_counts_thyroid_organoids_day45_rep2.csv.gz"
> 
> x <- read.delim(files[1]) 
> head(x); dim(x)
  
  Gene.ID.D16_1
1             ,
2       A1BG,45
3             ,
4    A1BG-AS1,8
5             ,
6       A1CF,23
[1] 56530     1

#finally the matrix

> read_counts <- function(f) {
+     d <- fread(f)
+     setNames(d[[2]], d[[1]])
+ }
> lst <- lapply(files, read_counts)
> names(lst) <- gsm
> View(lst)

>counts <- do.call(cbind, lst)
> colnames(counts) <- gsm          # one column per GSM sample
> 
> dim(counts)                      # genes x samples (expect 10 columns)
[1] 56530    10
> head(counts[, 1:3])
         
         GSM5502595 GSM5502596 GSM5502597
                 NA         NA         NA
A1BG             45         20         27
                 NA         NA         NA
A1BG-AS1          8          5          0
                 NA         NA         NA
A1CF             23         15         37

#next we'll sample metadata from the series matrix

>sample_info <- data.frame(sample = colnames(counts))
>sample_info$title <- title[match(sample_info$sample, gsub('"', '', geo))]
>sample_info

  sample                                       title
1  GSM5502595   "Human Thyroid Organoid c-AMP day16_rep1"
2  GSM5502596   "Human Thyroid Organoid c-AMP day16_rep2"
3  GSM5502597   "Human Thyroid Organoid c-AMP day23_rep1"
4  GSM5502598   "Human Thyroid Organoid c-AMP day23_rep2"
5  GSM5502599   "Human Thyroid Organoid c-AMP day31_rep1"
6  GSM5502600   "Human Thyroid Organoid c-AMP day31_rep2"
7  GSM5502601 "Human Thyroid Organoid TSH DEX day38_rep1"
8  GSM5502602 "Human Thyroid Organoid TSH DEX day38_rep2"
9  GSM5502603  "Human Thyroid Organoid TSH SB day45_rep1"
10 GSM5502604  "Human Thyroid Organoid TSH SB day45_rep2"

#its important before you continue to check that sample title and group are formatted correctly

> sample_info$title <- title[match(sample_info$sample, gsub('"', '', geo))]
> sample_info[, c("sample", "title", "group")]

               sample
GSM5502595 GSM5502595
GSM5502596 GSM5502596
GSM5502597 GSM5502597
GSM5502598 GSM5502598
GSM5502599 GSM5502599
GSM5502600 GSM5502600
GSM5502601 GSM5502601
GSM5502602 GSM5502602
GSM5502603 GSM5502603
GSM5502604 GSM5502604
                                                 title
GSM5502595   "Human Thyroid Organoid c-AMP day16_rep1"
GSM5502596   "Human Thyroid Organoid c-AMP day16_rep2"
GSM5502597   "Human Thyroid Organoid c-AMP day23_rep1"
GSM5502598   "Human Thyroid Organoid c-AMP day23_rep2"
GSM5502599   "Human Thyroid Organoid c-AMP day31_rep1"
GSM5502600   "Human Thyroid Organoid c-AMP day31_rep2"
GSM5502601 "Human Thyroid Organoid TSH DEX day38_rep1"
GSM5502602 "Human Thyroid Organoid TSH DEX day38_rep2"
GSM5502603  "Human Thyroid Organoid TSH SB day45_rep1"
GSM5502604  "Human Thyroid Organoid TSH SB day45_rep2"
                 group
GSM5502595    cAMP_d16
GSM5502596    cAMP_d16
GSM5502597    cAMP_d23
GSM5502598    cAMP_d23
GSM5502599    cAMP_d31
GSM5502600    cAMP_d31
GSM5502601 TSH_DEX_d38
GSM5502602 TSH_DEX_d38
GSM5502603  TSH_SB_d45
GSM5502604  TSH_SB_d45

#i had to set some non-integer data to zero 

>counts <- counts[rowSums(is.na(counts)) == 0, ]
dim(counts)

#now we'll run DESeq2

>library(DESeq2)
dds <- DESeqDataSetFromMatrix(countData = counts, colData = sample_info, design = ~ group)
dds <- dds[rowSums(counts(dds)) >= 10, ]
dds <- DESeq(dds)
resultsNames(dds)

#you can now start comparing data
#for my full project I had compared each sample with the next time frame *day16vsday23* *day23 vsday32* etc. but for this tutorial I will just show initial vs final

> res_45_vs_16 <- results(dds, contrast = c("group", "TSH_SB_d45", "cAMP_d16"))
>head(res_45_vs_16[order(res_45_vs_16$padj), ])


        baseMean log2FoldChange     lfcSE      stat
       <numeric>      <numeric> <numeric> <numeric>
PRTG     6059.46       -4.05529 0.0893013  -45.4113
TG      22530.11        9.45578 0.1367709   69.1359
SLC7A2   2436.27        4.90720 0.1284169   38.2131
FREM2   13845.10       -2.46680 0.0687908  -35.8594
DLK1     1984.92        5.42675 0.1702259   31.8797
DIO2     3220.59        3.87121 0.1297250   29.8416
             pvalue         padj
          <numeric>    <numeric>
PRTG    0.00000e+00  0.00000e+00
TG      0.00000e+00  0.00000e+00
SLC7A2 1.70897e-319 1.15942e-315
FREM2  1.31211e-281 6.67637e-278
DLK1   5.10259e-223 2.07706e-219
DIO2   1.12712e-195 3.82338e-192

#this code converts our earlier DESeq2 results into a regular data frame to plot

> res_df <- as.data.frame(res_45_vs_16)
> res_df$GeneID <- rownames(res_df)
> 
> sig <- subset(res_df, padj < 0.05 & abs(log2FoldChange) > 1)
> nrow(sig)

#and finally we're ready for our volcano!

> plot(res_df$log2FoldChange, -log10(res_df$padj), pch = 20, col = "grey60",
+      xlab = "log2 fold change (d45 vs d16)", ylab = "-log10 adjusted p-value")
> points(sig$log2FoldChange, -log10(sig$padj), pch = 20, col = "firebrick")
> abline(v = c(-1, 1), h = -log10(0.05), lty = 2)

#beautiful!!!
#now to label a few thyroid genes and make a prettier volcano try this

>plot(res_df$log2FoldChange, -log10(res_df$padj), pch = 20, col = "grey60",
+      xlab = "log2 fold change (d45 vs d16)", ylab = "-log10 adjusted p-value")
> points(sig$log2FoldChange, -log10(sig$padj), pch = 20, col = "firebrick")
> abline(v = c(-1, 1), h = -log10(0.05), lty = 2)
> #
> res_df$nlp <- pmin(-log10(res_df$padj), 300)
> sig <- subset(res_df, padj < 0.05 & abs(log2FoldChange) > 1)
> 
> plot(res_df$log2FoldChange, res_df$nlp, pch = 20, col = "grey60",
+      xlab = "log2 fold change (d45 vs d16)", ylab = "-log10 adjusted p-value (capped at 300)")
> points(sig$log2FoldChange, sig$nlp, pch = 20, col = "firebrick")
> abline(v = c(-1, 1), h = -log10(0.05), lty = 2)
> 
> # label a few known thyroid genes
> lab <- res_df[res_df$GeneID %in% c("TG", "DIO2", "PRTG", "FREM2", "DLK1", "SLC7A2"), ]
> text(lab$log2FoldChange, lab$nlp, labels = lab$GeneID, pos = 3, cex = 0.7)

#make sure you save your plot so you can print it out and put it on your fridge!
#you did it! good job!

<img width="750" height="1500" alt="DGEtutorial_labeledvolcano" src="https://github.com/user-attachments/assets/0318103e-e731-42a9-a091-e01d04568d00" />


