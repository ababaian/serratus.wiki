# s3://lovelywater: Serratus data-warehouse

Versioned and structured data releases are freely hosted on AWS S3 in our data-warehouse: "lovelywater".

**Current Version**: v20200623

## Folder organization

```
s3://lovelywater/     # A Read-Only Archive of Serratus Data Releases
├── bam/              # .bam    : Aligned files
├── contig/           # .fasta  : Assembled contig sequences (under dev)
├── graph/            # .*      : graphs data from assembly (under dev)
├── R/                # .Rdata  : Tantalus R-objects (under dev)
├── seq/              # Reference sequences used in data-releases      
│   └─── cov3ma/
│   └─── ... 
├── sra/              # sraRunInfo.csv files and queries for data (per query)
│   └─── README.md    # Search queries used to generate sra lists
├── summary/          # .summary: Alignment summaries  
├ index.tsv           # Index file of completed SRA accessions
└ README.md           # This README.md

*Query Sets*
├ human               # Human (public) RNAseq and metagenomics
├ mouse               # Mouse RNAseq and metagenomics
├ mamm                # Mammalian RNAseq and metagenomics (excl. mouse/human)
├ vert                # Vertebrate RNAseq and metagenomics (excl. Mammals)
├ inv                 # Invertebrate RNAseq and metagenomics (excl. Vertebrates)
├ meta                # Metagenomes
└ viro                # "Virome" data
```

See also: [SRA Query Sets](https://github.com/ababaian/serratus/wiki/SRA-queries)

## Naming Convention
All folders are flat, with files named `{sra_accession}.{ext}`

For example, the SRA library `SRA123456` processed in the 'viro' query will have the files:
- s3://lovelywater/bam/SRA123456.bam
- s3://lovelywater/contig/SRA123456.fa
- s3://lovelywater/summary/SRA123456.summary
and will be contained in it's experiment objects such as
- s3://lovelywater/R/viro.Rdata

## Accessing Data

The S3 bucket has public read-only permissions. All files can be downloaded via `aws cli` or `wget/curl`.

* `aws-cli` : `aws s3 cp s3://lovelywater/<file_path>`.

* `wget`/`curl` : `wget https://lovelywater.s3.amazonaws.com/<file_path>`


To find or access a sub-set of data use the index file:

    `aws s3 cp s3://lovelywater/INDEX.tsv ./`

    `grep "SRR1234" INDEX.tsv > matches`

    `aws s3 cp --recursive -exclude "*" -include "SRR1234*" s3://lovelywater/summary/ ./SRR1234/`

### README Mirror
- Primary README: `https://github.com/ababaian/serratus/wiki/Access-Data-Release`
- S3 mirror: `s3://lovelywater/README.md`
 
### LICENSE
All data released in `s3://lovelywater/` is done so under the `cc0 v1.0` license as defined in `s3://lovelywater/LICENSE.md`.

# Genomes and Contigs

- (Coronavirus master table assemblies)[https://serratus-public.s3.amazonaws.com/assemblies/master_table_assemblies.tar.gz]
- [MmonDV: _Marmota monax_ Deltavirus](assets/murray.fa)
- [OvirDV: _Odocoileus virginianus_ Deltavirus](assets/bambi.fa)
- [PmacDV: _ Peropteryx macrotis_ Deltavirus](assets/lassie.fa)
- [TgutDV: _Taeniopygia guttata_ Deltavirus](assets/darwin.fa)
- [BglaDV: _Benthosema glaciale_ Deltavirus](assets/andy.fa)
- [IchiDV: _Indirana chiravasi_ Deltavirus](assets/pete.fa)
