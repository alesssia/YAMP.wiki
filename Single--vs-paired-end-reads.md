YAMP can handle both single- and paired-end reads just using a single parameter, that is `librarylayout` in the `nextflow.config` file. The default YAMP behaviour is to use paired-end reads (so `librarylayout = "paired"`) but if you are using single-end reads you should set it to `"single"`. This parameter can also be set at run time, adding `--librarylayout single` or `--librarylayout paired` to the command line, as in the two examples below:

* paired-end reads:
```
nextflow run YAMP.nf --reads1 R1 --reads2 R2 --prefix mysample --outdir outputdir --mode MODE --librarylayout paired
```
where `R1` and `R2` represent the path to the raw data (two compressed paired-end FASTQ files), `mysample` is a prefix that will be used to label all the resulting files, `outputdir` is the directory where the results will be stored, and `MODE` is any of the following: < QC, characterisation, complete >;
* single-end reads:
```
nextflow run YAMP.nf --reads1 R --prefix mysample --outdir outputdir --mode MODE --librarylayout single
```
where `R` represents the path to the raw data (a compressed single-end FASTQ file), and the other parameters are as above.

	