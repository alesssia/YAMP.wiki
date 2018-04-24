This tutorial aims at explaining, step by step, how to set the YAMP parameters and how to run it. It will also describe the output files. Please note that the parameters used in this tutorial are those you will find in your `nextflow.config` file!

In a hurry? Look at the [[TL;DR |TL;DR]]!

## Download the data

We will use here a sample from the [MetaHIT's project](https://www.ebi.ac.uk/metagenomics/projects/ERP000108). The FASTQ paired-end raw data can be downloaded by running the following commands from the terminal window:

```
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR011/ERR011089/ERR011089_1.fastq.gz
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR011/ERR011089/ERR011089_2.fastq.gz
```

You will also need to have access to a set of databases that are queried during the YAMP execution, as explained in [[Getting started|Getting started]] page. The folders layout used in this tutorial can be find [[here|Folders layout example]]. Please note that the layout there specified is only an example: you can use any layout you wish and specify the resource paths as described in the following paragraph.


## Set the parameters in `nextflow.config`

For the sake of simplicity, we suppose that the raw sequencing files were downloaded in a folder called `data`, located in the repository folder. This folder will also be our output directory. In order to make it clearer that this sample belongs to the MetaHIT's project and has the ID ERR011089, we will use the following prefix while running from the command line: *Meta_HIT_ERR011089*. This parameter is mostly useful when the user would like to assign a human-readable name to the sample, as it can be done using a more meaningful prefix, such as, for instance, *"obese_patient_ID123"*. 

The first step will be to configure the running parameters in `nextflow.config` file. Again for the sake of simplicity, we suppose that required additional databases have been saved in another subfolder of the installation folder, called `resources`, and, thus, we will set the following parameters in the configuration file:

```
adapters="./resources/adapter.fa"	
artifacts="./resources/sequencing_artifacts.fa.gz"
phix174ill="./resources/phix174_ill.ref.fa.gz"
refForeingGenome="./resources/"
mpa_pkl="./resources/bowtie2db/db_v20/mpa_v20_m200.pkl"
bowtie2db="./resources/bowtie2db/db_v20"
bowtie2dbfiles="mpa_v20_m200"	
chocophlan="./resources/chocophlan"
uniref="./resources/uniref/uniref90"	
```

We are using paired-end reads, so we do not modify the `librarylayout = "paired"` parameter (if using single-end reads, this to have been set to `single`); we also want to perform the de-duplicatiion step, so we keep `dedup = true`. We are not interested in evaluating diversity measure based on the phylogenetic tree, so we specify `treepath = "null"`. Also, we do not want to keep either the QC nor the MetaPhlAn2 and HUMAnN2 temporary files (that are usually huge) and so we set both `keepQCtmpfile = false` and `keepCCtmpfile = false`. We will keep the default parameter for trimming and decontamination, that are already specified in the configuration file. 

Due to the high memory request, we decide to use our HPC facility, that uses a PBS scheduler, and our dedicated queue, so we set:

```	
executor = 'pbs'
queue = 'metagenome'
```

(more information on how to run YAMP on other HPC systems can be found in the [[How to run YAMP on a HPC|How to run YAMP on a HPC]] tutorial).

Please note that the other processes' specifications, namely running time, CPU and memory, have been optimised using our in-house metagenomic dataset, that is composed by about 2000 faecal samples with very different data quality and thus very different requirements. These values may require some tuning, but we are confident that they will cover most of the users' scenarios.

If you want to run YAMP in a local machine, simply comment both lines:

```	
// executor = 'pbs'
// queue = 'metagenome'
```

and perhaps change the memory/threads/CPU requirements!


## Run YAMP

We can now run YAMP with the following command:

```
nextflow run YAMP.nf --reads1 ./data/ERR011089_1.fastq.gz --reads2 ./data/ERR011089_2.fastq.gz
 --prefix Meta_HIT_ERR011089 --outdir ./data --mode complete
```

We use mode `complete` because we would like to run the complete pipeline. If we wanted to limit our analysis to the QC steps we should have set `--mode QC`. Is it also possible to run YAMP on externally QC'ed files using `--mode characterisation`, as detailed in the [[How to run YAMP with QC'ed reads|How to run YAMP with QC'ed reads]] tutorial). 

## Output files

At the termination of the computation, we will obtain, in the data folder, a subfolder called `Meta_HIT_ERR011089` (that is, as the selected prefix) which contains three sets of files describing, respectively, the results of the quality assessment of the raw data, namely:

```
Meta_HIT_ERR011089_R1_fastqc.html
Meta_HIT_ERR011089_R1_fastqc.zip
Meta_HIT_ERR011089_R2_fastqc.html
Meta_HIT_ERR011089_R2_fastqc.zip
```

of the trimmed data, namely:

```
Meta_HIT_ERR011089_trimmed_R1_fastqc.htm
Meta_HIT_ERR011089_trimmed_R1_fastqc.zip
Meta_HIT_ERR011089_trimmed_R2_fastqc.htm
Meta_HIT_ERR011089_trimmed_R2_fastqc.zip
```

and of the decontaminated data, namely:

```
Meta_HIT_ERR011089_clean_fastqc.html
Meta_HIT_ERR011089_clean_fastqc.zip. 
```

The script will also return one FASTQ file containing the decontaminated (clean) reads, 

```
Meta_HIT_ERR011089_clean.fq,
```

the results of the taxonomic profiling and binning, that is

```
Meta_HIT_ERR011089_metaphlan_bugs_list.tsv
Meta_HIT_ERR011089.biom
```

and that of the functional annotation, namely:

```
MetaHit_ERR011089_genefamilies.tsv
MetaHit_ERR011089_pathabundance.tsv
MetaHit_ERR011089_pathcoverage.tsv
```

as well as the evaluated alpha-diversity:

```
MetaHit_ERR011089_alpha_diversity.tsv
```
  
Finally, two log files will also be produced, one from the HUMAnN2 computation, and one summarising the pipeline execution:

```
MetaHit_ERR011089_HUMAnN2.log
Meta_HIT_ERR011089.log
```

respectively. The YAMP log (`Meta_HIT_ERR011089.log`) is described in detail in the [[How to read the logs|How to read the logs]] tutorial.

If we had decided to keep the QC temporary files, we would have obtained six additional files. Two of them, 

```
MetaHit_ERR011089_dedupe_R1.fq.gz
MetaHit_ERR011089_dedupe_R2.fq.gz,
```

will be the result of the de-duplication step (that is, the deduplicated reads). Three, 

```
MetaHit_ERR011089_trimmed_R1.fq
MetaHit_ERR011089_trimmed_R2.fq
MetaHit_ERR011089_trimmed_singletons.fq
```

will be the result of the trimming step, where two files represent the trimmed paired-end reads, and one the trimmed singleton reads (that is those reads which lost their mate). Finally, one file will include the reads that have been removed by the decontamination step (that is the contaminated reads):

```
MetaHit_ERR011089_cont.fq.
```

If we decided to keep also the MetaPhlAn2 and HUMAnN2 temporary file by setting `keepCCtmpfile = true`, we would have had also the following files:

```
MetaHit_ERR011089_bt2out.txt (from MetaPhlAn2)

MetaHit_ERR011089_bowtie2_aligned.sam
MetaHit_ERR011089_bowtie2_aligned.tsv
MetaHit_ERR011089_bowtie2_unaligned.fa
MetaHit_ERR011089_diamond_aligned.tsv
MetaHit_ERR011089_diamond_unaligned.fa
```


Nextflow will also create, in the folder where it has been run, two reports of the used resources, namely `trace.txt` and `timeline.html`, and a working folder, that can be removed with the following command (we suggest to do so since it could be very large):

```
rm -rf work/
```
