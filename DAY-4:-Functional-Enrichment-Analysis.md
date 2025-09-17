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

<html>
<body>
<!--StartFragment--><html><head></head><body>
Package | Purpose
-- | --
clusterProfiler | Core enrichment analysis (GO, KEGG, GSEA, etc.)
org.Hs.eg.db | Human gene annotation database (maps Ensembl ↔ Entrez IDs ↔ Symbols)
enrichplot | Visualization of enrichment results (barplots, dotplots)
tidyverse | General data handling (optional, for preprocessing)

</body></html><!--EndFragment-->
</body>
</html>