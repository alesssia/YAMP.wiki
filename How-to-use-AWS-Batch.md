This tutorial aims at explaining how to run YAMP on Amazon Web Services (AWS) Cloud Computing Services. 
Specifically, we will use AWS Batch, that is a managed computing service allowing the execution of containerised workloads and which is seamlessly supported by Nextflow. 
**Please be aware that using AWS Cloud will cost you money and you will be billed accordingly the type and the number of instances chosen, and on the storage space utilised.**

In this tutorial, we will discuss about the configuration file and its scopes. Please familiarise yourself with these concepts on the [Nextflow documentation](https://www.nextflow.io/docs/latest/config.html). Please also refer to the Nextflow documentation for more details about [AWS Cloud](https://www.nextflow.io/docs/latest/awscloud.html).

Please note that this tutorial uses the data described in the [[How to run YAMP|How to run YAMP]] tutorial.


## Install and configure AWS CLI

During this tutorial, we will use the AWS Command Line Interface (CLI). You need to have an AWS Identity and Access Management (IAM) user and the AWS CLI installed on each machine you will use to execute Nextflow. You can find more information about [AWS IAM here](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) and about [AWS CLI here](https://docs.aws.amazon.com/cli/latest/userguide/installing.html). Steps 1-2 of [this short AWS tutorial](https://aws.amazon.com./getting-started/tutorials/backup-to-s3-cli/) also offers a short how-to.

AWS CLI is also available within the `yampdocker` Docker image, at [https://hub.docker.com/r/alesssia/yampdocker/](https://hub.docker.com/r/alesssia/yampdocker/). To use the Dockerised AWS CLI installation you should have [Docker](https://www.docker.com) installed.


## Load the data on the cloud

Please note that you should take care of the job input and output data. These can be stored in the cloud using Amazon Simple Storage Solution (S3). To know more about S3, and how to store and retrieve files on S3, you can refer to these AWS tutorials on how to use [the S3 Console ](https://aws.amazon.com./getting-started/tutorials/backup-files-to-amazon-s3/) or the [AWS CLI](https://aws.amazon.com./getting-started/tutorials/backup-to-s3-cli/). 

Along with the input data (your metagenomic data files!), YAMP requires a set of databases that are queried during its execution, as explained in the [[Getting started|Getting started]] page of the wiki, that need to be accessible on AWS cloud.  
Please note that Nextflow automatically saves input data and tasks' intermediate results by using a S3 bucket that should be specified as a work directory (see below). 
For the sake of this tutorial, we suppose that our raw data files are stored locally and that the queried additional resources are located within an S3 bucket called `s3://yamp`.


## Create an AWS Batch compute environment and queue

[Compute environments](https://docs.aws.amazon.com/batch/latest/userguide/compute_environments.html) contain the Amazon ECS container instances that are used to run containerised batch jobs. Jobs are submitted to and wait in a [job queue](https://docs.aws.amazon.com/batch/latest/userguide/job_queues.html) until they are scheduled to run in a compute environment. 

You can read how to create an AWS Batch compute environment and queue on the [AWS user guide page](https://docs.aws.amazon.com/batch/latest/userguide/create-compute-environment.html). Please note that before creating your AWS Batch compute environment and queue, you may need to set up your Amazon Virtual Private Cloud (VPC). You can find more information on how to get set up for AWS Batch [on the AWS documentation](https://docs.aws.amazon.com/batch/latest/userguide/get-set-up-for-aws-batch.html).
You can skip the job definition/request since Nextflow will take care of that for you. For the sake of this tutorial we called our compute environment "YAMP" and our queue "YAMPq".

Please note, that for read-world analysis, you may also need to create a custom Amazon Machine Images (AMI). Indeed, default image used by AWS Batch only provides 22 GB of storage. Please refer to the [AWS user guide page](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) and the [Nextflow documentation](https://www.nextflow.io/docs/latest/awscloud.html#custom-ami) for more information on AMI and custom AMI.

**Please note that the S3 bucket and the AWS Batch compute environment should live in the same AWS region.** Please refer to the [AWS documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html) for a list of regions and availability zones. 


## Edit the `nextflow.config` file

First, we should edit the provided `nextflow.config` file to match the location of the databases that YAMP will query during its analysis. As explained before, these should have been uploaded on your S3 bucket. For the sake of this tutorial, we will not use any path.
 
```
adapters="adapter.fa"	
artifacts="sequencing_artifacts.fa.gz"
phix174ill="phix174_ill.ref.fa.gz"
...
```

We will also add a line configuring the output directory, instead of passing it from the command line using the `--outdir` parameter:

```
outdir="."
```

Then, we should specify the YAMP docker container (`docker://alesssia/yampdocker`), the AWS Batch executor (`awsbatch`), the AWS Batch queues we have created beforehand (`YAMPq`), where YAMP will be submitted and executed, and the AWS region we selected when creating both your S3 bucket and AWS Batch compute environment (in this example `eu-west-1`), that is:

```
process.container = 'docker://alesssia/yampdocker:latest'
process.executor = 'awsbatch'
process.queue = 'YAMPq'
aws.region = 'eu-west-1'
```

Remember to delete/comment/overwrite the default executor and queue:
```	
//executor = 'pbs'
//queue = 'metagenome'
```
and perhaps tune the memory/threads/CPU requirements. 



## Run YAMP

You can now run YAMP with the following command, where we specify the work directory with the `-w` parameter:

```
nextflow run YAMP.nf --reads1 ./data/ERR011089_1.fastq.gz --reads2 ERR011089_2.fastq.gz
 --prefix Meta_HIT_ERR011089 --mode complete -w s3://yamp
```

Please note that, for the sake of this tutorial, we suppose that the raw sequencing files were downloaded in a folder called `data`, located in the repository folder (see also the [[How to run YAMP|How to run YAMP]] tutorial)





