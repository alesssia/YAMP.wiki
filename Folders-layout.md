This page describes how the folder are structured in the released version of YAMP. This is also the expected layout for the [[How to run YAMP|How to run YAMP]] tutorial, and can be mirrored in your analysis. 

However, we would like to stress that this layout is only an example: you can use any layout you wish and specify the resource paths in the `config` files, as explained in the [[How to use Nextflow profiles|How to use Nextflow profiles]]. tutorial.

Files with a (*) are not provided with the YAMP repository and should be downloaded as explained [[here|Getting Started]]. They are shown here only for the sake of completeness, since the default configuration files and tutorials are expecting them to be in these paths. 


```
.
├── LICENSE
├── README.md
├── YAMP.nf
├── assets
│   ├── data
│   │   ├── adapters.fa
│   │   ├── chocophlan
│   │   │   └── ... (*)
│   │   ├── hg19_main_mask_ribo_animal_allplant_allfungus.fa.gz (*)
│   │   ├── metaphlan_databases
│   │   │   └── ... (*)
│   │   ├── phix174_ill.ref.fa.gz
│   │   ├── sequencing_artifacts.fa.gz
│   │   └── uniref
│   │       └── ... (*)
│   ├── demo
│   │   ├── chocophlan
│   │   │   ├── g__Bacillus.s__Bacillus_paralicheniformis.centroids.v296_201901.ffn.gz
│   │   │   ├── g__Chlamydia.s__Chlamydia_trachomatis.centroids.v296_201901.ffn.gz
│   │   │   ├── g__Deinococcus.s__Deinococcus_soli_Cha_et_al_2016.centroids.v296_201901.ffn.gz
│   │   │   ├── g__Haemophilus.s__Haemophilus_influenzae.centroids.v296_201901.ffn.gz
│   │   │   ├── g__Intrasporangium.s__Intrasporangium_calvum.centroids.v296_201901.ffn.gz
│   │   │   ├── g__Moraxella.s__Moraxella_catarrhalis.centroids.v296_201901.ffn.gz
│   │   │   ├── g__Phaeobacter.s__Phaeobacter_inhibens.centroids.v296_201901.ffn.gz
│   │   │   ├── g__Riemerella.s__Riemerella_anatipestifer.centroids.v296_201901.ffn.gz
│   │   │   └── g__Staphylococcus.s__Staphylococcus_aureus.centroids.v296_201901.ffn.gz
│   │   ├── genome.fa
│   │   ├── ref
│   │   │   ├── genome
│   │   │   │   └── 1
│   │   │   │       ├── chr1.chrom.gz
│   │   │   │       ├── info.txt
│   │   │   │       ├── scaffolds.txt.gz
│   │   │   │       └── summary.txt
│   │   │   └── index
│   │   │       └── 1
│   │   │           ├── chr1_index_k13_c15_b1.block
│   │   │           └── chr1_index_k13_c15_b1.block2.gz
│   │   └── uniref
│   │       └── uniref90_demo_prots_v201901.dmnd
│   ├── foreign_genome_indexing_mqc
│   ├── merge_paired_end_cleaned_mqc.yaml
│   ├── no_dedup.yaml
│   └── pipeline.png
├── bin
│   ├── generate_alpha_diversity_log.sh
│   ├── scrape_decontamination_log.sh
│   ├── scrape_dedup_log.sh
│   ├── scrape_profile_functions.sh
│   ├── scrape_profile_taxa_log.sh
│   ├── scrape_remove_synthetic_contaminants_log.sh
│   ├── scrape_software_versions.py
│   └── scrape_trimming_log.sh
├── conf
│   ├── awsbatch.config
│   ├── base.config
│   ├── multiqc_config.yaml
│   ├── test.config
│   ├── test_paired_end_QC.config
│   ├── test_paired_end_characterisation.config
│   ├── test_paired_end_complete.config
│   ├── test_single_end_QC.config
│   ├── test_single_end_characterisation.config
│   └── test_single_end_complete.config
├── data
│   └── test_data
│       ├── paired_end_QCd.fq.gz
│       ├── random_ncbi_reads_with_duplicated_and_contaminants.fastq.gz
│       ├── random_ncbi_reads_with_duplicated_and_contaminants_R1.fastq.gz
│       ├── random_ncbi_reads_with_duplicated_and_contaminants_R2.fastq.gz
│       ├── single_end_QCd.fq.gz
└── nextflow.config
```





