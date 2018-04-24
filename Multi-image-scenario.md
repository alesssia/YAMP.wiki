**Please note that this tutorial is aimed at expert users** who do not want to use the provided `yampdocker` container but do not want to lose the advantages of a containerised solution in terms of reproducibility and ease of setup. 

In this tutorial, we will see two ways to modify the `nextflow.config` file to allow each process to use a different container. The two solutions are equivalent but some developers may find the second more readable, since it allows the containers' definition to sit together. 

In this tutorial, we will discuss about the configuration file and its scopes. Please familiarise yourself with these concepts on the [Nextflow documentation](https://www.nextflow.io/docs/latest/config.html). Please also refer to the Nextflow documentation for more details about [Docker](https://www.nextflow.io/docs/latest/docker.html#multiple-containers) and [Singularity](https://www.nextflow.io/docs/latest/singularity.html#multiple-containers) multiple containers.

## Before starting

* A multi-image scenario is suggested only to expert users. We have provided all the tools needed by YAMP within a single container ([yampdocker](https://hub.docker.com/r/alesssia/yampdocker/), tutorials [[here|How to use Docker]] and [[here|How to use Singularity]]).
* In this tutorial, we will use the [BioContainer](https://biocontainers.pro) technology but any containerised solution (*e.g.*, those based on [Docker](https://www.docker.com), [Singularity](http://singularity.lbl.gov/), [BioShadock](https://docker-ui.genouest.org/app/#/)) can be employed. 
* Please note that the BBmap, MetaPhlAn2, QIIME, and HUMAnN2 BioContainers **do not allow pulling the image using default tag "latest"**. This tutorial uses the most recent tag at the time of writing, however, users using the BioContainer-based multi-image scenario should check on the [BioContainer registry](http://biocontainers.pro/registry/#/) for the latest (compatible) image.
* Ah, you will not need to pull the containers. Nextflow will pull it for you the first time you call YAMP!


## Solution 1. Specify the container in each process definition 

The Nextflow *"process"* scope defines, for each process, multiple properties (directives), such as running time, number of CPUs, and amount of memory required. A container image can be specified using the `container` directive within this definition.

Before editing the processes' definition, however, please remember to enable, in the `nextflow.config` file, the underlying container technology with 
```
docker.enabled = true
```
or
```
singularity.enabled = true
```
Once containers are ready to start! 

For instance, to use the FastQC container image [provided via BioContainer](https://biocontainers.pro/registry/#/showImages?domain=dockerhub&repository=fastqc&starred=false) you should edit the `qualityAssessment` process definition to include the container, as


	$qualityAssessment
	{
	    container="biocontainers/fastqc"
	    time =  '15m'
	    cpus = 4
	    memory = '8 GB'
	    jobName = "qualityAssessment"

	}
 


Analogously, to specify the [BBmap BioContainer image](https://biocontainers.pro/registry/#/showImages?domain=quay&repository=bbmap&starred=false&modified=09%2F01%2F2018) you should edit the `dedup`, `trim`, and `decontaminate` process definition to include it, as

	$dedup
	{
	    container="quay.io/biocontainers/bbmap:37.10--0"
	    time =  '1h'
	    cpus = 6
	    memory = '32 GB'
	    jobName = "dedup"
	}

	$trim
	{
	    container="quay.io/biocontainers/bbmap:37.10--0"
	    time =  '1h'
	    cpus = 4
	    memory = '32 GB'
	    jobName = "trim"
	}

	$decontaminate
	{
	    container="quay.io/biocontainers/bbmap:37.10--0"
	    time =  '3h'
	    cpus = 6
	    memory = '32 GB'
	    jobName = "decontaminate"
	}


Finally, for using MetaPhlAn2, QIIME, and HUMAnN2 you should edit the `profileTaxa`, `alphaDiversity`, and `profileFunction` definitions:

	$profileTaxa
	{
	    container="quay.io/biocontainers/metaphlan2:2.5.0--py27_0"
	    time =  '1h'
	    cpus = 4
	    memory = '32 GB'
	    jobName = "profileTaxa"
	}

	$alphaDiversity
	{
	    container="quay.io/biocontainers/qiime:1.9.1--np112py27_1"
	    time =  '15m'
	    cpus = 1
	    memory = '4 GB'
	    jobName = "alphaDiversity"
	}

	$profileFunction
	{
	    container="quay.io/biocontainers/humann2:0.9.9--py27_1"
	    time =  '12h'
	    cpus = 4
	    memory = '32 GB'
	    jobName = "profileFunction"
	}



## Solution 2. Specify the containers in the process scope

Instead of editing each process definition as done in the first solution, you could specify all the containers image within the `process` scope and assigning the container to the correct process using the 

```
$processname.container = 'mycontainerimage'

```

directive. As before, please remember to enable the underlying container technology with 
```
docker.enabled = true
```
or
```
singularity.enabled = true
```
in the `nextflow.config` file, and the edit the `nextflow.config` file to include, in the `process` scope, the following instruction


	$qualityAssessment.container="biocontainers/fastqc"
	$dedup.container="quay.io/biocontainers/bbmap:37.10--0"
	$trim.container="quay.io/biocontainers/bbmap:37.10--0"
	$decontaminate.container="quay.io/biocontainers/bbmap:37.10--0"
	$profileTaxa.container="quay.io/biocontainers/metaphlan2:2.5.0--py27_0"
	$alphaDiversity.container="quay.io/biocontainers/qiime:1.9.1--np112py27_1"
	$profileFunction.container="quay.io/biocontainers/humann2:0.9.9--py27_1"


