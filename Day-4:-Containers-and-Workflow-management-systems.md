## part 1: Containers

Computational workflows are rarely composed of a single script or tool. More often, they depend on dozens of software components or libraries. Installing and maintaining such dependencies is a challenging task and a common source of irreproducibility in scientific applications. To address these issues, you can use container technology to package software dependencies. These container images can be easily deployed in any platform that supports the container runtime. Containers can be executed in an isolated manner from the hosting system. Having its own copy of the file system, processing space, and memory management. Docker is a handy management tool to build, run and share container images. These container images can be uploaded and published in a centralized repository known as [Docker Hub](https://hub.docker.com/), or hosted by other parties, such as [Quay](https://quay.io/). Good tutorial materials are available [here](https://training.nextflow.io/latest/hello_nextflow/05_hello_containers/#1-use-a-container-manually). but i will just demonstrate few examples on the server.

- Run the publicly available ```hello-world``` container

````bash
docker run hello-world  
````
- Let's try to pull and work with one of the publicly available containers with ```fastqc``` tool

````bash
docker pull staphb/fastqc
````

- We can check if a container has been pulled using the images command.
````bash
docker images
````
- Run a container
    - images can be run directly
    ````bash
    docker run staphb/fastqc fastqc -h
    ````
   - Also, images can be run interacrtively
   ```bash
   docker run --rm -it --entrypoint /bin/bash staphb/fastqc
   ````
   - In interactive mode, you should consider mounting the current directory 
   ````bash
   docker run --rm -v "$PWD:$PWD" -w "$PWD" -it   --entrypoint /bin/bash   staphb/fastqc
   ````
- Build your Docker image

Docker images are created by using a so-called Dockerfile,a simple text file containing a list of commands to assemble and configure the image with the software packages required. For example, a Dockerfile to create a container with curl installed could be as simple as this:

````
FROM ubuntu:latest

LABEL image.author.name "Abdo"
LABEL image.author.email "your@email.here"

RUN apt-get update && apt-get install -y fastqc

````
- Once your Dockerfile is ready, you can build the image using the build command.

````bash 
docker build -t my-image .
````


## part 2: Nextflow!
Let's be honest, running fastp once on each of the samples is super annoying. I guess we could generate a bash script to do it for us, but that would be pretty complicated and it would likely run in parallel, and we'd still have to manually take care of the directory structures for the results, and keep track of which versions of the software we used etc. etc. etc. And this was just for one bioinformatic tool! A typical pipeline may have upwards of 10 tools used in sequence, with the outputs combined in certain ways.

What if I told you there was a better way?!

There is! It's called [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html).

### Running Nextflow script


> **Exercise**: Install Nextflow and I have written [this](https://github.com/SequAna-Ukon/VTK2023/blob/main/bostrom/bostrom.nf) Nextflow script and its [config file](https://github.com/SequAna-Ukon/VTK2023/blob/main/bostrom/nextflow.config) that will do preprocessing step using fastp. Run it and try to edit it in a way that it can perform the indexing step as well. What do you think? If you were to continue with bioinformatics, would you invest the time to learn Nextflow. What are some of the other benefits of working with Nextflow?

- You can run the nextflow script using:

````bash
nextflow run bostrom.nf
````

- Double check the other nextflow commands such as ````clean````, ````log```` and options such as ````-bg```` , ````-config```` and ````-resume````

### nextflow Direct Acyclic Graph (DAG)

Nextflow can implicitly modeled by a direct acyclic graph (DAG). You can generate a DAG without having to run your pipeline script by using the ````-with-dag```` flag. It creates a file containing a DOT format representation of the DAG. Graphviz can render the resulting ````.dot```` file.

> **Exercise**: Install Graphviz tool and generate the DAG of your developed/edited bostrom.nf script.

````bash

nextflow run bostrom.nf -preview -with-dag bostrom.dot --outdir bostrom_DAG
dot -Tpng -o bostrom_dag.png bostrom.dot
````


## part 3: nf-core

If you are not generally excited by Nextflow or programming, then the good news is that it will still work with Nextflow by using the developed pipelines at [nf-core](https://nf-co.re/). nf-core is a community effort to collect a curated set of analysis pipelines built using Nextflow. It provides highly automated and optimized pipelines that guarantee the reproducibility of results for its users. Single users profit from portable, documented, and easy-to-use workflows

Sure, not all analysis pipelines are available, but the good news is that bulk RNASeq is available, which can be used for our data. Then, let's take a look at it. 

> **Exercise**: You will find that there is considerable documentation on nf-core [here](https://nf-co.re/docs/usage/introduction). Also, please read the documentation of the nf-core [rnaseq pipeline](https://nf-co.re/rnaseq/3.28.0)

i believe that after reading the pipeline documentation, you can run it by yourself, but here i will share some hands-on

Let's start from the very beginning using nf-core. We can use a pipeline called [fetching](https://nf-co.re/fetchngs/1.13.0) to download the raw data from GeneBank. One advantage of using this pipeline is that it will prepare the metadata file for us after activating the flag ````--nf_core_pipeline rnaseq````


````bash
nextflow run nf-core/fetchngs -r 1.13.0  -profile mamba --input ids.csv --nf_core_pipeline rnaseq  --outdir raw_reads 
````

- Did you notice that we can use the conda package management system by using the flag ````-profile mamba````, which is another advantage of using Nextflow. 

> **Exercise** Try to download the Hela raw reads from the Böstrom et al. 2017 study using the fetching pipeline. You can use the list of accession numbers that I prepared: ```ids.csv```. Feel free to prepare your own file according to the documentation.

- Anyway, I already downloaded the required data for the next task on the server. So if you run nf-core/fetchngs in your directory, make sure to clean all images ````nextflow clean -f```` and remove the ````work```` and ````raw_reads```` directories before running the following Nextflow tasks, to save limited space.

- The best way is to prepare a ```json``` file with all parameters whican can generated from [HERE](https://oldsite.nf-co.re/launch?id=1795161726_a33c70924e84) and i keep a copy on this hand-on [HERE](https://github.com/SequAna-Ukon/VTK_CF/blob/main/bostrom/rnaseq_params.json).

````bash
nextflow run nf-core/rnaseq -r 3.28.0 -profile docker -params-file rnaseq_params.json 
````
- This command will produce massive intermediate files, so running on your laptop may not be possible. Still, this example may be challenging to do on a laptop, so I already set and tested it and placed the results ````/home/bio16100/bostrom/bostrom_nfcore/```` on SequAna's server.


> **Exercise**: While we wait, let's try to generate the DAG graph for ````nf-core/fetchngs```` and ````nf-core/rnaseq```` pipelines.
