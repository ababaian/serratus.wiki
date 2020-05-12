# Serratus Data
Serratus data is immediatly available for analysis and downstream processing. We have organized the data into a public facing AWS S3 bucket. 

**Serratus Bucket(`~`)**: `s3://serratus-public/`

All data files are stored on our AWS S3 bucket. To access:

1) Using `aws-cli` : `aws s3 cp s3://serratus-public/<file_path> ./`

2) Using `wget` : `https://serratus-public.s3-us-east-1.amazonaws.com/<file_path> ./`

To browse directory: `aws s3 ls s3://serratus-public/`

### `~/notebook` : Experiment associated data
For each electronic lab notebook entry, data associated with that run can be stored in this directory. Each folder is a date (`YYMMDD`) corresponding to the date of the notebook file. For example

The data for the experiment (`serratus/notebook/200411_CoV_Divergence_Simulations.ipynb`](https://github.com/ababaian/serratus/blob/master/notebook/) is found in `s3://serratus-public/notebook/200411/`.


### `~/out` : Serratus alignment output
Currently output from ~50 librarires using standard alignment
- `~/out/bam` : Aligned output file + index, SRA accession named
- `~/out/flagstat` : Flagstat files for bam files

### `~/seq` : Coronavirus pan-genomes
Reference genome sets and their associated index files.

- `~/seq/cov0`  : All CoV sequences from NCBI
	- NCBI search: `"(Coronaviridae) AND "viruses"[porgn:txid10239]"`
	- Date Accessed: 2020/03/30
	- Results: 33296

- `~/seq/cov1r`  : Initial pan-coronavirus genome
	- Based off of `cov0` with non-CoV accessions removed and polyA[10+] masked
	- See: `~/serratus/notebook/200408_cov1_pangenome.ipynb` for make commands
	- Date: 2020/04/08
	- `cov01r` contains reverse non-compliment control sequences

- `~/seq/cov2r`  : Refined pan-coronavirus genome
	- Based off of `cov0`
	- Removed poly-nt tracts of 10+
	- Blacklisted 6 non-CoV accessions
	- Pruned 
	- See: `~/serratus/notebook/200420_cov2_pangenome.ipynb` notebook for commands
	- Date: 2020/04/20
	- `cov2.fa`  : Masked pan-genome 
	- `cov2r.fa` : Masked pan-genome with reverse non-compliment controls

- `~/seq/hgr1`  : Human rDNA testing sequence
	- From [this publication](https://www.biorxiv.org/content/10.1101/118760v2)


### `~/sra` : SraRunInfo Tables (.csv.gz)
SRA Accession and Run Information master tables. Accessed via SRA website and the following basic filter:

```
"type_rnaseq"[Filter] AND cluster_public[prop] AND "platform illumina"[Properties] AND "cloud s3"[Properties] NOT "scRNA"[All Fields] AND <SUBFILTER>
```

- **Test Data Set**
	- Mammals and CoV+ swabs for testing pipeline
	- SARS-CoV-2: `PRJNA616446`
	- Felis catus: `PRJNA432069`
	- Homo sapiens (HCT116): `PRJEB29794`
	- Macaca fascicularis: `PRJNA553361`
	- Mus musculus: `PRJNA553361`
	- Date Accessed: 2020/04/07
	- Results: 49 libraries

- **Non-Human, Non-Mouse Mammals**
	- `BASE AND "Mammalia"[Organism] NOT "Homo sapiens"[Organism]) NOT "Mus musculus"[orgn]`
	- Date Accessed: 2020/03/28
	- Results: 66926, 0.15 PB

- **Human**
	- `BASE AND "Homo sapiens"[Organism]`
	- Date Accessed: 2020/03/05
	- Results: 520257, 4.75 PB

- **Mouse**
	- `BASE AND "Mus musculus"[orgn]`
	- Results: 539233
	- Not accessed

- **Vertebrates, Non-mammal**
	- `BASE NOT "Mammalia"[Organism] NOT "Homo sapiens"[Organism] NOT "Mus musculus"[orgn]`
	- Date Accessed: 2020/03/29
	- Results: 74532, 0.115 PB

- **Invertebrates**
	- `BASE NOT "Vertebrata"[Organism]`
	- Date Accessed: 2020/03/30
	- Results: 403639, 0.7 PB

- **HCT116 RNAseq**
	- For testing; ca. 1000 entries of human HCT116 cell line

- **CoV Positive Control (known CoV)**
	- `"platform illumina"[Properties] OR "platform bgiseq"[Properties]  AND txid694002[Organism:exp]`
	- Date Accessed: 2020/04/27
	- Results: 862 samples

### `~/test-data` : example data for development

**Sequence Files**
- `../bam/` : aligned bam files for breaking into blocks
- `../bam-block` : bam file output of fq-blocks requiring merging
- `../fq/`  : sequencing reads of various length
- `../fq-block` : fq files broken into 'blocks'
- `../out` : Example output data of re-aligned reads

### `~/var/` : Assorted nuts and bolts