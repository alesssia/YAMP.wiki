YAMP returns very detailed logs in order to ensure the so-called *retrospective provenance*, which captures the actual steps executed during the analysis along with all the information about the execution environment -- while the so-called  *prospective provenance*, which describes the step that should be performed during the analysis, is captured by the Nextflow workflow. Prospective and retrospective provenance may not overlap, for instance, because of conditional execution. For a more detailed discussion on provenance, refer for instance to [Davidson, & Juliana Freire. "Provenance and scientific workflows: challenges and opportunities." Proceedings of the 2008 ACM SIGMOD](https://www.researchgate.net/profile/Juliana_Freire/publication/221212739_Provenance_and_scientific_workflows_Challenges_and_opportunities/links/09e4150ca3acfa75d6000000.pdf).

Logs depend on the analysis flow: YAMP ran on *QC* mode will log only information about the QC steps, the quality of paired-end reads will be assessed on both strains, and de-duplication logs will be available only if the de-duplication step is carried out. 
The most comprehensive log will be returned by analyses in *complete* mode, on paired-end reads and with the inclusion of the de-duplication step, that is the one described below. It has been obtained using the example in the [[How to run YAMP|How to run YAMP]] tutorial.


## The header and the *analysis introspection*
 
YAMP logs start with common statements about version, timestamp, and license (here: 0.9.4, 20171205, GNU GPL v3.0), and where also links to issues tracking and project repository are reported.

```
---------------------------------------------
YET ANOTHER METAGENOMIC PIPELINE (YAMP) - Version: 0.9.4 (20171205)
---------------------------------------------

Copyright (C) 2017 Dr Alessia Visconti <alessia.visconti@kcl.ac.uk>

This pipeline is distributed in the hope that it will be useful
but WITHOUT ANY WARRANTY. See the GNU GPL v3.0 for more details.

Please report comments and bugs to alessia.visconti@kcl.ac.uk
or at https://github.com/alesssia/YAMP/issues.
Check https://github.com/alesssia/YAMP for updates and refer to
https://github.com/alesssia/YAMP/wiki for more details.
```

These statements are followed by pieces of information on when the analysis started, and by whom (in this case on Thu Dec 07 09:04:47 GMT 2017 by alesssia), on the analysed sample (here: ./data/ERR011089_1.fastq.gz and ./data/ERR011089_2.fastq.gz), and on the parameters driving the analysis flow (analysis mode, library layout, whether saving temporary files, if de-duplication should be performed).

```
Analysis starting at Thu Dec 07 09:04:47 GMT 2017 by user: alesssia
Analysed sample(s): ./data/ERR011089_1.fastq.gz and ./data/ERR011089_2.fastq.gz
Results will be saved at /users/alessia/yamp/data/Meta_HIT_ERR011089
New files will be saved using the 'Meta_HIT_ERR011089' prefix

Analysis mode? complete
Library layout? paired
Saving QC temporary files? true
Saving community characterisation temporary files? true
Performing de-duplication? true
```

More detailed information about the analysis environment (analysis introspection) follows. First, there are pieces of information on the operating system, Java and Nextflow version:

```
Operating System:
        name:         Linux
        architecture: amd64
        version:      2.6.32-431.17.1.el6.x86_64

Java
        version: 1.8.0_65
        Java Virtual Machine: Java HotSpot(TM) 64-Bit Server VM ; version: 25.65-b01

nextflow:
        version:   0.25.4
        build:     4512
        timestamp: 31-07-2017 10:25 UTC
```

followed by the name of the Docker image (if used), and the Git repository (if Nextflow is run directly from the GitHub source code). If YAMP is run from a cloned repository and using pieces of software installed locally, the repository information will be set to `null` and the docker image to `[:]` (as in the basic tutorial example we report here):

```
Container:
        Docker image: [:]

Repository:
        url:            null
        Git commit ID:  null
        Git branch/tag: null
```

Lastly, the header includes information on the project directory, on the folder where YAMP has been launched, and on the working directory used by Nextflow during the computation. The submitted command line is also reported, along with Nextflow's run tags (name, ID, profile):

```
projectDir: /users/alessia/yamp
launchDir:  /users/alessia/yamp
workingDir: /users/alessia/yamp/data/tmp/Meta_HIT_ERR011089_work

command line: nextflow run pipeline.nf --reads1 ./data/ERR011089_1.fastq.gz --reads2 ./data/ERR011089_2.fastq.gz 
--prefix Meta_HIT_ERR011089 --outdir ./data --mode complete

Run name:   mighty_lamarck
Session ID: 05f5ab72-31ab-42cd-ad5a-b18c0c2ae398
profile:    standard
```


## Quality Assessment, raw data

YAMP performs a step of quality assessment and visualisation on both strains of the paired-end reads (obviously, if using a single-end library layout, only one file will be analysed). Here it is reported the complete log only for the forward strain since the log on the reverse strain includes the same pieces of information.

YAMP starts by logging the starting time, the name of the analysed file (here `ERR011089_1.fastq.gz`, for the reverse strain, as we will see below, it will be `ERR011089_2.fastq.gz`) and reports also the FastQC version and executed command:

```
Performing Quality Control. [Assessment of read quality] at Thu Dec  7 09:04:47 GMT 2017
File being analysed: ERR011089_1.fastq.gz

Using FastQC v0.11.3
Executing command fastqc --quiet --noextract --format fastq --outdir=. --threads 4 ERR011089_1.fastq.gz
```

This is followed by an excerpt of the much more detailed FastQC files, which will be outputted during the analysis step (`Meta_HIT_ERR011089_R1_fastqc.html` and a`Meta_HIT_ERR011089_R1_fastqc.zip`, see the [[How to run YAMP|How to run YAMP]] tutorial), to give users a glimpse of the quality assessment results: 

```
Summary of ERR011089_1.fastq.gz's basic statistic
ERR011089_1.fastq.gz's total reads: 4190512
Per base sequence quality       pass
Per tile sequence quality       fail
Per sequence quality scores     pass
Per base sequence content       pass
Per sequence GC content pass
Per base N content      pass
Sequence Length Distribution    fail
Sequence Duplication Levels     pass
Overrepresented sequences       pass
Adapter Content pass
Kmer Content    warn

#Measure        Value
Filename        ERR011089_1.fastq.gz
File type       Conventional base calls
Encoding        Sanger / Illumina 1.9
Total Sequences 4190512
Sequences flagged as poor quality       0
Sequence length 0-75
%GC     49

Sequence Duplication Levels     pass
#Total Deduplicated Percentage  99.13431595706442
#Duplication Level      Percentage of deduplicated      Percentage of total
1       99.15528047069672       98.29690902993389
2       0.8191114427571087      1.624041051406602
3       0.023414216179040496    0.0696345691374003
4       0.0020907150830619804   0.008290464384818662
5       0.0     0.0
6       0.0     0.0
7       0.0     0.0
8       0.0     0.0
9       0.0     0.0
>10     1.0315528404095814E-4   0.0011248851372832774
>50     0.0     0.0
>100    0.0     0.0
>500    0.0     0.0
>1k     0.0     0.0
>5k     0.0     0.0
>10k+   0.0     0.0

Kmer Content    warn
#Sequence       Count   PValue  Obs/Exp Max     Max Obs/Exp Position
GGGGGGT 1050    1.2523284E-5    5.8842134       69
CCCCCCT 985     1.8808153E-4    5.5755663       69
CCCCCCA 1005    2.5066285E-4    5.4646096       69
```


Finally, YAMP reports the ending time, including the total duration, in seconds:

```
Quality assessment on ERR011089_1.fastq.gz terminated at Thu Dec  7 09:05:14 GMT 2017 (27.508713299 seconds)
```

The logs will be followed by data on the reverse strain:

```
Performing Quality Control. [Assessment of read quality] at Thu Dec  7 09:04:47 GMT 2017
File being analysed: ERR011089_2.fastq.gz

Using FastQC v0.11.3
Executing command fastqc --quiet --noextract --format fastq --outdir=. --threads 4 ERR011089_2.fastq.gz

Summary of ERR011089_2.fastq.gz's basic statistic
ERR011089_2.fastq.gz's total reads: 4190512

[...]

Quality assessment on ERR011089_2.fastq.gz terminated at Thu Dec  7 09:05:16 GMT 2017 (29.508422139 seconds)
```


## Quality Control, Step 1: de-duplication

Since we asked for de-duplication, the log will continue with information on the de-duplication step, that is again starting time, software version and command submitted:

```
Performing Quality Control. STEP 1 [De-duplication] at Thu Dec  7 09:04:47 GMT 2017

Using clumpify.sh in BBMap version 37.10
Executing command: clumpify.sh -Xmx32G in1=ERR011089_1.fastq.gz in2=ERR011089_2.fastq.gz 
out1=Meta_HIT_ERR011089_dedupe_R1.fq.gz out2=Meta_HIT_ERR011089_dedupe_R2.fq.gz qin=33 
dedupe subs=0 threads=4
```

followed by statistics on the number of duplicates found and removed:

```
Clumpify's de-duplication stats:

Reads In:            8381024
Clumps Formed:       2925648
Duplicates Found:       4020

8377004 out of 8381024 paired reads survived de-duplication (99.952%, 4020 reads removed)
```

and by information on the run ending time and duration:

```
STEP 1 (Quality control) terminated at Thu Dec  7 09:06:23 GMT 2017 (95.773054246 seconds)
```


## Quality Control, Step 2: trimming

After the optional de-duplication, read are trimmed and information about starting time, software version and command submitted are logged. Since this step also uses external resources (specified in the `nextflow.config` file) for identifying adapters and synthetic contaminants, these files are reported as well:

```
Performing Quality Control. STEP 2 [Trimming] at Thu Dec  7 09:06:23 GMT 2017

Using bbduk.sh in BBMap version 37.10
Using adapters in /users/alessia/yamp/resources/adapters.fa
Using synthetic contaminants in /users/alessia/yamp/resources/phix174_ill.ref.fa.gz and in /users/alessia/yamp/resources/sequencing_artifacts.fa.gz
```

Trimming is performed in two sub-steps. First adapters and low-quality bases are trimmed out, and the executed command and statistics are reported:

```
Executing command: bbduk.sh -Xmx32G in=Meta_HIT_ERR011089_dedupe_R1.fq.gz in2=Meta_HIT_ERR011089_dedupe_R2.fq.gz out=Meta_HIT_ERR011089_trimmed_R1_tmp.fq out2=Meta_HIT_ERR011089_trimmed_R2_tmp.fq 
outs=Meta_HIT_ERR011089_trimmed_singletons_tmp.fq ktrim=r k=23 mink=11 hdist=1 qtrim=rl trimq=10  minlength=60 
ref=adapters.fa qin=33 threads=4 tbo tpe ow

BBduk's trimming stats (trimming adapters and low quality bases):
Input:                          8377004 reads           628185000 bases.
QTrimmed:                       901307 reads (10.76%)   10089152 bases (1.61%)
KTrimmed:                       12504 reads (0.15%)     248122 bases (0.04%)
Trimmed by overlap:             1086 reads (0.01%)      10910 bases (0.00%)
Total Removed:                  91252 reads (1.09%)     10348184 bases (1.65%)
Result:                         8285752 reads (98.91%)  617836816 bases (98.35%)

40175 singleton reads whose mate was trimmed shorter preserved
```

This sub-step may lead to the generation of singleton reads, which are reads whose mate has been discarded because it became too short (this can happen only with paired-end sequencing layout) so the second sub-step, that is the deletion of synthetic contaminants, is performed twice: once on the paired-end reads which survived, and once on the singleton reads, and statistics are reported for both:

```
Executing command: bbduk.sh -Xmx32G in=Meta_HIT_ERR011089_trimmed_R1_tmp.fq in2=Meta_HIT_ERR011089_trimmed_R2_tmp.fq
out=Meta_HIT_ERR011089_trimmed_R1.fq out2=Meta_HIT_ERR011089_trimmed_R2.fq k=31 ref=phix174_ill.ref.fa.gz,sequencing_artifacts.fa.gz
qin=33 threads=4 ow

BBduk's trimming stats (synthetic contaminants):
Input:                          8285752 reads           617836816 bases.
Contaminants:                   0 reads (0.00%)         0 bases (0.00%)
Total Removed:                  0 reads (0.00%)         0 bases (0.00%)
Result:                         8285752 reads (100.00%)         617836816 bases (100.00%)

Executing command: bbduk.sh -Xmx32G in=Meta_HIT_ERR011089_trimmed_singletons_tmp.fq out=Meta_HIT_ERR011089_trimmed_singletons.fq 
k=31 ref=phix174_ill.ref.fa.gz,sequencing_artifacts.fa.gz qin=33 threads=4 ow

BBduk's trimming stats (synthetic contaminants, singleton reads):
Input:                          40175 reads             2925971 bases.
Contaminants:                   0 reads (0.00%)         0 bases (0.00%)
Total Removed:                  0 reads (0.00%)         0 bases (0.00%)
Result:                         40175 reads (100.00%)   2925971 bases (100.00%)
```

As before, information on the run ending time and duration close this section of the log file:

```
STEP 2 (Quality Control) terminated at Thu Dec  7 09:07:55 GMT 2017 (92.294477646 seconds)
```


## Quality Assessment, trimmed reads

Trimmed reads are then assessed, and information similar to those logged for the raw reads are reported:

```
Performing Quality Control. [Assessment of read quality] at Thu Dec  7 09:07:55 GMT 2017
File being analysed: Meta_HIT_ERR011089_trimmed_R1.fq

Using FastQC v0.11.3
Executing command fastqc --quiet --noextract --format fastq --outdir=. --threads 4 Meta_HIT_ERR011089_trimmed_R1.fq

[...]

Quality assessment on Meta_HIT_ERR011089_trimmed_R1.fq terminated at Thu Dec  7 09:08:26 GMT 2017 (30.732570947 seconds)

Performing Quality Control. [Assessment of read quality] at Thu Dec  7 09:07:55 GMT 2017
File being analysed: Meta_HIT_ERR011089_trimmed_R2.fq

Using FastQC v0.11.3
Executing command fastqc --quiet --noextract --format fastq --outdir=. --threads 4 Meta_HIT_ERR011089_trimmed_R2.fq

[...]

Quality assessment on Meta_HIT_ERR011089_trimmed_R2.fq terminated at Thu Dec  7 09:08:25 GMT 2017 (29.691225506 seconds)
```

## Quality Control, Step 2: decontamination

The last step of the QC analysis block is the decontamination, which prints again information on starting time, software version, external resources queried and command submitted:

```
Performing Quality Control. STEP 3 [Decontamination] at Thu Dec  7 09:07:55 GMT 2017

Using bbwrap.sh in BBMap version 37.10
Using contaminant (pan)genome indexed in /users/alessia/yamp/resources/

Executing command: bbwrap.sh  -Xmx32G mapper=bbmap append=t in1=Meta_HIT_ERR011089_trimmed_R1.fq,Meta_HIT_ERR011089_trimmed_singletons.fq
in2=Meta_HIT_ERR011089_trimmed_R2.fq,null outu=Meta_HIT_ERR011089_clean.fq outm=Meta_HIT_ERR011089_cont.fq minid=0.95 
maxindel=3 bwr=0.16 bw=12 minhits=2 qtrim=rl trimq=10 path=resources qin=33 threads=4 untrim quickmatch fast ow
```

followed by statistics on the decontamination process (on surviving paired-end and singleton reads, since we are using paired-end sequencing layout):

```
BBwrap's human decontamination stats (paired reads):
Read 1 data:            pct reads       num reads       pct bases          num bases

mapped:                   0.0002%               9         0.0002%                665
unambiguous:              0.0002%               9         0.0002%                665
ambiguous:                0.0000%               0         0.0000%                  0
low-Q discards:           0.0000%               0         0.0000%                  0

perfect best site:        0.0001%               3         0.0001%                225
semiperfect site:         0.0001%               3         0.0001%                225
rescued:                  0.0000%               0

Match Rate:                   NA               NA        97.7444%                650
Error Rate:              66.6667%               6         2.2556%                 15
Sub Rate:                66.6667%               6         2.2556%                 15
Del Rate:                 0.0000%               0         0.0000%                  0
Ins Rate:                 0.0000%               0         0.0000%                  0
N Rate:                   0.0000%               0         0.0000%                  0

Read 2 data:            pct reads       num reads       pct bases          num bases

mapped:                   0.0002%               8         0.0002%                587
unambiguous:              0.0002%               7         0.0002%                512
ambiguous:                0.0000%               1         0.0000%                 75
low-Q discards:           0.0000%               0         0.0000%                  0

perfect best site:        0.0000%               2         0.0000%                150
semiperfect site:         0.0000%               2         0.0000%                150
rescued:                  0.0000%               0

Match Rate:                   NA               NA        97.6150%                573
Error Rate:              75.0000%               6         2.2147%                 13
Sub Rate:                75.0000%               6         2.2147%                 13
Del Rate:                 0.0000%               0         0.0000%                  0
Ins Rate:                 0.0000%               0         0.0000%                  0
N Rate:                  12.5000%               1         0.1704%                  1

BBmap's human decontamination stats (singletons reads):
N Rate:                   0.0000%               0         0.0000%                  0
Read 1 data:            pct reads       num reads       pct bases          num bases

mapped:                   0.0224%               9         0.0214%                622
unambiguous:              0.0149%               6         0.0144%                419
ambiguous:                0.0075%               3         0.0070%                203
low-Q discards:           0.9907%             398         0.8198%              23880

perfect best site:        0.0000%               0         0.0000%                  0
semiperfect site:         0.0000%               0         0.0000%                  0

Match Rate:                   NA               NA        96.9453%                603
Error Rate:               1.0333%               9         2.7331%                 17
Sub Rate:                 1.0333%               9         2.7331%                 17
Del Rate:                 0.0000%               0         0.0000%                  0
Ins Rate:                 0.0000%               0         0.0000%                  0
N Rate:                   0.2296%               2         0.3215%                  2

8325892 reads survived decontamination (35 reads removed)
```

and running time:

```
STEP 3 (Quality Control) terminated at Thu Dec  7 09:12:34 GMT 2017 (278.405736838 seconds)
```


## Quality Assessment, decontaminated reads

Decontaminated reads, which are stored in a single file including both strains, are then assessed, and information similar to those logged for the raw and trimmed reads are reported:

```
Performing Quality Control. [Assessment of read quality] at Thu Dec  7 09:12:34 GMT 2017
File being analysed: Meta_HIT_ERR011089_clean.fq

Using FastQC v0.11.3
Executing command fastqc --quiet --noextract --format fastq --outdir=. --threads 4 Meta_HIT_ERR011089_clean.fq

[...]

Quality assessment on Meta_HIT_ERR011089_clean.fq terminated at Thu Dec  7 09:13:14 GMT 2017 (40.644258804 seconds)
```

## Community characterisation, Step 1: Taxonomic binning and profiling

The first step of the community characterisation analysis block is the taxonomic binning and profiling, which logs again information on starting and ending time, software version, external resources queried, and command submitted, along with statistics on the identified microbial community:

```
Performing Community Characterisation. STEP 1 [Estimates microbial abundances] at Thu Dec  7 09:12:34 GMT 2017

Using MetaPhlAn version 2.6.0   (19 August 2016)
Using BowTie2 database in /users/alessia/yamp/resources/bowtie2db/db_v20/

Executing command: metaphlan2.py --input_type fastq --tmp_dir=. --biom Meta_HIT_ERR011089.biom --bowtie2out=Meta_HIT_ERR011089_bt2out.txt
--mpa_pkl mpa_v20_m200.pkl  --bowtie2db db_v20/mpa_v20_m200 --bt2_ps very-sensitive --nproc 4 Meta_HIT_ERR011089_clean.fq
Meta_HIT_ERR011089_metaphlan_bugs_list.tsv

6 phylum found
10 class found
11 order found
22 family found
35 genus found
68 species found

STEP 1 (Community Characterisation) terminated at Thu Dec  7 09:15:23 GMT 2017 (169.530356689 seconds)
```

## Community characterisation, Step 2: Evaluating alpha-diversity

The information on microbial community composition is then used to assess several alpha-diversity measures, and statistics on this step are logged:

```
Performing Community Characterisation. STEP 2 [Evaluating alpha-diversity] at Thu Dec  7 09:15:23 GMT 2017

Using Version: alpha_diversity.py 1.9.1
Newick tree not used, PD_whole_tree skipped

Executing command: alpha_diversity.py -i Meta_HIT_ERR011089.biom -o Meta_HIT_ERR011089_alpha_diversity.tsv -m
ace,berger_parker_d,brillouin_d,chao1,chao1_ci,dominance,doubles,enspie,equitability,esty_ci,fisher_alpha,gini_index,goods_coverage,
heip_e,kempton_taylor_q,margalef,mcintosh_d,mcintosh_e,menhinick,michaelis_menten_fit,observed_otus,observed_species,osd,
simpson_reciprocal,robbins,shannon,simpson,simpson_e,singles,strong


STEP 2 (Community Characterisation) terminated at Thu Dec  7 09:15:27 GMT 2017 (3.310795355 seconds)
```

Here we do not use a Newick tree, so, as reported, the `PD_whole_tree` measure is not used. If we had, we would see here information on the Newick tree file path set in the `nextflow.config` file. 


## Community characterisation, Step 3: Functional annotation

The final analysis step is the functional annotation, which logs the same pieces of information we saw for the other steps. Here only an excerpt of the HUMAnN2 log is reported, while, as mentioned, more detailed statistics can be found in the `Meta_HIT_ERR011089_HUMAnN2.log` (see the [[How to run YAMP|How to run YAMP]] tutorial).

```
Performing Community Characterisation. STEP 3 [Performing functional annotation] with HUMAnN2 at Thu Dec  7 09:15:24 GMT 2017

Using humann2 v0.10.0
Using ChocoPhlAn database in /users/alessia/yamp/resources/chocophlan
Using UniRef database in /users/alessia/yamp/resources/uniref/uniref90

Executing command: humann2 --input Meta_HIT_ERR011089_clean.fq --output . --output-basename Meta_HIT_ERR011089 
--taxonomic-profile Meta_HIT_ERR011089_metaphlan_bugs_list.tsv --nucleotide-database chocophlan --protein-database uniref 
--pathways metacyc --threads 4 --memory-use minimum > Meta_HIT_ERR011089_HUMAnN2.log

Total species selected from prescreen: 65
Selected species explain 99.86% of predicted community composition
Unaligned reads after nucleotide alignment: 63.6641773222 %
Total gene families after translated alignment: 188257
Unaligned reads after translated alignment: 43.3036682270 %
More information on HUMAnN2 run are available in the Meta_HIT_ERR011089_HUMAnN2.log file

STEP 3 (Community Characterisation) terminated at Thu Dec  7 10:15:59 GMT 2017 (3635.750029795 seconds)
```




