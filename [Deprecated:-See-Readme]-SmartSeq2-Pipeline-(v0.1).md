## The pipeline documentation is now kept up to date and released alongside the pipeline in a readme. Please navigate to the latest Smartseq2 Release in Github and then to [/pipelines/smartseq2_single_sample](https://github.com/HumanCellAtlas/skylab/tree/master/pipelines/smartseq2_single_sample)

# SmartSeq2 scRNA-seq Pipeline(v0.1)
Welcome to HCA Skylab scRNA-Seq pipeline page. Using this page will navigate you through our first draft of full-transcriptome-length scRNA-Seq pipeline.  


### Table of Contents
-----------------
* [Environment](#environment)
  * [Pipeline workflow](#pipeline-workflow)
  * [Dockers](#dockers)
  
* [SmartSeq2 scRNASeq pipeline workflow](#SS2_scRNASeq_pipeline)
   * [scRNASeq Data](#scrnaseq-data)
   * [Genome Reference](#genome-reference)
   * [Annotation](#annotation)
   * [Alignment](#alignment)
   * [Quantification](#quantification)
   * [Post Alignment QC](#post-alignment-qc)
* [Pipeline Replication](#pipeline-replication)  
   * [Replication Results](#replication-results)

Environment
====
This pipeline is designed to process scRNA-Seq data in Google cloud computing environment. 

Pipeline Workflow
-----------------
This pipeline is written in [Cromwell/WDL](https://github.com/broadinstitute/cromwell). 

Dockers
-------
There are several Dockers have been built for this pipeline.

* [Picard](https://hub.docker.com/r/humancellatlas/picard/)
* [RSEM](https://hub.docker.com/r/humancellatlas/picard/)
* [STAR+FeatureCounts](https://hub.docker.com/r/humancellatlas/star_dev/)


SmartSeq2 scRNASeq pipeline workflow
====
[[images/SS2_pipeline.png]]

scRNASeq Data
-------------

This dataset was published in this paper ["Single-cell RNA-seq highlights intratumoral heterogeneity in primary glioblastoma" ](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4123637/). A subset of the full dataset were downloaded from [GSE57872](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE57872).

Genome Reference
----------------

Obtain a reference genome from Ensembl, UCSC or NCBI. We use the human genome reference hg19 downloaded from [UCSC](http://hgdownload.soe.ucsc.edu/goldenPath/hg19/bigZips/) in our draft workflow. Further more, we only use a single chromosome (chr21) for our demo workflow. 

Annotation
----------
Genome annotation is obtained from [Gencode](http://www.gencodegenes.org/releases/). We downloaded [v19](http://www.gencodegenes.org/releases/19.html) gtf file. 
We also download [refFlat](http://hgdownload.soe.ucsc.edu/goldenPath/hg19/database/refFlat.txt.gz) file from UCSC.

Alignment
---------
Perform the alignment with STAR to align fastq reads to genome and transcriptome. Reference indexes are built for STAR and RSEM pre-alignment.  For downstream quantification purpose, besides genome aligned bam file, we also output transcriptome aligned bam file from STAR alignment run. 

Quantification
--------------
[RSEM](https://deweylab.github.io/RSEM/) perform expected counts quantification on gene/isoform features from transcriptome aligned bam file. [FeatureCounts](http://bioinf.wehi.edu.au/featureCounts/) perform raw counts quantification on gene/exon/trancript features from genome aligned bam file by only using uniquely mapped reads. 

Post Alignment QC
-----------------
[Picard](https://broadinstitute.github.io/picard/command-line-overview.html) collects two post-alignment QC metrics. [AlignmentSummaryMetrics](https://broadinstitute.github.io/picard/picard-metric-definitions.html#AlignmentSummaryMetrics) is collected by 
 `CollectAlignmentSummaryMetrics` module. [RnaSeqMetrics](https://broadinstitute.github.io/picard/picard-metric-definitions.html#RnaSeqMetrics) is collected by `CollectRnaSeqMetrics` module. 

Pipeline Replication
====
To replicate pipeline results between running environments. Our pipeline is up running in cloud-based computing environment and we try to replicate output of the same pipeline but execute the pipeline in local SGE computing environment. Given the same input fastq files and reference builds, pipeline are executed in both google cloud and local SGE. Then we compare the feature's quantification results, such as RSEM expected counts results.
[[images/SS2_replication_a.png]]

Replication Results
-------------------
We calculated the correlation between RSEM's expected counts from individual two pipeline executions. We also calculated the difference between these two RSEM's expected counts. 
[[images/MGH30A01_100_mint_kco_gene_counts_default_a.png]] [[images/MGH30A01_100bp_Mint_KCO_delta_hist_a.png]]
