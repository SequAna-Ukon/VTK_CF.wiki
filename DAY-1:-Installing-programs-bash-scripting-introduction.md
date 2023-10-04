## Requirements
You should already be familiar with working in bash on the command line.
See [here](https://rnabio.org/module-00-setup/0000/08/01/Unix/) for an excellent resource.

If you don't yet have access to a Unix-based operating system i.e Windows, you can install Windows Subsystem for Linux (WSL) according to the [THIS](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview 
) tutorial. If you face some errors during installation, [HERE](https://appuals.com/wsl-register-distribution-error-0x80370102-on-windows-10/) are some troubleshooting tips. Another nice alternative is [Visual Studio Code](https://code.visualstudio.com/). 

We will use Gitpod for the  first-day practice based on this GitHub, you can start Gitpod using:
````bash
gitpod.io/#https://github.com/SequAna-Ukon/VTK2023/
````

## Part 1: bash scripting introduction

Most of the Bioinformatician and computational servers run a Linux distribution: Ubuntu.

[What is an operating system?](https://en.wikipedia.org/wiki/Operating_system)

[What is Unix?](https://en.wikipedia.org/wiki/Unix)

[What is Linux?](https://www.linux.com/what-is-linux/)

The vast majority of bioinformatic programs run on Linux, although many can also be run on Windows or on Mac OS X.

Mac OS X is Unix-based and therefore has many similarities to Linux distributions.
The terminal app on Mac OS X offers the user a command line interface (CLI; terminal) very similar to that of Linux distributions.

> **Exercise:** Play with the commands [HERE](https://github.com/SequAna-Ukon/VTK2023/blob/main/Practice%20on%20basic%20shell%20scripting.md) to get familiar with bash scripting.
Try to figure out the use of each bash command in the given example.
 

## Part 2: Some key sequence data formats - fasta, fastq, fastq.gz, sam and bam

There are a few key formats that you should be familiar with in the realm of computational biology.

[What is a fasta file?](https://en.wikipedia.org/wiki/FASTA_format)

[What is a fastq file?](https://en.wikipedia.org/wiki/FASTQ_format)

[What are sam and bam files?](https://www.zymoresearch.com/blogs/blog/what-are-sam-and-bam-files#:~:text=SAM%20files%20are%20a%20type,the%20examples%20for%20this%20section.)


## Part 3: Connecting to SequAna's computational server: sequana
We will perform much of our analyses on SequAna's
computational server that is creatively named 'sequana'.


To connect to sequana we will use ssh.

[What is ssh?](https://www.one.com/en/hosting/what-is-ssh?gclid=Cj0KCQiA1ZGcBhCoARIsAGQ0kkrTFwKizUcQFfXtTDS4WRrrzbZaVqN39hW5ROgMA8ilhZUerT15aWAaAnqlEALw_wcB)

To connect using ssh, we will use ssh-keys.

What are ssh-keys?(https://jumpcloud.com/blog/what-are-ssh-keys)

> **Exercise:** Generate a pair of ssh-keys. Send the public key to Ben for installation on the server along with your username. N.B. if working on Windows, try to use the Open SSH Client on the command line with the command: `ssh-keygen`. For both Windows and mac, the key should be saved to the default location which should be a hidden folder called `.ssh` inside your user's base directory.

> **Exercise:** ssh into the SequAna server once Ben has installed your SSH keys. Ask Abdo for SequAna's IP. (optional) [set up](https://linuxize.com/post/using-the-ssh-config-file/) a 'config' file in '.ssh' so that you don't have to enter your IP and username every time you want to 

````bash
ssh [sequana]
````
> **Exercise:** Based on your CL training, create a directory with your name on the sequana (VTK23) home directory.



## Part 4: Getting files in and out of the server
Obviously, there will be many occasions where you want to either load files onto the server or take files off of their server.

We will cover that now.

The most common way to do this is using [scp](https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/) (secure copy).

````bash
scp [file] sequana:
scp sequana:[file] ./
````

> **Exercise**: Try to upload [this](https://github.com/SequAna-Ukon/VTK2023/blob/main/CL_VTK_data/1kP_Sample_List.csv) file to your directory on sequana and pull it down.



That brings us to the end of the 'first day'. How long did it take us? Hopefully, we didn't use up the full day because tomorrow we'll be doing some R in the latter half of the day. So for the remainder of today, I'd like you to spend some time getting familiar with R. If we run out of time then you can do it at home. 
This means getting it installed on your system. Either install [Rstudio](https://posit.co/) or [Visual Studio Code](https://code.visualstudio.com/) (my personal favourite). I'm here to help. Also, Here is a helpful tutorial [doc](https://code.visualstudio.com/docs/languages/r#_workspace-viewer) and [video](https://www.youtube.com/watch?v=hOe5eYcQrCw&t=383s). Then, you can test R using some simple coding.  

````bash
#Create a sequence of values and put it in a variable (x)
x <- seq(10, length.out=50)
#Find a range of values
range(x)
#Find the minimum value
min(x)
#Find the maximum value
max(x)
#Find mean value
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


- Install R on your system or on the sequana server and install BiocManager

```
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
```

Install some of the packages we will be using:

```bash

bio_pkgs <- c("dplyr", "tidyverse", "stringr", "RMariaDB", "tximport", "DESeq2", "pheatmap", "vsn", "matrixStats", "GenomicFeatures")

BiocManager::install(bio_pkgs)
````
