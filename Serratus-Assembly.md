# Introduction

# Components

## Read QC

## Pipelines

## Output Format

It is important that we try to harmonize the output format from various assembly pipelines, so that we can better compare their outputs, and make it easier to develop downstream components. Below please find a proposed set of requirements:

* FASTA formatted assembly
* BAM file of reads that assembled, against the assembly itself
* CSV file with the following columns: contig ID, coverage, quality score (TBD)

## Validation

