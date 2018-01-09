# Informatics Full Length scRNA-Seq Processing Pipeline

## Menu
* [**scRNASeq Pipeline Overview**](#scrnaseq-pipeline-overview)
	* [Pipeline Schematics](#pipeline-schematics)
* [**SmartSeq2 scRNASeq QC**](#smartseq2-scrnaseq-qc)
  * [Reference Genomes And Annotation](#reference-genomes-and-annotation)
  * [Build Reference Index](#build-reference-index)
  * [Aligner and Alignment](#aligner-and-alignment)
  * [Picard Post Alignment QC](#picard-post-alignment-qc)
* [**SmartSeq2 scRNASeq Quantificatin**](#smartseq2-scrnaseq-quantification)
	* [Transcriptome Alignment](#transcriptome-alignment)
	* [RSEM quantification](#rsem-quantification)
* [**Enviroment**](#environment)
* [**QC Reports**](#qc-reports)
## scRNASeq Pipeline Overview

The full length scRNASeq pipeline is designed as part of [Human Cell Atlas](https://www.humancellatlas.org/) series. The full pipeline package is freely available on [Github](https://github.com/HumanCellAtlas/skylab) and can be run in Google Cloud environment executed with a WDL runner called [crowmell](https://github.com/broadinstitute/cromwell).
The current pipeline is originally designed for sequencing constructed by [SmartSeq2 protocol](https://www.nature.com/articles/nprot.2014.006) and can work with paired-ended, and strand-specific or non-strand specific scRNA-seq.
### Pipeline Schematics
The pipeline include two modules, **Quality Control module** and **Transcriptome Quantification module**. **Quality Control Module** generates a set of post alignment quality control metrics. The **transcriptome Quantification Module** estimates the transcriptome expression level from aligned bam/sam files. The inputs of pipeline include a paired-end fastq files(fastq.gz) and pre-built reference bundle. Here is an example of input [json](https://github.com/HumanCellAtlas/skylab/blob/master/smartseq2_single_sample/ss2_single_sample_example.json). The pipeline running script is [here](https://github.com/HumanCellAtlas/skylab/blob/master/smartseq2_single_sample/ss2_single_sample.wdl)

[[images/pipelines/pipeline_two_tracks.png]]
View the full size figure of this pipeline [schematics](https://raw.githubusercontent.com/wiki/HumanCellAtlas/skylab/images/pipelines/pipeline_two_tracks.png)

## SmartSeq2 scRNASeq QC
In this section,we will go through the details of each steps in this QC module. The QC workflow wdl file is available at [Github](https://github.com/HumanCellAtlas/skylab/blob/master/smartseq2_single_sample/pipelines/hisat2_QC_pipeline.wdl) 

### Reference Genomes and Annotation
We obtain **Genome sequence primary assembly(GRCh38)**  and **Comprehensive gene annotation**  from [Gencode](https://www.gencodegenes.org/releases/current.html). The version of Gencode annotation used in workflow is `v27`.

### Build Reference Index
#### Create HISAT2 Index
HISAT2 can incorporate exons,splice sites and SNP sites  into the index file for alignment. HISAT2 also provide a set of python scripts to build index with Ensembl and RefSeq annotations. We modify this [script](https://github.com/HumanCellAtlas/skylab/blob/master/docker/hisat2/make_grch38_snp_tran_gencode.sh) to incorporate with Gencode annotation. The workflow to build reference index is in this [wdl](https://github.com/HumanCellAtlas/skylab/blob/master/pipelines/accessories/build_hisat2_reference/BuilHISAT2Referencebundle.wdl)
```bash
make_grch38_snp_tran_gencode.sh ${gtf_version} ${dbsnp_version} 
mkdir ${ref_name}
cp *.ht2 ${ref_name}
tar -zcvf "${ref_name}.tar.gz" "${ref_name}"
```
To learn more about how the HISAT2 indexing strategy is distinct from other next gen aligners refer to the [HISAT publication](https://www.ncbi.nlm.nih.gov/pubmed/25751142).

#### Create RSEM Index
RSEM provides a program to extracts/pre-processes the reference sequences then build index. The workflow of building RSEM index is available at [Github](https://github.com/HumanCellAtlas/skylab/blob/master/pipelines/accessories/build_rsem_reference/BuildRsemReferenceBundle.wdl)
```bash
 mkdir rsem
 rsem-prepare-reference --gtf ${gtf_file} --bowtie ${ref_fasta} rsem/rsem_trans_index
 tar -cvf ${ref_name}.tar rsem/
```
To learn more abort how to RSEM build index refer to the [RSEM website](http://deweylab.biostat.wisc.edu/rsem/rsem-prepare-reference.html#description)
**Note** A transcriptome refernce fasta file is included in RSEM index bundle. This file will be used to create  HISAT2 transcriptome index.
#### Create HISAT2 Transcriptome Index
To build trancriptome index for HISAT2, we can simply run the following command
```bash
 hisat2-build -p 8 rsem/rsem_trans_index.idx.fa  output_name
```
The workflow to build the transcriptome index for HISAT2 is available [here](https://github.com/HumanCellAtlas/skylab/blob/master/pipelines/accessories/build_hisat2_reference/BuilHISAT2forRSEM.wdl)

### Aligner and Alignment
HISAT2 uses a graph-based alignment and has succeeded HISAT,Tophat2 and Bowtie2. The output of HISAT2 alignment workflow will be a bam file.

#### HISAT2 Alignment
HISAT2 can perform alignments to the genome and transcriptome. In our pipeline, we use the following command line to execute HISAT2 alignment.
```bash
 hisat2 -t \
      -x ${ref_name}/${ref_name} \
      -1 ${fq1} \
      -2 ${fq2} \
      --rg-id=${sample_name} --rg SM:${sample_name} --rg LB:${sample_name} \
      --rg PL:ILLUMINA --rg PU:${sample_name} \
      --new-summary --summary-file ${output_name}.log \
      --met-file ${output_name}.hisat2.met.txt --met 5 \
      --seed 12345 \
      -k 10 \
      --secondary \
      -p 4 -S ${output_name}.sam 
```
Details of options specified below:
 * `-p 4` tells HISAT2 to use eight CPUs for bowtie alignments.
 * `--rg-id ${sample_name}` specifies a read group ID that is a unique identifier.
 * `--rg SM:${sample_name}` specifies a read group sample name. This together with rg-id will allow you to determine which reads came from which sample in the merged bam later on.
 * `--rg LB:${sample_name}` specifies a read group library name. This together with rg-id will allow you to determine which reads came from which library in the merged bam later on.
 * `--rg PL:ILLUMINA` specifies a read group sequencing platform.
 * `--rg PU:$PLATFORM_UNIT`  specifies a read group sequencing platform unit. Typically this consists of FLOWCELL-BARCODE.LANE
 * `-x ${ref_name}/${ref_name}` The HISAT2 index filename prefix (minus the trailing .X.ht2) built earlier including splice sites and exons.
 * `-1 ${fq1}` The read 1 FASTQ file, optionally gzip(.gz) or bzip2(.bz2) compressed.
 * `-2 ${fr2}` The read 2 FASTQ file, optionally gzip(.gz) or bzip2(.bz2) compressed.
 * `-S ${output_name}.sam` The output SAM format text file of alignments. 
 * `--seed 12345` To fix a pseudo-random seed number in order to output `deterministic` alignment.
 * `-k 10` To output up to 10 secondary alignemnts. Default value is `10`
 * `--secondary` Allow to output secondary alignments. Default `On`
 * `--new-summary` To output HISAT2 alignment summary into a log file with machine friendly format
 * `--met-file ${output_name}.hisat2.met.txt --met 5` Write metric file.

**Note** In our pipeline, we treat each input as single library.
HISAT2 only output alignments to a SAM file. We need to convert SAM to BAM by using Samtools and sort by alignment position.
```bash
samtools sort -@ 4 -O bam -o "${output_name}.bam" "${output_name}.sam" 
```
#### HISAT2 Alignment Summary
HISAT2 generates a summary of the alignments printed to the terminal or a log file. The example is shown as following.
```bash
HISAT2 summary stats:
	Total pairs: 708464
		Aligned concordantly or discordantly 0 time: 143976 (20.32%)
		Aligned concordantly 1 time: 476798 (67.30%)
		Aligned concordantly >1 times: 85899 (12.12%)
		Aligned discordantly 1 time: 1791 (0.25%)
	Total unpaired reads: 287952
		Aligned 0 time: 182477 (63.37%)
		Aligned 1 time: 67717 (23.52%)
		Aligned >1 times: 37758 (13.11%)
	Overall alignment rate: 87.12%
```
**Note** `Total unpaired reads: 287952` is doubled of `Aligned concordantly or discordantly 0 time: 143976`. In HISAT2, the `concordantly` of paired-end alignment means two reads from a pair must be mapped and within proper distance. All the other cases are counted as `discordantly`
### Picard Post Alignment QC
**[Backgroup]** **Picard** is a set of command line tools (in Java) for manipulating high-throughput sequencing data and also can be used to generate QC reports for RNA-seq.  
Here is a list of QC metrics generated by Picard which are collected in our pipeline.
 * [CollectAlignmentSummaryMetrics](http://broadinstitute.github.io/picard/command-line-overview.html#CollectAlignmentSummaryMetrics)
 * [CollectRnaSeqMetrics](http://broadinstitute.github.io/picard/command-line-overview.html#CollectRnaSeqMetrics)
 * [MarkDuplicates](http://broadinstitute.github.io/picard/command-line-overview.html#MarkDuplicatesWithMateCigar)
 * [CollectInsertSizeMetrics](http://broadinstitute.github.io/picard/command-line-overview.html#CollectInsertSizeMetrics)
 * [CollectGcBiasMetrics](http://broadinstitute.github.io/picard/command-line-overview.html#CollectGcBiasMetrics) 
 * [CollectBaseDistributionByCycle](http://broadinstitute.github.io/picard/command-line-overview.html#CollectBaseDistributionByCycle) 
 * [QualityScoreDistribution](http://broadinstitute.github.io/picard/command-line-overview.html#QualityScoreDistribution) 
 * [MeanQualityByCycle](http://broadinstitute.github.io/picard/command-line-overview.html#MeanQualityByCycle) 
 * [CollectSequencingArtifactMetrics](http://broadinstitute.github.io/picard/command-line-overview.html#CollectSequencingArtifactMetrics) 
 * [CollectQualityYieldMetrics](http://broadinstitute.github.io/picard/command-line-overview.html#CollectQualityYieldMetrics) 

Files needed to run Picard.
 *  Aligned or un-aligned bam files.
Additional files are required for specific metrics.
 *  A reference fasta file.
 *  Ribosomal interval file.
 *  genePred's `refFlat` file. 

#### GTF to gene's RefFlat file
Convert gene annotations from Gencode GTF to refFlat format:
```bash
gtfToGenePred -genePredExt -geneNameAsName2 genes.gtf refFlat.tmp.txt
paste <(cut -f 12 refFlat.tmp.txt) <(cut -f 1-10 refFlat.tmp.txt) > refFlat.txt
rm refFlat.tmp.txt
```
gtfToGenePred obtained from http://hgdownload.cse.ucsc.edu/admin/exe/
#### GTF to Ribosomal Interval List
Convert gene annotation from Gencode GTF to `Interval_list` format:
```bash
samtools view -H $aligned_bam > $chrom_sizes
genes='gencode.v27.gtf'
rRNA='rRNA.interval_list'
# Sequence names and lengths. (Must be tab-delimited.): only output SQ tag
perl -lane 'print "\@SQ\tSN:$F[0]\tLN:$F[1]\tAS:hg19"' $chrom_sizes | \
    grep -v _ \
>> $rRNA
# Intervals for rRNA transcripts.
grep 'gene_type "rRNA"' $genes | \
    awk '$3 == "transcript"' | \
    cut -f1,4,5,7,9 | \
    perl -lane '
        /transcript_id "([^"]+)"/ or die "no transcript_id on $.";
        print join "\t", (@F[0,1,2,3], $1)
    ' | \
    sort -k1V -k2n -k3n \
>> $rRNA
```
## SmartSeq2 scRNASeq Quantification
Use RSEM to generate expression estimates from the SAM/BAM files generated by HISAT2 transcriptome alignment. The **quantification** workflow is available [here](https://github.com/HumanCellAtlas/skylab/blob/master/smartseq2_single_sample/pipelines/hisat2_rsem_pipeline.wdl)
### Transcriptome Alignment
Perform alignments with HISAT2 to transcriptome.
```bash
hisat2 -t \
      -x ${ref_name}/${ref_name} \
      -1 ${fq1} \
      -2 ${fq2} \
      --rg-id=${sample_name} --rg SM:${sample_name} --rg LB:${sample_name} \
      --rg PL:ILLUMINA --rg PU:${sample_name} \
      --new-summary --summary-file ${output_name}.log \
      --met-file ${output_name}.hisat2.met.txt --met 5 \
      -k 10 \
      --mp 1,1 \
      --np 1 \
      --score-min L,0,-0.1 \
      --secondary \
      --no-mixed \
      --no-softclip \
      --no-discordant \
      --rdg 99999999,99999999 \
      --rfg 99999999,99999999 \
      --no-spliced-alignment \
      --seed 12345 \
      -p 4 -S ${output_name}.sam 
```
The specific parameters for transcriptome alignments are:

 * `-x ${ref_name}/${ref_name}` this is transcriptome index files which is built from RSEM extracted `transcript.fa`.
 * `--mp 1,1` reduce mis-matching panel to 1 for all regardless how many of mis-matching there are.
 * `np 1` reduce `N` bases panel to 1 as well.
 * `--score-min L,0,-0.1` initial the mapping score.
 * `--no-mixed` and `--no-discordant` no partial alignment allow and only output properly aligned paired-end reads.
 * ` --no-softclip` no soft clip alignment allowed.
 * ` --rdg 99999999,99999999` and `--rfg 99999999,99999999` Add gap alignment panel to be infinity.
 * `--no-spliced-alignment` No splicing alignment allowed.
 
Then apply Samtools to convert from SAM to BAM format. 

```bash
    samtools view -bS  "${output_name}.sam" > "${output_name}.bam"
```
**Note** No sorting required if the bam file is a input of RSEM. 

### RSEM Quantification
The quantification of genes and transcripts is done with the [RSEM](https://deweylab.github.io/RSEM/rsem-calculate-expression.html) program. The program `rsem-calculate-expression` in RSEM package is used to estimate gene/isoform expression levels. The output can be `expected_counts`, `TPM` and `FPKM`. The command line to run this program is as following:

```bash
rsem-calculate-expression \
      --bam \
      --paired-end \
       -p 4 \
      --time --seed 555 \
      --calc-pme \
      --single-cell-prior \
      ${trans_aligned_bam} \
      rsem/rsem_trans_index  \
      "${rsem_out}" 
```
Details of options specified below:
 * `-p 4` multiple thread mode, use 4 core. 
 * `--bam` and `--paired-end` Input is aligned paired-end bam file then no alignment will be done by RSEM.
 * `--time` report running time
 * `--sed 555` fix random seed to produce deterministic results.
 * `--calc-pme` and `--single-cell-prior` Beside the MLE estimation, RSEM also produce **prior-mean-estimation** with **single-cell-prior**. 

**Note** The `-calc-pme` and `--single-cell-prior` has not been thoroughly investigated with single cell data yet so the `pme` estimation should be used with care. 
The main output of `rsem-calculate-expression` is the `rsem.gene.results` and `rsem.isoform.results` which include `expected_count`,`TPM` and `FPKM`

## Environment
Our pipeline has been designed and tested in [Google Cloud](https://cloud.google.com/). The applications and software packages required by this pipeline have been pre-built into docker images and are available at [Quay Docker Registry](https://quay.io/repository/). Here is a list of docker images and application required by this pipeline. 

 * [Picard tools](https://quay.io/repository/humancellatlas/secondary-analysis-picard) 
 * [HISAT2](https://quay.io/repository/humancellatlas/secondary-analysis-hisat2)	
 * [RSEM docker](https://quay.io/repository/humancellatlas/secondary-analysis-rsem)
 * [Python3](https://quay.io/repository/humancellatlas/secondary-analysis-python3-scientific)
 
## QC Reports
Here is QC reports [example](./SmartSeq2-Pipeline-Report.html)
