
# Differential Expression Analysis
### Understanding differentially expressed transcripts

## 1. What is differential expression?

Differential expression (DE) analysis identifies genes or transcripts whose expression levels change between two biological conditions.

For example, we may compare:

- **Control:** untreated cells
- **Treatment:** cells exposed to a drug

RNA-seq measures how many sequencing reads correspond to each gene or transcript. These counts provide an estimate of expression.

**The main question:** Which genes or transcripts are expressed differently between the two conditions?

---

## 2. What is a differentially expressed transcript?

A differentially expressed (DE) transcript is a transcript whose expression changes between the conditions being compared.

There are two main types:

- **Upregulated:** expression is higher in the treatment than in the control.
- **Downregulated:** expression is lower in the treatment than in the control.

### Example: Expression of one transcript

| Condition | Expression |
|---|---:|
| Control | 20 |
| Treatment | 80 |

The transcript has higher expression in the treatment.

The fold change is:

$$
FC = \frac{80}{20} = 4
$$

The log2 fold change is:

$$
\log_2(FC) = \log_2(4) = 2
$$

This means the transcript is expressed **4 times more in the treatment**.

A negative log2 fold change indicates lower expression in the treatment.

---

## 3. Visualising differential expression

### Graph 1. Expression comparison

Imagine measuring the expression of three transcripts:

| Transcript | Control | Treatment |
|---|---:|---:|
| Transcript A | 20 | 80 |
| Transcript B | 100 | 25 |
| Transcript C | 50 | 50 |

Interpretation:

- Transcript A: upregulated
- Transcript B: downregulated
- Transcript C: unchanged

The expression of each transcript can be visualised using a bar chart.

```mermaid
xychart-beta
    title "Transcript expression"
    x-axis ["Transcript A", "Transcript B", "Transcript C"]
    y-axis "Expression" 0 --> 100
    bar [20, 100, 50]
    bar [80, 25, 50]
```

The first bar represents Control and the second bar represents Treatment.

---

## 4. What makes a transcript significant?

A transcript may show a difference in expression simply because of biological variability or sampling variation.

Statistical analysis helps determine whether the observed difference is likely to represent a real expression change.

Two important values are:

### Log2 fold change (log2FC)

Measures the magnitude and direction of expression change.

| log2FC | Interpretation |
|---:|---|
| 0 | No change |
| +1 | 2-fold increase |
| -1 | 2-fold decrease |
| +2 | 4-fold increase |
| -2 | 4-fold decrease |

### Adjusted p-value (padj or FDR)

Measures statistical evidence after correcting for the large number of genes tested.

A commonly used significance threshold is:

$$
padj < 0.05
$$

This controls the expected proportion of false discoveries among the transcripts declared significant.

---

## 5. Significant differentially expressed transcripts

A **significant DE transcript** is one that meets the statistical criteria defined for the analysis.

A common practical criterion is:

- Adjusted p-value < 0.05
- Absolute log2 fold change ≥ 1

This means the transcript has statistically significant evidence of differential expression and at least a 2-fold change.

| Transcript | log2FC | padj | Interpretation |
|---|---:|---:|---|
| A | +2.0 | 0.001 | Significant, upregulated |
| B | -1.5 | 0.020 | Significant, downregulated |
| C | +0.3 | 0.400 | Not significant |
| D | -2.0 | 0.200 | Not significant |

**Important:** A large fold change does not automatically mean statistical significance. The adjusted p-value also matters.

---

## 6. Graph 2. Volcano plot

A volcano plot is one of the most common graphs used in differential expression analysis.

- X-axis: log2 fold change
- Y-axis: -log10(adjusted p-value)

```text
        -log10(padj)
              ↑
              |
              |   Downregulated       Upregulated
              |        •                  •
              |       •••                •••
              |      •••••              ••••
              |     •••••••            ••••••
              |_______________________________→
                   -1        0        +1
                     log2 fold change
```

Interpretation:

- Left side: downregulated transcripts
- Right side: upregulated transcripts
- Higher points: stronger statistical significance
- Points near zero: little or no expression change

The most interesting transcripts are often those with a large fold change and a low adjusted p-value.

---

## 7. Typical differential expression workflow

1. Obtain RNA-seq read counts for each gene or transcript.
2. Check sample quality and biological replicates.
3. Normalise the counts.
4. Perform statistical testing (e.g., DESeq2 or edgeR).
5. Correct p-values for multiple testing.
6. Identify significant DE transcripts.
7. Visualise the results using volcano plots, heatmaps and expression plots.

---

## 8. Key message

Differential expression analysis identifies transcripts whose expression changes between conditions.

- **Differentially expressed:** expression differs between conditions.
- **Upregulated:** expression increases.
- **Downregulated:** expression decreases.
- **Significantly differentially expressed:** the observed difference meets the statistical significance criteria.

The goal is not simply to find transcripts with different expression values, but to identify changes supported by statistical evidence and biological replication.
