# Summarizer

There are four required positional arguments:

`serratus_summarizer_flom.py InputSamFileName MetaTsvFilename SummaryFileName OutputSamFileName`

There is one tsv file with metadata, one line per accession with fields:

1. accession
2. length
3. name
4. family

`MK581208.1      28074   Infectious bronchitis virus     Coronaviridae`

Example for pipe:

`serratus_summarizer_flom.py /dev/stdin ~/flom1.sumzer.tsv DRR123456.summary /dev/stdout`

# Utilities: NCBI EDirect

[NCBI EDirect](https://www.ncbi.nlm.nih.gov/books/NBK179288/) is a very convenient command-line interface to the NCBI Entrez web services. It allows you to quickly prototype bioinformatic data flows from NCBI without having to use a web browser, nor open a text editor and write code in BioPython, for example.
You can install it from a tar-ball (see link above, and Makefile install example below), or use the `ncbi-entrez-direct` Ubuntu package.

## Working code examples

Installing EDirect from a tar-ball, and using it to fetch proteomes from a list of nucleotide accessions:
`https://github.com/ababaian/serratus/blob/taltman-dev/notebook/200518_ta_tblastx-reads.make`

Working examples of the high-level examples that follow:
`https://github.com/ababaian/serratus/blob/taltman-dev/notebook/200520_ta-edirect-hacks.make`

## Example #1: Fetching all GenBank records from a list of NCBI Nucleotide Database accessions

`cat accessions.txt | epost -db nuccore | efetch -format gb > my-seqs.gb`

## Example #2: Fetching the taxonomic lineage and related metadata from a list of NCBI Nucleotide Database accessions

`cat accessions.txt | epost -db nuccore | elink -target taxonomy | efetch -mode xml`