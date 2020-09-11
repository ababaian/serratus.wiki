# Serratus Explorer

## Overview

`Serratus Explorer` (http://serratus.io/explorer) is the graphical front-end for accessing and exploring the data generted by the `Serratus` project. For programmatic access it is recommended you use the [Tantaltus R package interface](https://github.com/serratus-bio/tantalus). The explorer is designed to learn how the data is organized, and quickly validate findings based on systematic analysis.

Current data version: `v20200821` contains alignments for 3.8 million sequencing libraries from the SRA aligned against a pangenome of Coronavirus sequences and RefSeq vertebrate viruses.

See also: [SRA Queries for searched datasets](), [cov3 reference pangenome](Constructing-Covref-mapping-reference), ["summary data"](.summary-Reports)

## Navigation

![Explorer Splash](img/0_splash.png)

Data can be explored by three main "keys";

### `Family` Level

<details>
  <summary>**Objective**: Returns all "pangenome" entries belonging to nominal viral family across all SRA queries.</summary>
  
This search can be sub-set to return matches of varying nucleotide identity to reference sequences and based on score function. In brief, the score function is proportional to how many 'bins' of the pan-genome contain aligned reads. 

![Sub-setting data by Score and Identity](img/1_fam_flavi.gif)

Click "View Matches" and the SRA Runs containing a pangenome match to your query will be displayed 20 at a time. For "Identity = 80-95" and "Score = 80-100", there are 80 pages (~80 x 20 matching SRA runs).

![Pangenome matches](img/2_fam_flavi_return.png)

The SRA Run accession and link to the viral report is given.

The Coverage Heatmap is shown for the nominal viral pangenome. Currently this is represented as a coarse 'relative read distribution'.

The Pangnome Score, Average Read Identity, and Number of Aligned Reads for each SRA Run is provided on the right. Navigating these pages, especially at lower-identity ranges is a great way to uncover sequence biodiveristy.

See Also: ["SRR4255944" Case Study](#case-study-SRR4255944)
</details>

### `GenBank` Level

<details>
  <summary>**Objective**: Return all SRA Runs containing reads mapped to a specific viral sequence included in the `cov3ma` pangenome.</summary>
  
When you're seeking high-confidence matches (Score 80-100) this is a good way to identify relevant libraries.

A caveat with lower-confidence matches is that reads from another virus with sequence similarity can be 'mismapped' to the target sequence. For example, searching for `NC_005148.1` Porcine Circovirus 2, returns SRA run "SRR9695950" with 118 reads at 88.8% identity. The Circoviridae pangenome for this library contains 50,839 mapped reads, primarily mapping to `NC_001792.2` Porcine Circovirus 1. This type of "leaky alignment" is at times difficult to distinguish from novel viruses.

![Leaky alignments PCV1 and PCV2](img/3_circo_alignment_leaks.png)

</details>

### `SRA Run Accession` Level

<details>
  <summary>**Objective**: Return the complete viral summary report for a single SRA Run.</summary>

Both `Family` and `GenBank` searches ultimately link to individual SRA Run viral reports. This provides the richest data to infer on-target / off-target matches and an interface to view alignments directly for rapid 'validation'.

</details>


<details>
  <summary>### Case Study SRR4255944</summary>

![Kenyan Virome](img/4_kenya_virome.png)

[Link to SRR4255944](https://serratus.io/explorer?run=SRR4255944)

It should be immediatly clear this samples contains, with high confidence, a Parvovirus and a Flavivirus. With moderate confidence there is an Anellovirus.

Note that for these three viral pangenomes there many reads (438, 463, and 595) spread across several 'bins' as shown in the heatmap, an indicator for a real hit.

In contrast there are 7 reads matching a Genomovirius, all in a single bin which is more likely to be a spurious match.

#### Flavivirus: Hepatitis G

Clicking on the "Coverage Heatmap" expands to show the top 'sequences' in this pangenome with aligned reads. Here it is `NC_001710.1` Hepatitis G virus, and `NC_001474.2` Dengue virus 2.

Further expanding Hepatitis G shows there are 364 reads at an average nucleotide identity of 89.5%. A critical note here is that the nucleotide identity corresponds only to the 'mapped' portion of the reads which can be 'soft clipped'. Also nucleotide reads are most likely to map to 'conserved' regions of the genomes such as polymerases and thus over-estimate true genome-wide nucleotide identity.

To validate if this is infact a hepatitis G virus, click "View Alignment" to open a `JBrowse` session for this SRA/Virus.

[View Alignment Link](https://serratus.io/jbrowse?bam=SRR4255944&loc=NC_001710.1)

![JBrowse View 1](img/5a_kenya_hepg_align1.png)

Exploring the aligned reads it's clear there are quite a few variations present at the nucleotide level, and the coverage is uneven, this is expected for sequences 'diverged' from the RefSeq reference.

Clicking on a read will open "read details"

![JBrowse View 2](img/5a_kenya_hepg_align2.png)

To confirm this is 'true positive' and not a 'false positive' spurious match, copy the read sequence and perform both a `blastn` and `blastx` search of the read.

**blastn**

![blastn](img/5b_kenya_hepg_blastn.png)

**blastx**

![blastx](img/5c_kenya_hepg_blastx.png)

</details>

