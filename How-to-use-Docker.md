This tutorial explains how to use YAMP with Docker.

### YAMP and Docker

YAMP takes advantage of a multi-image scenario. This means that each process will specify which container should be used, along with its version (as explained in the [[Multi image scenario|Multi image scenario]] tutorial).

YAMP also provides a `docker` profile that can be used to tell Nextflow to enable the use of Docker, as in the following example:

```
nextflow run YAMP.nf --reads1 myfile_R1.fq.gz --reads2 myfile_R2.fq.gz --prefix my_sample  
   --outdir output_folder --mode complete --profile base,docker
```

The `docker` profile is defined (along with all the other Nextflow YAMP profiles) in the `nexflow.config` file as follow:

```
docker.enabled = true
```

More information on YAMP preset profiles and how to create and combine them are available [[here|How to use Nextflow profiles]].


## A word of caution

Nextflow should be installed independently as explained [here](https://www.nextflow.io/docs/latest/getstarted.html). 

Nextflow orchestrates, in a transparent fashion, the flow of the pipeline by wrapping and executing each step using the docker run command. Thus, Nextflow lies *outside* the container, which is responsible for instantiating. 

You can find more information about Docker containers and Nextflow [here](https://www.nextflow.io/docs/latest/docker.html).


## Troubleshooting

If you get this error:

```
Command error:
WARNING: Your kernel does not support swap limit capabilities or the cgroup is not mounted. Memory limited without swap.
touch: cannot touch ‘.command.trace’: Permission denied
```

please add `docker.runOptions = '-u $(id -u):$(id -g)'` in the `nextflow.config` file (thanks to [wangdatou200](https://github.com/wangdatou2009) for pointing this out [here](https://github.com/alesssia/YAMP/issues/7).

This parameter is already set if you use the `docker` profile provided in the `nexflow.config` file.


## Retro compatibility

YAMP multi-image scenario and `docker` profile were introduced in version 0.9.5. The `yampdocker` file provided with previous versions is no longer compatible but mostly **outdated** and should not be used. If this is a problem for you, please [open an issue](https://github.com/alesssia/YAMP/issues) and we will try to help.