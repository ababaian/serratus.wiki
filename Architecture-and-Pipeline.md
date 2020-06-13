### Architecture
![serratus-overview](img/serratus_overview.png)

In February 2020, AWS mirrored the NCBI Short Read Archive (SRA) onto their S3 servers as an [Open Data-set](https://registry.opendata.aws/ncbi-sra/) which allows for an unprecedented rate of access to the petabytes of raw data.

To perform the ultra-high throughput CoV search, AWS cloud computing was employed to create a 22,500 vCPU HPC cluster (1460 x R5.xlarge, 4120 x C5.xlarge, and 90 x C5.large EC2 instances). Using this hyper-parallelized architecture we could bypass conventional networking and disk IO limitations that would limit a conventional cluster and get our scientific results faster.

The Serratus architecture is cost-optimized for big data analysis, achieving a maximum alignment throughput of 250,000 sequencing libraries per day, at a cost of only $0.01 per library.

The workhorse for `serratus` is currently the `C5.large` EC2 instance on AWS. Each node has 2 vCPU and 4 GB of memory. Every instance is a blank EC2 running `amazon linux 2` with `docker`. Workflow is encapsulated in a `container`. This allows for rapid and cheap scaling of the cluster.

## Bioinformatics pipeline

![serratus-pipeline](img/serratus_pipeline.png)

To detect known and most importantly, diverged coronaviruses, we opted to use the `bowtie2` aligner. Each SRA accession is downloaded, decompressed in to a 1 million read "fastq block" which can be distributed across the alignment cluster. With this method we can detect CoV with ~80% sequence identity to a known CoV sequence.

The currently implemented reference sequence is `cov3ma` (cov + flom + arm) which includes;
- `CovRef` : 65 RefSeq CoV genomes
- `cov3`    : ~10,101 genbank CoV sequences clustered at 99% identity
- `flom2`  : All RefSeq "representive" viral genomes from vertebrates and humans
- `arm1`   : The [CARD](https://card.mcmaster.ca/) Antimicrobial Resistance Gene set, clustered at 95% identity
