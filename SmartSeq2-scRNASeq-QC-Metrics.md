
Sequencing QC metrics and its visualization can not only provide overall view of quality for experiment but also play important role in quality troubleshooting, library construction improvement. 

## Table of Contents
--------------------
* [scRNASeq QC Metrics](#rnaseq-qc-metrics)
    * [Alignment Metrics](#alignment-metrics)
    * [RNA Metrics](#rna-metrics)
    * [Insertion Metrics](#insertion-metrics)
    * [Duplciation Metrics](#duplication-metrics)
 
* [Example dataset](#example-dataset)
  * [Sample Details](#sample=-details)
  * [QC Metrics and Visualization](#qc-metric-and-visualization)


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

Sample Details
--------------

In this task, we applied a [scRNA-Seq pipeline](https://github.com/HumanCellAtlas/skylab/wiki/SmartSeq2-Pipeline-(v0.1)) on a published dataset [GSE47872](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE57872). We selected single cell samples include primary Glioblastoma and Gliomasphere Cell Line cells. The sample counts are listed below:

|             |  25bp | 100bp |
|------------:|------:|------:|
| Glioblastoma | 581 | 96 |
|Gliomasphere Cell Line | 195 | 0|          


QC Metrics and Visualization
----------------------------

We collected all matrics together and generated one [table](datafile/all_samples_metrics.csv "data csv"). We visualized several important metrics shown as below. 
First we examed metrics between two different celltype 

`TOTAL_READS` metrics' density plot shown in figure. there are fairely even number of reads generated among two celltypes.  
[[images/metrics/picard_TOTAL_READS_hist_density.png]]

`PCT_PF_READS_ALIGNED` density plot. There is no significant difference between celltype but there is unusual peak at lower end, which indicate low alignment rate.
[[images/metrics/picard_PCT_PF_READS_ALIGNED_hist_density.png]]

`PF_MISMATCH_RATE` density plot. primary cancer cell show an unusual peak at high mismatching rate. 
[[images/metrics/picard_PF_MISMATCH_RATE_hist_density.png]]

`PCT_USABLE_BASES` density plot.
[[images/metrics/picard_PCT_USABLE_BASES_hist_density.png]]

`PCT_RIBOSOMAL_BASES`
[[images/metrics/picard_PCT_RIBOSOMAL_BASES_hist_density.png]]

`MEDIAN_CV_COVERAGE` density plot. The median coefficient of variation (CV) or stdev/mean for coverage values of the 1000 most highly expressed transcripts. lower values is ideal
[[images/metrics/picard_MEDIAN_CV_COVERAGE_hist_density.png]]

`MEDIAN_3PRIME_BIAS` and `MEDIAN_5PRIME_BIAS`. Majority samples have low 5' and 3' end bia but there is a long tail extend to high bias region which indicate there are degradation in some of samples.
[[images/metrics/picard_MEDIAN_3PRIME_BIAS_hist_density.png]]

[[images/metrics/picard_MEDIAN_5PRIME_BIAS_hist_density.png]]

`MEDIAN_INSERT_SIZE` and `MEDIAN_ABSOLUTE_DEVIATION` both metrics fall into expected region, 200~400bp 
[[images/metrics/picard_MEDIAN_INSERT_SIZE_hist_density.png]]

[[images/metrics/picard_MEDIAN_ABSOLUTE_DEVIATION_hist_density.png]]

`PERCENT_DUPLICATION`
[[images/metrics/picard_PERCENT_DUPLICATION_hist_density.png]]
