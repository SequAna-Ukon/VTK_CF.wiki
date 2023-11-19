## part 1: Containers

Example commands and materials are available [here](https://training.nextflow.io/basic_training/containers/).


## part 2: Nextflow!
Let's be honest, running fastp once on each of the samples is super annoying. I guess we could generate a bash script to do it for us, but that would be pretty complicated and it would likely run in parallel, and we'd still have to manually take care of the directory structures for the results, and keep track of which versions of the software we used etc. etc. etc. And this was just for one bioinformatic tool! A typical pipeline may have upwards of 10 tools used in sequence, with the outputs combined in certain ways.

What if I told you there was a better way?!

There is! It's called [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html).

> **Exercise**: I have written [this](https://github.com/SequAna-Ukon/VTK2023/blob/main/bostrom.nf) Nextflow script and its [config file](https://github.com/SequAna-Ukon/VTK2023/blob/main/nextflow.config)  that will do preprocessing step using fastp. Try to edit it in a way that it can perform the indexing and pseudo-alignment steps as well. What do you think? If you were to continue with bioinformatics, would you invest the time to learn Nextflow. What are some of the other benefits of working with Nextflow?



nextflow run nf-core/rnaseq -bg -profile test -preview -with-dag foo.dot --outdir output_folder | dot -Tpng -o dag.png foo.dot



## part 3: nf-core

If you are not really excited by Nextflow or programming generally, then the good news that still it will be working with Nexflow by using the developed pipelines at [nf-core](https://nf-co.re/). nf-core is a community effort to collect a curated set of analysis pipelines built using Nextflow. It provides highly automated and optimized pipelines that guarantee the reproducibility of results for their users. Single users profit from portable, documented, and easy-to-use workflows

Sure, not all analysis pipelines are available but the good news is a bulk-RNASeq is available which can be used for our data. Then let's take a look at it. 

> **Exercise** You will find that there is considerable documentation on nf-core [here](https://nf-co.re/docs/usage/introduction). Also, please read carefully documentation of the nf-core [rnaseq pipeline](https://nf-co.re/rnaseq/3.12.0)

i believe that after reading the pipeline documentation, you can run it by yourself but here i will brief some hands-out

Let's start from the very beginning using nf-core. We can use a pipeline line called [fetching](https://nf-co.re/fetchngs/1.10.0) to download the raw data from GeneBank. One advantage of using this pipeline is that it will prepare the metadata file for us after activating the falg ````--nf_core_pipeline rnaseq````


````bash
nextflow run nf-core/fetchngs  -profile mamba --input ids.csv --nf_core_pipeline rnaseq  --outdir raw_reads
````

- Did you notice that we can use the conda package management system by using the flag ````-profile mamba````, which is another advantage of using Nextflow. 

> **Exercise** Try to download the Hela raw reads from the Böstrom et al 2017 study using fetching pipeline. you can use the list of accession numbers that I prepared ````ids.csv```` feel free to prepare your own file according to the documentation.

- Anyway, I already downloaded the required data for the next task on Gitpod. So if run the nf-core/fetchngs on your Gitpod, make sure to clean all images ````nextflow clean -f```` and remove ````work```` and ````raw_reads```` directories before runing the following nexflow tasks, to safe the limited space.

````bash
nextflow run nf-core/rnaseq -r 3.13.1 -profile singularity/mamba -bg --input raw_reads/samplesheet/samplesheet.csv --outdir bostrom_nfcore --genome GRCh38 --trimmer fastp --pseudo_aligner salmon --skip_alignment
````
- This command will produce very big intermediate files, then it may not be possible to run on your laptop. To save time, you can skip the alignment step and avoid downloading the reference and the indexing steps by giving the pipeline its paths as follows:

- Still, this example may be challenging to do on a laptop, so I already set and tested it on Gitpod

````bash
nextflow run nf-core/rnaseq -r 3.13.1 -c nextflow.config -profile docker --input Reference/raw_reads/samplesheet/samplesheet.csv --outdir bostrom_nfcore --fasta Reference/GRCh38.fa --gtf Reference/GRCh38.gtf -bg --trimmer fastp --pseudo_aligner salmon --skip_alignment
````