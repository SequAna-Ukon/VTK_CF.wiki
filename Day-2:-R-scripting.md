## Handouts

All handouts from the practical part are placed in [Intro_Rprogramming](https://github.com/SequAna-Ukon/VTK2023/tree/main/Intro_Rprogramming).

## R Scripting

Either install [Rstudio](https://posit.co/) or [Visual Studio Code](https://code.visualstudio.com/). I'm here to help. Also, Here is a helpful tutorial [doc](https://code.visualstudio.com/docs/languages/r#_workspace-viewer) and [video](https://www.youtube.com/watch?v=hOe5eYcQrCw&t=383s). Then, you can test R using some simple coding.  

````bash
# Create a sequence of values and put it in a variable (x)
x <- seq(10, length.out=50)
# Find a range of values
range(x)
# Find the minimum value
min(x)
# Find the maximum value
max(x)
# Find mean value
mean(x)
````

You can even be doing some data plotting 
````bash
barplot1=c(10,2,5,4,6,5,8,10,5,9)
data <- data.frame(barplot1)
# plotting bar plot
barplot(as.matrix(data), main="Bar Plot", ylab="Count", beside=TRUE,)
````

Once you have that installed R install some of the packages we will be using tomorrow. Then, if you're not already comfortable with R, or if you're a little rusty, use this time to do a brief R tutorial that covers the basics. R is a fantastic language to get familiar with as a biologist.

- Install R on your system or on the Sequana server and install BiocManager

```
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
```

Install some of the packages we will be using:

```bash

bio_pkgs <- c("dplyr", "tidyverse", "stringr", "RMariaDB", "tximport", "DESeq2", "pheatmap", "vsn", "matrixStats", "GenomicFeatures")

BiocManager::install(bio_pkgs)
````
