## Part 5: Functional enrichment analysis

### Overview

Functional enrichment analysis is a key step after identifying differentially expressed genes (DEGs).
Instead of looking at individual genes, we ask:

- Are certain biological processes overrepresented in DEGs?

- Do DEGs cluster into known molecular pathways?

Two widely used approaches are:

- Gene Ontology (GO) Enrichment → groups genes by biological process (BP), molecular function (MF), or cellular component (CC).

- KEGG Pathway Enrichment → groups genes into molecular pathways (e.g., signaling, metabolism).

In this hands-on tutorial, we use DESeq2-derived DEGs (Ensembl IDs) and run GO and KEGG enrichment separately for two gene sets:

- ```sig_genes_unique``` → non-redundant DEGs across comparisons
- ```sig_genes_redundant``` → redundant DEGs (from multiple comparisons)

### Libraries Used

We rely on the Bioconductor ecosystem for enrichment analysis:

|Package|Purpose|
|:---:|:---:|
|clusterProfiler|	Core enrichment analysis (GO, KEGG, GSEA, etc.)|
|org.Hs.eg.db|	Human gene annotation database (maps Ensembl ↔ Entrez IDs ↔ Symbols)|
|enrichplot|	Visualization of enrichment results (barplots, dotplots)|
|tidyverse|	General data handling (optional, for preprocessing)|

Install the packages:
````r
# CRAN
install.packages("tidyverse")

# Bioconductor
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install(c("clusterProfiler", "org.Hs.eg.db", "enrichplot"))

````

### Input Data

You need two gene lists (Ensembl IDs, one per line), we already have the list from the previous analysis:
Example:
````
ENSG00000000460
ENSG00000003393
ENSG00000003989
ENSG00000004399
...
````

⚡ Step 1. Load Libraries
````r
sig_genes_unique <- read.table("sig_genes_unique.txt", stringsAsFactors = FALSE)[,1]
sig_genes_redundant <- read.table("sig_genes_redundant.txt", stringsAsFactors = FALSE)[,1]
````
⚡ Step 2. Load Genes
````r
sig_genes_unique <- read.table("sig_genes_unique.txt", stringsAsFactors = FALSE)[,1]
sig_genes_redundant <- read.table("sig_genes_redundant.txt", stringsAsFactors = FALSE)[,1]
````
⚡ Step 3. Convert Ensembl → Entrez IDs
ClusterProfiler works best with Entrez IDs, so we map:
````r
gene.df.unique <- bitr(sig_genes_unique,
                       fromType = "ENSEMBL",
                       toType = "ENTREZID",
                       OrgDb = org.Hs.eg.db)

gene.df.redundant <- bitr(sig_genes_redundant,
                          fromType = "ENSEMBL",
                          toType = "ENTREZID",
                          OrgDb = org.Hs.eg.db)
````

⚡ Step 4. GO Enrichment (Biological Process)

````r
ego_unique <- enrichGO(gene         = gene.df.unique$ENTREZID,
                       OrgDb        = org.Hs.eg.db,
                       keyType      = "ENTREZID",
                       ont          = "BP",
                       pAdjustMethod= "BH",
                       pvalueCutoff = 0.05)

ego_redundant <- enrichGO(gene       = gene.df.redundant$ENTREZID,
                          OrgDb      = org.Hs.eg.db,
                          keyType    = "ENTREZID",
                          ont        = "BP",
                          pAdjustMethod= "BH",
                          pvalueCutoff = 0.05)

# Save tables
write.csv(as.data.frame(ego_unique), "GO_enrichment_unique.csv", row.names = FALSE)
write.csv(as.data.frame(ego_redundant), "GO_enrichment_redundant.csv", row.names = FALSE)

# Visualize
pdf("GO_barplot_unique.pdf")
barplot(ego_unique, showCategory = 20, title = "GO Enrichment (Unique)")
dev.off()

pdf("GO_dotplot_redundant.pdf")
dotplot(ego_redundant, showCategory = 20, title = "GO Enrichment (Redundant)")
dev.off()

````

⚡ Step 5. KEGG Enrichment
````r
ekegg_unique <- enrichKEGG(gene         = gene.df.unique$ENTREZID,
                           organism     = 'hsa',   # human
                           keyType      = "kegg",
                           pvalueCutoff = 0.05)

ekegg_redundant <- enrichKEGG(gene      = gene.df.redundant$ENTREZID,
                              organism  = 'hsa',
                              keyType   = "kegg",
                              pvalueCutoff = 0.05)

# Save tables
write.csv(as.data.frame(ekegg_unique), "KEGG_enrichment_unique.csv", row.names = FALSE)
write.csv(as.data.frame(ekegg_redundant), "KEGG_enrichment_redundant.csv", row.names = FALSE)

# Visualize
pdf("KEGG_barplot_unique.pdf")
barplot(ekegg_unique, showCategory = 20, title = "KEGG Enrichment (Unique)")
dev.off()

pdf("KEGG_dotplot_redundant.pdf")
dotplot(ekegg_redundant, showCategory = 20, title = "KEGG Enrichment (Redundant)")
dev.off()
````

### 📊 **Outputs**

- Tables: CSV files for GO & KEGG enriched terms
- Plots: barplots + dotplots as PDF

### ✅ **Summary**

- We mapped Ensembl IDs → Entrez IDs for compatibility.
- Performed GO Biological Process enrichment for unique and redundant DEGs.
- Performed KEGG pathway enrichment for the same sets.
- Saved results as tables and plots for interpretation.

> **Exercise**: I created an R script [here](https://github.com/SequAna-Ukon/VTK_CF/blob/main/bostrom/bostrom_GSEA.R) that contains all Functional Enrichment Analysis steps, including plotting. Run it and download the outputs, and compare them with the results in the article.
 