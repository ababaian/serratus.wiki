# Introduction

# Components

## Read QC

## Pipelines

### List of Assemblers to Consider

Please list each assembler, a link to it's project page or publication, and some brief pros and cons:


## Output Format

It is important that we try to harmonize the output format from various assembly pipelines, so that we can better compare their outputs, and make it easier to develop downstream components. Below please find a proposed set of requirements:

* FASTA formatted assembly
* BAM file of reads that assembled, against the assembly itself
* CSV file with the following columns: contig ID, coverage, quality score (TBD)

## Validation

### Candidate Samples for Discovery and Pipeline development

In this section of the Serratus Assembly wiki, please list samples that have been identified as likely containing coronavirus-related sequence, or samples that might serve as verified non-coronavirus sequences. Briefly mention what it is and why it would be useful to have it assembled ASAP:

* SRR1234, Brief description, [High/low] priority
* SRR1235, Brief description 2, [High/low] priority
...
