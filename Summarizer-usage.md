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
