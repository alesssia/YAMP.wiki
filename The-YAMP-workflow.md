<img src="https://sites.google.com/site/populationgenomics/yamp/pipeline.png?attredirects=0" height="800px">

The image above depicts the key steps in the analysis of a metagenomic sample. White rectangles represent data to be provided as input, and blue rectangles those produced in output. Pentagons represent the analysis steps. 

More in details, the QC (green block, performed by means of several tools from [the BBmap suite](https://sourceforge.net/projects/bbmap/)), allows de-duplication, trimming, and decontamination of metagenomics sequences, and each of these steps is accompanied by the visualisation of the data quality (orange block, performed by means of [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)). The QC is followed by multiple steps aiming at characterising the taxonomic and functional diversity of the microbial community (pink block). Namely, taxonomic binning and profiling is performed by means of [MetaPhlAn2](https://bitbucket.org/biobakery/metaphlan2), which uses clade-specific markers to both detect the organisms present in a microbiome sample and to estimate their relative abundance. The functional capabilities of the microbiome community are currently assessed by [the HUMAnN2 pipeline](https://bitbucket.org/biobakery/humann2/wiki/Home) which first stratifies the community in known and unclassified organisms using the MetaPhlAn2's results and the ChocoPhlAn pan-genome database, and then combines these results with those obtained through an organism-agnostic search on the UniRef proteomic database. [QIIME](http://qiime.org/) is used to evaluate multiple diversity measures. 

YAMP can be run in three modes: 
	- from the raw data up to the functional annotation (green, orange and pink blocks),
	- limiting the analysis to the QC steps (green and orange pink blocks), or
	- limiting the analysis to the characterisation of the taxonomic and functional diversity (pink block).

