# `s3://lovelywater/` : Serratus data-warehouse

**Current Version**: v210225

Versioned and structured data releases are freely hosted on AWS S3 in our data-warehouse: "_lovelywater_".

Unstructured data and intermediate files are in the [Working Data Directories](Working-Data-Dir).

## Folder organization

```
                                                                               NEW/UPDATED
s3://lovelywater/     # A Read-Only Archive of Serratus Data Releases
⦿ Common files
├── seq/              # Reference sequences used in data-releases      
│   └─── cov3ma/      # Nucleotide viral pangenome
│   └─── protref5/    # Protein viral panproteome
│   └─── rdrp1/       # viral RNA dependent RNA polymerase collection 1        ***
├── sra/              # sraRunInfo.csv files and queries for data (per query)
│   └─── README.md    # Search queries used to generate sra lists              ***
│   └─── *query*      # (see below)                                            ***
⦿ Nucleotide search files
├── bam/              # .bam    : Aligned files
├── summary/          # .summary: Original alignment summaries (deprecated)  
├── summary2/         # .summary: Alignment summaries
⦿ Translated-nucleotide (protein) search files
├── pro/              # .pro.gz : Translated-nucleotide alignments (diamond)
├── psummary/         # .psummary: Protein
⦿ RdRP translated-nucleotide search files
├── rpro/              # .pro.gz : Aligned files
├── rsummary/          # .psummary: Alignment summaries for rdrp-search
⦿ Index Files
├ index.tsv           # Index file of completed SRA accessions
├ pindex.tsv          # Index file of completed protein SRA accessions
├ rindex.tsv          # Index file of completed rdrp SRA accessions
├ LICENSE.md          #
└ README.md           # This README.md


*Query Sets*
├ v201210/            # Query sets from major version v210225                  ***
├ hu                  # Human (public) RNAseq and metagenomics
├ hu_meta             # Human (public) metagenomics
├ mu                  # Mouse RNAseq and metagenomics
├ mamm                # Mammalian RNAseq and metagenomics (excl. mouse/human)
├ vert                # Vertebrate RNAseq and metagenomics (excl. Mammals)
├ inv                 # Invertebrate RNAseq and metagenomics (excl. Vertebrates)
├ euk                 # Eukaryotic (plant/fungus) RNAseq and metagenomics (excl. Metazoa)
├ pro                 # Prokayotes and unclassified sequences
├ bat                 # Chiroptera all sequencing
├ meta                # Metagenomes
├ viro                # "Virome" data
└ wgs                 # Mammalian genome

```

See also: [SRA Query Sets](https://github.com/ababaian/serratus/wiki/SRA-queries)

## Naming Convention
All folders are flat, with files named `{sra_accession}.{ext}`

For example, the SRA library `SRA123456` processed in the 'viro' query will have the files:
- s3://lovelywater/bam/SRA123456.bam
- s3://lovelywater/summary/SRA123456.summary

## Accessing Data

The S3 bucket has public read-only permissions. All files can be downloaded via `aws cli` or `wget/curl`.

* `aws-cli` : `aws s3 cp s3://lovelywater/<file_path>`.

* `wget`/`curl` : `wget https://lovelywater.s3.amazonaws.com/<file_path>`


To find or access a sub-set of data use the index file:

    `aws s3 cp s3://lovelywater/index.tsv ./`

    `grep "SRR1234" index.tsv > matches`

    `aws s3 cp --recursive -exclude "*" -include "SRR1234*" s3://lovelywater/summary/ ./SRR1234/`


## Access Alignment Data in IGV

As of version `20200821`, all `.bam` files are sorted and have an associated `.bai` index file in the `~/bam/` directory. These alignment files can be visualized directly in a genome browswer such as `igv` using the [`cov3ma`](https://lovelywater.s3.amazonaws.com/seq/cov3ma/cov3ma.fa) as reference genome.

IGV Stream Alignment: `File` --> `Load from URL` --> `https://lovelywater.s3.amazonaws.com/bam/ERR2756788.bam`

You can then navigate to a relevant accession such as "EU769558.1" and directly vizualize read alignments.

![IGV screenshot](img/Frank_igv2.png)

## `.mfc` files

FASTA assemblies are compressed using [MFCompress](https://bioinformatics.ua.pt/software/mfcompress/).

```
# Quick install (linux 64bit)
wget http://sweet.ua.pt/ap/software/mfcompress/MFCompress-linux64-1.01.tgz
tar -xvf MFCompress-linux64-1.01.tgz
cp MFC*/MFC* ./; rm -rf MFCompress-linux64-1.01

# Decompress
MFCompressD SRR01234.fa.mfc
```

### README Mirror
- Primary README: `https://github.com/ababaian/serratus/wiki/Access-Data-Release`
- S3 mirror: `s3://lovelywater/README.md`
 
### LICENSE
All data released in `s3://lovelywater/` is done so under the `cc0 v1.0` license as defined in `s3://lovelywater/LICENSE.md`.

# Genomes and Contigs

- [Coronavirus master table assemblies](https://serratus-public.s3.amazonaws.com/assemblies/master_table_assemblies.tar.gz)
- [MmonDV: _Marmota monax_ Deltavirus](assets/murray.fa)
- [OvirDV: _Odocoileus virginianus_ Deltavirus](assets/bambi.fa)
- [PmacDV: _Peropteryx macrotis_ Deltavirus](assets/lassie.fa)
- [TgutDV: _Taeniopygia guttata_ Deltavirus](assets/darwin.fa)
- [BglaDV: _Benthosema glaciale_ Deltavirus](assets/andy.fa)
- [IchiDV: _Indirana chiravasi_ Deltavirus](assets/pete.fa)
