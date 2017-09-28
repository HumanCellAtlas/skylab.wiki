
Sequencing QC metrics and its visualization can not only provide overall view of quality for experiment but also play important role in quality troubleshooting, library construction improvement. 

## Table of Contents
--------------------
* [scRNASeq QC Metrics](#rnaseq-qc-metrics)
    * [Alignment Metrics](#alignment-metrics)
    * [RNA Metrics](#rna-metrics)
    * [Insertion Metrics](#insertion-metrics)
    * [Duplciation Metrics](#duplication-metrics)
 
* [Examples](#examples)
  * [Sample Details](#sample-details)
  * [QC Metrics and Visualization](#qc-metrics-and-visualization)
    * [Same Read Length Library](#same-read-length-library)
    * [Different Read Length Sample](#different-read-length-sample)

scRNASeq QC Metrics
===================
Tables of metrics can provide an overview of alignment statistics,rna sequencing quality and more. 

Alignment Metrics
-----------------
Alignment metrics can be used to provide overall idea of the quality of alignment for your libraries. One of important metrics is  `PCT_PF_ALIGNED` which indicates the percentage of reads mapped to reference genome. Another important metrics is `PF_MISMATCH_RATE`, which can provide overall alignment quality. Example shown below.

[[images/metrics/aln_metrics_pic.png]]

RNA Metrics
-----------
RNA metrics provide important summary based on gene annotation. `PCT_USABLEBASES` indicates the percentage of bases mapped to transcriptome(mRNA+UTR regions). This metrics provide overall view of quality of RNA sequencing. High values in `PCT_INTRONIC_BASES`, `PCT_INERGENIC_BASES` and `PCT_RIBOSOMAL_BASES` indicate low quality or degraded RNA. High in `MEDIAN_3PRIME_BIAS` also indicates high chance of degraded RNA. Example shown below.

[[images/metrics/rna_metrics_pic.png]]

Insertion Metrics
-----------------
These metrics provide based information on insert sizes for paired-end library. This metrics can be used to ensure that pair-end libraries are constructed as expected. Example shown below.

[[images/metrics/insert_metrics_pic.png]]

Duplication Metrics
-------------------

These metrics provide level of duplication(post alignment). This is coordinates based method, not raw fastq data based method. Example shown below.
 
 [[images/metrics/dedup_metrics_pic.png]]

Example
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

We collected all metrics together and generated one [table](datafile/all_samples_metrics.csv "data csv"). We visualized several important metrics shown as below. 

Same Read Length Library
------------------------
First,We examined metrics between two different celltype with the same read length 25bp.

`TOTAL_READS` metrics' density plot shown in figure. Cancer primary cells yields slightly less total number of reads
[[images/metrics/picard_TOTAL_READS_hist_density.png]]

`PCT_PF_READS_ALIGNED` density plot. Overall, both celltypes yield ~75% alignment rate. There is a unusual peak at 25% alignment rate.
[[images/metrics/picard_PCT_PF_READS_ALIGNED_hist_density.png]]

`PF_MISMATCH_RATE` density plot. Primary cells `PF_MISMATCH_RATE` have abnormal two peaks. 
[[images/metrics/picard_PF_MISMATCH_RATE_hist_density.png]]

`PCT_USABLE_BASES` density plot.
[[images/metrics/picard_PCT_USABLE_BASES_hist_density.png]]

`PCT_RIBOSOMAL_BASES` density plot. Both celltype yield good percentage of ribosomal bases. 
[[images/metrics/picard_PCT_RIBOSOMAL_BASES_hist_density.png]]

`MEDIAN_CV_COVERAGE` density plot. The median coefficient of variation (CV) or stdev/mean for coverage values of the 1000 most highly expressed transcripts. Low values is ideal
[[images/metrics/picard_MEDIAN_CV_COVERAGE_hist_density.png]]

`MEDIAN_3PRIME_BIAS` and `MEDIAN_5PRIME_BIAS` density plots. Both celltypes show low 5' and 3' end bias but there is a long tail extend to high bias region which indicate there are degradation in some of cells.
[[images/metrics/picard_MEDIAN_3PRIME_BIAS_hist_density.png]]

[[images/metrics/picard_MEDIAN_5PRIME_BIAS_hist_density.png]]

`MEDIAN_INSERT_SIZE` and `MEDIAN_ABSOLUTE_DEVIATION` density plots.  both celltypes fall into expected region, 200~400bp 
[[images/metrics/picard_MEDIAN_INSERT_SIZE_hist_density.png]]

[[images/metrics/picard_MEDIAN_ABSOLUTE_DEVIATION_hist_density.png]]

`PERCENT_DUPLICATION` density plot. Both celltypes show ~10% of duplication rate and a subset of cells show high duplication rate ~75%.
[[images/metrics/picard_PERCENT_DUPLICATION_hist_density.png]]

Different Read Length Sample
----------------------------

Then we examined 96 paired samples and both sample in a pair were sequenced from the same library but yield at different read length, 25bp(L25bp) and 100bp(L100bp). 

For alignment, we examined `PCT_PF_READS_ALIGNED`, `PF_MISMATCH_RATE` and `MEDIAN_CV_COVERAGE` between paired L100bp and L25bp samples. L100bp and L25bp have similar `PCT_PF_READS_ALIGNED`. L100bp samples have lower value of CV (which is ideal). L100bp samples have much higher `PF_MISMATCH_RATE` compared to L25bp. The cause for this difference is unclear, maybe due to the parameters we used to run STAR alignment.  

[[images/metrics/picard_PCT_PF_READS_ALIGNED_hist_density.png]]

[[images/metrics/picard_PF_MISMATCH_RATE_100bp_vs_25bp_hist_density.png]]

[[images/metrics/picard_MEDIAN_CV_COVERAGE_100bp_vs_25bp_hist_density.png]]

For RNA metrics, we examined `PCT_USABLE_BASES` and `PCT_INTRONIC_BASES`, `PCT_RIBOSOMAL_BASES`. Since paired L100bp and L25bp samples are actually sequenced from the same library, it is not surprising to observe the high consistency in  rna metrics. 

[[images/metrics/picard_PCT_USABLE_BASES_100bp_vs_25bp_hist_density.png]]

[[images/metrics/picard_PCT_INTRONIC_BASES_100bp_vs_25bp_hist_density.png]]

[[images/metrics/picard_PCT_RIBOSOMAL_BASES_100bp_vs_25bp_hist_density.png]]

For Insertion Size metrics, we examined `MEDIAN_INSERT_SIZE`. This metrics is high consistent between L100bp and L25bp samples.

[[images/metrics/picard_MEDIAN_INSERT_SIZE_100bp_vs_25bp_hist_density.png]]

For Duplication metrics, we examined `PERCENT_DUPLICATION`. L100bp show lower duplication rate.

[[images/metrics/picard_PERCENT_DUPLICATION_100bp_vs_25bp_hist_density.png]]
