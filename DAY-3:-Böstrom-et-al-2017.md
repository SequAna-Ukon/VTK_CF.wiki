## Part 1: preprocessing:
- We will switch to work on SequAna's server starting from this step.

For Boström there is a single fastq file per sample.

> **Exercise**: Open up the fastq file and have a look at it. Can you deduce the structure of the fastq format from this file? What is the /1 at the end of the reads? How about those quality scores, what use will we make of them?


### Quality Control:
The first step is always to assess the quality of the raw reads using tools like [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) to identify any issues needing attention.

````bash
fastqc [raw reads].fastq.gz
````

> **Exercise**: Make sure to install fastqc in your environment then download resulted .html files to your local computer and answer the following questions:

A. How many reads are in the files?

B. What are the average read lengths? What does this tell us about the quality?

C. What is the average base quality and what accuracy do we expect?


It's common practice to remove low-quality bases at the beginning and ends of reads and to check for and remove adapters?

> **Exercise**: Discuss: Why are there still adapters in my sequences if the sequencing starts after the adapters?

There are a couple of options for removing low-quality bases and adapters.

> **Exercise**: Have a look at a couple of the options: [fastp](https://github.com/OpenGene/fastp) and [trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic). Specifically, see if you can resolve any differences between the programs. Is one easier to use than the others? Do they all have the same functionality? Let's say you want to remove adapters and trim for quality score at the beginning and end of the read at a phred score of 20.

[What is a phred score?](https://en.wikipedia.org/wiki/Phred_quality_score)

I've worked with each of these over the years. For ease of speed, I like fastp.

> **Exercise**: Although we downloaded all of the sequencing files from all of the boström samples, we're only interested in those samples that are HeLa cells. Delete the SymLinks you created that relate to the U20S cells. Do you remember where to find the information about which SRRs relate to which samples? Do you remember the bostrom_meta.csv file that I created? Perhaps you could look in there also?

> **Exercise**: Install fastp and run it on each of the samples. Set the quality threshold to 20. Think about where the outputs from running fastp will go.

```bash
fastp  -q 20 -i [raw_reads].fastq.gz -o [clean_reads].fastq.gz -h [raeds].html
````

## Part 2: Preparing the reference

> **Exercise**: Discuss: What do you think is the next step after pre-processing? It's important to have a good overview of what you are trying to achieve and how.

It's time to map and count!

When it comes to mapping we have several options available to us.

These can largely be categorized into two:
- map the reads to a genome and then count them
- pseudo-align the reads to a transcriptome

[What is mapping?](https://training.galaxyproject.org/training-material/topics/sequence-analysis/tutorials/mapping/tutorial.html)

[What is a splice-aware aligner?](https://www.biostars.org/p/175454/)

[What is pseudo-alignment?](https://tinyheero.github.io/2015/09/02/pseudoalignments-kallisto.html)

> **Exercise**: Discuss: Understanding that pseudo aligners generally map to a transcriptome whereas traditional splice-aware mappers such as STAR map to a genome, can you think of a downside to working with a pseudo-aligner?

We're going to go the pseudo-alignment route with [kallisto](https://pachterlab.github.io/kallisto/): it's fast and does exactly what we need. As we're working with Human data, there is a well-established set of transcripts to map to (the transcriptome).

I've downloaded the Ensembl transcriptome (release 107) from [here](https://ftp.ensembl.org/pub/release-107/fasta/homo_sapiens/cdna/). 
For emergencies, I've already downloaded the data we need. It's in the following directory on Gitpod: `/home/bio16100/Reference/transcriptome`

> **Exercise**: symlink the transcriptome into your directory structure somewhere. Look at the first 10 or so lines of the transcriptome using `zcat` piped into `head`.

We need to do some work on this reference before we use it.

Later on, we're going to make a file that maps the transcript name to the gene name. Don't worry about what that means just now. But what we do need to do is remove the ".1" or ".X" that follows the Ensembl identifier.

We're going to do this using [AWK](https://en.wikipedia.org/wiki/AWK). Even knowing about AWK makes you a next-level geek. AWK is a programming language like R or Python. But it acts in a very special way, line by line. The command we're going to run is VERY simple but it gets the job done.

> **Exercise**: In the directory where you have symlinked the reference file to, run the following awk command

```zcat Homo_sapiens.GRCh38.cdna.all.fa.gz | awk -F '.' '{print $1}' | head```

> What is this doing?
> Now modify the command so that you write the full results to a new file:
>
> ```zcat Homo_sapiens.GRCh38.cdna.all.fa.gz | awk -F '.' '{print $1}' > Homo_sapiens.GRCh38.cdna.all.short_name.fa```

This new file that we've created `Homo_sapiens.GRCh38.cdna.all.short_name.fa` is the file that we're going to work with for doing our analysis.

> **Exercise:** Gzip the newly created file using `pigz`. If pigz isn't installed, install it.

## Part 9: indexing the reference

Before we map or align, we index our reference.

[Why index?](https://www.biostars.org/p/212594/)

> **Exercise**: Using your kallisto_env environment that you made earlier, index the reference 'short_name' transcriptome.

[What is the GRCh38 assembly?](https://gatk.broadinstitute.org/hc/en-us/articles/360035890951-Human-genome-reference-builds-GRCh38-or-hg38-b37-hg19)

````bash
kallisto index -i Homo_sapiens.GRCh38.cdna.all.kallisto.index Homo_sapiens.GRCh38.cdna.all.short_name.fa
````
- indexing may takes long time and requires a lot of resources, then i provided in the same location ```/home/bio16100/bostrom/Reference/transcriptome/Homo_sapiens.GRCh38.cdna.all.kallisto.index```
## Part 3: pseudo-alignment with kallisto

> **Exercise**: Now perform the pseudo-alignment following the kallisto documentation. Use 10 cores each time you run kallisto count. You'll need to specify some extra information to kallisto. See if you can figure out what these are. Don't be afraid to have a go running it.

````bash
kallisto quant -i [indexed_reference] -o [sample name] -t [10] --single -l 200 -s 30 clean_read
````
- If Kallisto ends with "Illegal instruction" error, then downgrade to "Kallisto=0.46.2" OR install Kallisto from source ```https://github.com/pachterlab/kallisto/releases/tag/v0.50.1```. In both cases, the transcriptome needs to re-index.

> **Exercise**: Group kallisto quant command outputs from all samples under one folder ````kallisto_out````

## Part 4: importing your data into R

Once you're successfully run kallisto have a look at the output directory of kallisto count. Take a look in some of the files. If you're not familiar with a file's extension, google it.

In abundance.csv you'll see there is a column tpm.

Raw read counts cannot be used to compare expression levels between samples due to the need to account for differences in transcript length, total number of reads per sample, and sequencing biases. Therefore, RNA-seq isoform quantification software summarizes transcript expression levels either as TPM (transcript per million), RPKM (reads per kilobase of transcript per million reads mapped), or FPKM (fragments per kilobase of transcript per million reads mapped); all three measures account for sequencing depth and feature length.

> **Exercise**: Research: What is tpm? What are RPKM and FPKM? Do the descriptions make sense?

> **Exercise**: Discuss, what are we going to count? Transcripts or Genes?

There is a package designed specifically to import data from the output of kallisto. It's called [tximport](https://bioconductor.org/packages/release/bioc/vignettes/tximport/inst/doc/tximport.html).

We'll use this to import our data. As part of importing the data, we will collapse our count data from the transcript level to the gene level. tximport can also help us with that. To do that we need to provide tximport with a dataframe that maps the transcript ID to a gene ID. Several transcripts can originate from a single gene. These are referred to as isoforms. To generate the tx2gene data frame, we can use another package called [makeTxDbFromEnsembl](https://rdrr.io/bioc/GenomicFeatures/man/makeTxDbFromEnsembl.html) from the [GenomicFeatures](https://bioconductor.org/packages/release/bioc/html/GenomicFeatures.html) package. This can all get a little complicated so I'll help you with this.

You will find that there is considerable documentation on the above, both as part of the tximport documentation but also with the [DESEQ2](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html) program that we will use to do the differential expression analysis.

I've created a file that contains the meta information for the samples [here](https://github.com/SequAna-Ukon/VTK2023/blob/main/bostrom/bostrom_meta.csv). Also, i placed it on sequana `/home/bio16100/bostrom/bostrom_meta.csv`.

I generated it from [this](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=PRJNA413699&o=acc_s%3Aa&s=SRR6150369,SRR6150370,SRR6150371,SRR6150372,SRR6150373,SRR6150374,SRR6150375,SRR6150376,SRR6150377,SRR6150378,SRR6150379,SRR6150380,SRR6150381,SRR6150382,SRR6150383,SRR6150384,SRR6150385,SRR6150386,SRR6150387,SRR6150388,SRR6150389). You'll notice that I combined the reads from the same sample.

> **Exercise**: import your outputs from kallisto into R so that we can use DESeq2 to analyze them. If you're up for the challenge, have a go at doing it yourself following the [DESeq2 documentation](https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#input-data). Else, I created an R script [here](https://github.com/SequAna-Ukon/VTK_CF/blob/main/bostrom/bostrom_DGE.R) that contains all downstream analysis steps, including plotting. 

Now it's time for us to create the DESeq2 object and perform the analysis.

The DESeq2 documentation is fantastic and I would suggest you open it up now and follow along. To create the first figure from the paper, we'll be using some of the standard approaches in this document. OR WILL WE!

> **Exercise**: Have you thought about how we create a heat map like the one they produced in the paper? Have a look at the methods of the paper. Critically appraise them. Do you think they are sufficient to be able to reproduce the findings?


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
 