# Serratus SRA Seach Queries

These are the SRA search queries used to generate the `sraRunInfo.csv` files which have been completed. This is a de-facto manifest of the search space.

Total Unique Runs: `5 780 800`

```
s3://lovelywater/sra/
├ v201210/               # Query sets from major version v210225 and prior
├ hu_SraRunInfo.csv      # Human (public) RNAseq and metagenomics
├ hu_meta_SraRunInfo.csv # Human (public) metagenomics
├ mu_SraRunInfo.csv      # Mouse RNAseq and metagenomics
├ mamm_SraRunInfo.csv    # Mammalian RNAseq and metagenomics (excl. mouse/human)
├ vert_SraRunInfo.csv    # Vertebrate RNAseq and metagenomics (excl. Mammals)
├ inv_SraRunInfo.csv     # Invertebrate RNAseq and metagenomics (excl. Vertebrates)
├ euk_SraRunInfo.csv     # Eukaryotic (plant/fungus) RNAseq and metagenomics (excl. Metazoa)
├ pro_SraRunInfo.csv     # Prokayotes and unclassified sequences
├ bat_SraRunInfo.csv     # Chiroptera all sequencing
├ meta_SraRunInfo.csv    # Metagenomes
├ viro_SraRunInfo.csv    # "Virome" data
└ wgs_SraRunInfo.csv     # Mammalian genome
└ md5sum.SraRunInfo      # md5sum for SraRunInfo.csv files 
```
### Human (non-controlled data)

- File: `hu_SraRunInfo.csv`

Search Term:
```
"Homo sapiens"[Organism] AND ("type_rnaseq"[Filter]) AND cluster_public[prop] AND "platform illumina"[Properties]
```
SRA Accessed: `2020/12/30`

Results: `789 931`

**AND**

- File: `hu_meta_SraRunInfo.csv`

Search Term: 
```
"Homo sapiens"[Organism] AND ("metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND cluster_public[prop] AND "platform illumina"[Properties]
```
SRA Accessed: `2020/12/30`

Results: `47 763`

### Mouse

- File: `mu_SraRunInfo.csv`

Search Term:
```
"Mus musculus"[Organism] AND ("type_rnaseq"[Filter] OR "metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND "platform illumina"[Properties]
```

SRA Accessed: `2020/12/30` 

Results: `1 058 559`

### Mammalian

- File: `mamm_SraRunInfo.csv`

Search Term:
```
("Mammalia"[Organism] NOT "Homo sapiens"[Organism] NOT "Mus musculus"[orgn]) AND ("type_rnaseq"[Filter] OR "metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND "platform illumina"[Properties]
```
SRA Accessed: `2020/12/30`

Results: `126 382`

### Vertebrate

- File: `vert_SraRunInfo.csv`

Search Term: 
```
("Vertebrata"[Organism] NOT "Mammalia"[Organism] NOT "Homo sapiens"[Organism] NOT "Mus musculus"[orgn]) AND ("type_rnaseq"[Filter] OR "metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND cluster_public[prop] AND "platform illumina"[Properties]
```
SRA Accessed: `2020/12/30`

Results: `114 078`

### Invertebrate

- File: `inv_SraRunInfo.csv`

Search Term: 
```
("Metazoa"[Organism] NOT "Vertebrata"[Organism]) ("type_rnaseq"[Filter] OR "metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND cluster_public[prop] AND "platform illumina"[Properties]
```

SRA Accessed: `2020/12/31`

Results: `184 729`


### Eukarya

- File: `euk_SraRunInfo.csv`

Search Term: 
```
("Eukaryota"[Organism] NOT "Metazoa"[Organism]) AND ("type_rnaseq"[Filter] OR "metagenomic"[Filter] OR "metatranscriptomic"[Filter]) AND cluster_public[prop] AND "platform illumina"[Properties]
```

SRA Accessed: `2021/01/01`

Results: `367 924`


### Prokaya / Other

- File: `pro_SraRunInfo.csv`

Search Term: 
```
("type_rnaseq"[Filter] OR "RNASEQ" OR "metagenomic"[Filter] OR "METAGENOME" OR "metatranscriptomic"[Filter] OR "METATRANSCRIPTOME" OR "ENVIRONMENTAL") NOT "Eukaryota"[Organism] AND cluster_public[prop] AND "platform illumina"[Properties]
```

SRA Accessed: `2021/01/20`

Results: `2 672 802`

### Virome

- File: `viro_SraRunInfo.csv`

Search Term: 
```
"VIRAL METAGENOME" OR "VIROME" OR "VIROMIC" OR "VIRAL RNA" OR "VIRAL METAGENOMICS" NOT amplicon[All Fields] AND "platform illumina"[Properties] AND cluster_public[prop]
```

SRA Accessed: `2020/12/31`

Results: `52 072`


### Metagenomic

- File: `meta_SraRunInfo.csv`

Search Term: 
```
"METAGENOMIC" NOT amplicon[All Fields] AND "platform illumina"[Properties] AND cluster_public[prop]
```

SRA Accessed: `2020/12/31`

Results: `566 826`

### Bat (with WGS)

- File: `bat_SraRunInfo.csv`

Search Term: 
```
"bat" OR txid9397[Organism:exp] AND "platform illumina"[Properties]
```

SRA Accessed: `2021/01/01`

Results: `14 103`

### WGS (mammalian, non-mouse)

- File: `wgs_SraRunInfo.csv`

Search Term:
```
("Mammalia"[Organism] NOT "Mus musculus"[orgn]) AND ("type_exome"[Filter] OR "type_genome"[Filter]) NOT "METAGENOME" AND "platform illumina"[Properties] AND cluster_public[prop]
```
SRA Accessed: `2021/01/21`

Results: `393 278`

