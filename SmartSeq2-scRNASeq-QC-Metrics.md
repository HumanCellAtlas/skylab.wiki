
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
These metrics can be used to provide overall idea of the quality of alignment for your libraries

[[images/metrics/aln_metrics_pic.png]]

RNA Metrics
-----------
These metrics provide important summary based on gene annotation.

[[images/metrics/rna_metrics_pic.png]]

Insertion Metrics
-----------------
These metrics provide based information on insert sizes for paired-end library. 

[[images/metrics/insert_metrics_pic.png]]

Duplication Metrics
-------------------

These metrics provid level of duplication(post alignment). 
 
 [[images/metrics/dedup_metrics_pic.png]]

Example dataset
===============

In this task, we applied a [scRNA-Seq pipeline](https://github.com/HumanCellAtlas/skylab/wiki/SmartSeq2-Pipeline-(v0.1)) on a published dataset [GSE47872](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE57872). We selected single cell samples include primary Glioblastoma and Gliomasphere Cell Line cells. The sample counts are listed below:

|             |  25bp | 100bp |
|------------:|------:|------:|
| Glioblastoma | 581 | 96 |
|Gliomasphere Cell Line | 195 | 0|          
