## Overview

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

## Libraries Used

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

## Input Data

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
