If you want to run YAMP:

1. Install Nextflow, Docker and/or Singularity, as explained [[here|Getting Started]].	

2. From the command line clone the YAMP GitHub repository, which includes the configuration file:
   ```
   git clone https://github.com/alesssia/YAMP.git
   ```	
3. Enter the YAMP folder:
   ```
   cd YAMP
   ```
4. Download the databases and index the human genome. 
   ```
   wget https://zenodo.org/record/1068229/files/YAMP_resources_20171128.tar.gz
   tar -xzf YAMP_resources_20171128.tar.gz
   bbmap.sh -Xmx12G ref=hg19_main_mask_ribo_animal_allplant_allfungus.fa.gz
   ```
Please note that the compressed data file is 16.7GB large, ~30GB once decompressed. Please set also the BBmap's memory requirement to a value suitable for your system.

5. Run YAMP:
   ```
   nextflow run YAMP.nf --reads1 your_reads_1.fq.gz --reads2 your_reads_2.fq.gz 
   --prefix your_sample_prefix --outdir your_output_folder--mode complete
   --with-docker docker://alesssia/yampdocker
   ``` 
   Do you have single-end reads? No problem, run:
   ```
   nextflow run YAMP.nf --reads1 your_reads.fq.gz --librarylayout single
   --prefix your_sample_prefix --outdir your_output_folder--mode complete
   --with-docker docker://alesssia/yampdocker
   ```

Do you want to know more? Have a look at the other tutorials in this wiki!