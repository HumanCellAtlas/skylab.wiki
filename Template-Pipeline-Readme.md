# Pipeline Name and Version
This pipeline performs the following tasks:
- Step 1 (using X program)
- Step 2 (using X program)

## Download
Use git clone `git clone git@github.com:HumanCellAtlas/skylab.git`

_Link to public methods repositories with this WDL_

# Requirements
## Dockers
_List dockers with location. Use versioned dockers and specify version_
- eg: STAR v2_5_3a docker: `humancellatlas/star_dev:v1`

## Genome Reference
_Write down what is needed in the reference bundle for this pipeline, and a link to the WDL that reliably recreates it. Including which versions are used._

_List out inputs below_
- refFlat
- genome fasta
- interval list of rRNA

# Example Input Data
_Give information on the example test data in the input json example. Include:_
- Where it came from (link to wdl to produce it)
- What it is
- How large it is
- Expected run time in this pipeline

# Output Description
_List of outputs from WDL and what they are_
- `Aligned.sortedByCoord.out.bam` aligned output bam from STAR sorted by coordinate
- `sample.alignment_summary_metrics` quality metrics from[Picard CollectAlignmentSummaryMetrics](https://broadinstitute.github.io/picard/picard-metric-definitions.html#AlignmentSummaryMetrics)

# Limitations
_List any known limitations of this pipeline_
