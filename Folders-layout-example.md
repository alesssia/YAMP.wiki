This page describes how the folder are structured in the [[How to run YAMP|How to run YAMP]] tutorial, and can be mirrored in your analysis. 
However, we would like to stress that this layout is only an example: you can use any layout you wish and specify the resource paths in the `nextflow.config` file. The [[How to run YAMP|How to run YAMP]] tutorial will explain you how to edit the configuration file.  


## Folder layout

```
.
├── LICENSE
├── README.md
├── YAMP.nf
├── bin
│   ├── fastQC.sh
│   └── logQC.sh
└── data
    └── ERR011089_1.fastq.gz
    └── ERR011089_2.fastq.gz	
├── nextflow.config
└── yampdocker
    └── Dockerfile
└── resources
    └── adapters.fa
	└── bowtie2db
		└── db_v20
			└── mpa_v20_m200.1.bt2
			└── mpa_v20_m200.2.bt2
			└── mpa_v20_m200.3.bt2
			└── mpa_v20_m200.4.bt2
			└── mpa_v20_m200.pkl
			└── mpa_v20_m200.rev.1.bt2
			└── mpa_v20_m200.rev.2.bt2	
    └── chocophlan
	    └── g__Abiotrophia.s__Abiotrophia_defectiva.centroids.v0.1.1.ffn.gz
		└── g__Acaricomes.s__Acaricomes_phytoseiuli.centroids.v0.1.1.ffn.gz
		└── ...	
    └── hg19_main_mask_ribo_animal_allplant_allfungus.fa.gz	
    └── phix174_ill.ref.fa.gz
    └── ref
		└── index
			└── 1
				└── chr1-3_index_k13_c2_b1.block
				└── chr1-3_index_k13_c2_b1.block2.gz
				└── ...
		└── genome
			└── 1
				└──  chr1.chrom.gz
				└──  ...
				└──  chr22.chrom.gz
				└──  info.txt				
				└──  scaffolds.txt				
				└──  summary.txt												
    └── sequencing_artifacts.fa.gz
    └── uniref50
		└── uniref50_annotated.1.1.dmnd
    └── uniref90
		└── uniref90_annotated.1.1.dmnd
```

## Note

When using YAMP on your analysis, please note that:
* the `bowtie2db` folder does not need to be downloaded and the one available within the MetaPhlAn2 installation can be used instead (this is used here for the sake of the example);
* the `adapters.fa`, `phix174_ill.ref.fa.gz` and  `sequencing_artifacts.fa.gz` do not need to be downloaded and those available within the BBmap installation can be used instead (these are used here for the sake of the example);
* the `ref` folder and subfolders will be generated automatically when the file of the contaminant genomes (`hg19_main_mask_ribo_animal_allplant_allfungus.fa.gz`) is indexed by BBMap (see [[Getting started|Getting started]]). 

If you want to use these data, we have generated a data file which includes them all. You can download it either from Zenodo ([https://zenodo.org/record/1068229#.Wh7a3rTQqL4](https://zenodo.org/record/1068229#.Wh7a3rTQqL4)), or using the following command:

```
wget https://zenodo.org/record/1068229/files/YAMP_resources_20171128.tar.gz
```

**Please note that the size of this compressed data file is 16.7 GB.** 

Please also note that, before running YAMP, the FASTA file describing the human (contaminating) genome should be indexed with the following command:

```
bbmap.sh -Xmx24G ref=hg19_main_mask_ribo_animal_allplant_allfungus.fa.gz
```


