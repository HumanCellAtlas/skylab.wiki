# Informatics full length scRNA-Seq Processing Pipeline
say something...
## Menu
* [**scRNASeq Pipeline Overview**](#scrnaseq-pipeline-overview)
	* [Pipeline Schematics](#pipeline-schematics)
* [**SmartSeq2 scRNASeq Pipeline**](#SS2_scRNASeq_pipeline)
  * [Reference Genomes And Indexing](#reference-genomes-and-indexing)
  * [Aligner and Alignment](#aligner-and-alignment)
  * [Post Alignment QC](#post-alignment-qc)
  * [Transcriptome Quantification](#transcriptome-quantification)
	* [Output of Pipline](#output-of-pipeline)
* [**Cloud Computing**](#cloud-computing)
	* [Docker Images](#docker-images)
	* [Timinga and Costs](#timing-and-costs)

## scRNASeq Pipeline Overview

The full length scRNASeq pipeline is designed as part of HCA seriers. The full pipeline package is freely available on [Github](https://github.com/HumanCellAtlas/skylab) and can be run on [crowmell](https://github.com/broadinstitute/cromwell) environments.
The current pipeline is originally designed for sequencing constructed by [SmartSeq2 protocol](https://www.nature.com/articles/nprot.2014.006) and can work with paired-ended, and strand-specific or non-strand specific scRNA-seq.
### Pipeline Schematic
View figures
The pipeline workflow include two modules, **Quality Control module** and **Transcriptome Quantification module**. **Quality Control Module** generates a set of post alignment quality control metrics. The **transcriptome Quantification Module** estimates the transcriptome expression level from aligned bam/sam files. The inputs of pipeline include a paired-end fastq files(fastq.gz) and pre-built reference bundle. 

## SmartSeq2 scRNASeq Pipeline
In this section,we will go through the details of each steps in pipeline. 
### Reference Genomes and Annotation
We obtain **Genome sequence primary assembly(GRCh38)**  and **Comprehensive gene annotation**  from [Gencode](https://www.gencodegenes.org/releases/current.html). The version of Gencode annotation used in workflow is `v27`.
### Build Reference Indexing
#### Create HISAT2 Indexing
HISAT2 can incorporate exons,splice sites and SNP sites  into the index file for alignment. HISAT2 also provide a set of python scripts to build index with Ensembl and RefSeq annotations. We modify this [script](https://github.com/HumanCellAtlas/skylab/blob/master/docker/hisat2/make_grch38_snp_tran_gencode.sh) to incorporate with Gencode annotation. The workflow to build reference index is in this [wdl](https://github.com/HumanCellAtlas/skylab/blob/master/pipelines/accessories/build_hisat2_reference/BuilHISAT2Referencebundle.wdl)
```bash
make_grch38_snp_tran_gencode.sh ${gtf_version} ${dbsnp_version} 
mkdir ${ref_name}
cp *.ht2 ${ref_name}
tar -zcvf "${ref_name}.tar.gz" "${ref_name}"
```
To learn more about how the HISAT2 indexing strategy is distinct from other next gen aligners refer to the [HISAT publication](https://www.ncbi.nlm.nih.gov/pubmed/25751142).

#### Create RSEM Index
RSEM provides a program to extracts/preprocesses the reference sequences then build index. The workflow of building RSEM index is available at [Github](https://github.com/HumanCellAtlas/skylab/blob/master/pipelines/accessories/build_rsem_reference/BuildRsemReferenceBundle.wdl)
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
The workflow to buid transcriptome index for HISAT2 is available [here](https://github.com/HumanCellAtlas/skylab/blob/master/pipelines/accessories/build_hisat2_reference/BuilHISAT2forRSEM.wdl)

### Aligner and Alignment
HISAT2 uses a graph-based alignment and has succeeded HISAT and TOPHAT2. The output of HISAT2 alignment workfflow will be a bam file.

#### HISAT2 alignment
HISAT2 can perform alignments to the genome and transcriptome. In our pipeline, we use the following command line to execute HISAT2 alignment.
```bash

``` 
### Post Alignment QC
### Transcriptome Quantification
### Output of Pipeline


## Cloud Computing



