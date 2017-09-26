
Sequencing QC metrics and its visualization can not only provide overall view of quality for experiment but also play important role in quality troubleshooting, library construction improvement. 

## Table of Contents
--------------------
* [scRNASeq QC Metrics](#rnaseq-qc-metrics)
    * [Alignment Metrics](#alignment-metrics)
    * [RNA Metrics](#rna-metrics)
    * [Insertion Metrics](#insertion-metrics)
    * [Duplciation Metrics](#duplication-metrics)
 
* [Example dataset](#example-dataset)
  * [sample details](#sample=-details)
  * [QC metrics and visualization](#qc-metric-and-visualization)


scRNASeq QC Metrics
===================
Tables of metrics can provide an overiew of alignment statistics,rna sequencing quality and more. 

Alignment Metrics
-----------------
Alignment metrics can be used to provide overall idea of the quality of alignment for your libraries. One of important metrics is  `PCT_PF_ALIGNED` which indicates the percentage of reads mapped to reference genome. Another important metrics is `PF_MISMATCH_RATE`, wchich can provide overall alignment quality.

[[images/metrics/aln_metrics_pic.png]]

RNA Metrics
-----------
RNA metrics provide important summary based on gene annotation. `PCT_USABLEBASES` indicates the percentage of bases mapped to transcriptome(mRNA+UTR regions). This meitrics provide overall view of quality of RNA sequencing. High values in `PCT_INTRONIC_BASES`, `PCT_INERGENIC_BASES` and `PCT_RIBOSOMAL_BASES` indicate low quality or degraded RNA. High in `MEDIAN_3PRIME_BIAS` also indicates high chance of degraded RNA. 

[[images/metrics/rna_metrics_pic.png]]

Insertion Metrics
-----------------
These metrics provide based information on insert sizes for paired-end library. This metrics can be used to ensure that paire-end libraries are constructed as expected. 

[[images/metrics/insert_metrics_pic.png]]

Duplication Metrics
-------------------

These metrics provid level of duplication(post alignment). This is cordinates based method, not raw fastq data based method. 
 
 [[images/metrics/dedup_metrics_pic.png]]

Example dataset
===============

In this task, we applied a [scRNA-Seq pipeline](https://github.com/HumanCellAtlas/skylab/wiki/SmartSeq2-Pipeline-(v0.1)) on a published dataset [GSE47872](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE57872). We selected single cell samples include primary Glioblastoma and Gliomasphere Cell Line cells. The sample counts are listed below:

|             |  25bp | 100bp |
|------------:|------:|------:|
| Glioblastoma | 581 | 96 |
|Gliomasphere Cell Line | 195 | 0|          
