# Serratus SRA Seach Queries

These are the SRA search queries used to generate the `sraRunInfo.csv` files which have been completed. This is a de-facto manifest of the search space. 

```
s3://lovelywater/sra/
├ hu_SraRunInfo.csv.gz      # human (pulic)
├ hu_meta_SraRunInfo.csv.gz # human meta-genomic (public)
├ mu_SraRunInfo.csv.gz      # mouse
├ mamm_SraRunInfo.csv.gz    # mammalian
├ vert_SraRunInfo.csv.gz    # vertebrate
├ inv_SraRunInfo.csv.gz     # invertebrate
├ viro_SraRunInfo.csv.gz    # virome
├ meta_SraRunInfo.csv.gz    # metagenomes
└ sra.md5                   # md5sum for SraRunInfo.csv files 
```

### Human (non-controlled/dbGAP data)

- File: `hu_SraRunInfo.csv`

Search Term:
```
"txid9606"[Organism:exp] AND ("type_rnaseq"[Filter]) AND cluster_public[prop] AND "platform illumina"[Properties]
```
SRA Accessed: `2020/05/30`

Results: `672656`

**AND** 

- File: `hu_meta_SraRunInfo.csv`

Search Term: 
```
"txid9606"[Organism:exp] AND ("metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND cluster_public[prop] AND "platform illumina"[Properties]
```
SRA Accessed: `2020/05/30`

Results: `36103` 


### Mouse

- File: `mu_SraRunInfo.csv`

Search Term:
```
("Mus musculus"[orgn]) AND ("type_rnaseq"[Filter] OR "metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND "platform illumina"[Properties]
```

SRA Accessed: `2020/06/06` 

Results: `890746`

### Mammalian

- File: `mamm_SraRunInfo.csv`

Search Term:
```
("Mammalia"[Organism] NOT "Homo sapiens"[Organism] NOT "Mus musculus"[orgn]) AND ("type_rnaseq"[Filter] OR "metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND "platform illumina"[Properties]
```
SRA Accessed: `2020/06/06`

Results: `100798`

### Vertebrate

- File: `vert_SraRunInfo.csv`

Search Term: 
```
("Vertebrata"[Organism] NOT "Mammalia"[Organism] NOT "Homo sapiens"[Organism] NOT "Mus musculus"[orgn]) AND ("type_rnaseq"[Filter] OR "metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND cluster_public[prop] AND "platform illumina"[Properties]
```

SRA Accessed: `2020/05/25`

Results: `94908`

### Invertebrate

- File: `inv_SraRunInfo.csv`

Search Term: 
```
("type_rnaseq"[Filter] OR "metagenomic"[Filter] OR "metatranscriptomic"[Filter])  NOT "Vertebrata"[Organism] AND cluster_public[prop] AND "platform illumina"[Properties]
```

SRA Accessed: `2020/06/12`

Results: `2193740`

### Bat (update + wgs)

- File: `bat_SraRunInfo.csv`

Search Term: 
```
txid9397[Organism:exp] AND "platform illumina"[Properties]
```

SRA Accessed: `2020/06/20`

Results: `2823`

### Virome

- File: `viro_SraRunInfo.csv`

Search Term: 
```
"virome" OR "viral metagenome" OR "viral metagenomics" AND cluster_public[prop]
```

SRA Accessed: `2020/06/12`

Results: `22251`

### Metagenomes

- File: `meta_SraRunInfo.csv`

Search Term: 
```
txid256318[Organism:noexp]
```

SRA Accessed: `2020/07/12`

Results: `163659`

### Single-Cell RNA-seq
Note: This is a 'negative' filter, this data-set was not analyzed it is used to separate single-cell RNA-seq from other RNA-seq libraries in downstream analysis. 

- File: `scRNA_SraRunInfo.csv`

Search Term: 
```
"single-cell" OR "single cell" OR "scRNA-seq" OR "scRNAseq" OR "scRNAseq"
```

SRA Accessed: `2020/06/22`

Results: `770828`

### README Mirrors
- readme: `https://github.com/ababaian/serratus/wiki/SRA-queries`
- readme mirror: `s3://lovelywater/sra/README.md`
