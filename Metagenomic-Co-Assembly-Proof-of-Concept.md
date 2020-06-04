By Tomer Altman, Connor Morgan-Lang, and Ryan McLaughlin

# Abstract

We set out to demonstrate that when you co-assemble read sets from many samples from a common source, you can recover more complete genomes, and genomes of rare members of the community. To this end, we fetched all 50 runs of [`PRJNA602689`](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA602689), which contains runs `SRR10951656` and `SRR10951660`; the "low coverage Infectious Bronchitis Virus in Sus scrofa" study. So while we did not perform assembly for all of the benchmark datasets, we zeroed in on a particular use case to see if we could recover additional viral contigs. Below we present our approach, our findings, and instructions on fetching the data resources.

# Methods

We trimmed reads using XXXX. For performing the co-assembly we used MegaHIT version XXXX. We used MetaBat2 to perform binning of the contigs. We ran CheckV on all bins to check for presence and quality of recovered viral contigs. We ran NCBI Blast in `blastn mode` against a local copy of the NT database, restricting the search to only viral entries, to annotate the contigs.

The entire workflow except for the Blast annotation was performed at a UBC computing grid, on a machine with XXXX cores and approximately XXXX GB RAM. 

# Results

## Pipeline Performance

The combined read pairs numbered XXXX, and took up XXXX GB on disk. It took XXXX minutes to run the co-assembly, with an approximate RAM utilization of XXXX. The binning took XXXX minutes. Running CheckV on all of the bins took XXXX minutes.

## Viral Findings

### Infectious Bronchitis Virus

We recovered a bin of IBV with 27,753 bp across three contigs of length 15,999, 8,971, 2,783, respectively. While the right target size for a coronavirus, CheckV declared the largest contig of medium-quality, and the other contigs of low quality.

### 




# Data Files
