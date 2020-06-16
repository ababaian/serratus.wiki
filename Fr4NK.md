## Case Study: Fr4NK, a novel alphacoronavirus

In a metagenomic sequencing library from a Peruvian vampire bat (_Desmodus rotundus_., SRA:[ERR2756788](https://www.ncbi.nlm.nih.gov/sra/?term=ERR2756788)), we identified an alphoacoronavirus, designated "Fr4NK", via a partial sequence match at 93.4% identity to the RdRP of Bat coronavirus Trinidad/1CO7BA/2007 ([EU769558](https://www.ncbi.nlm.nih.gov/nucleotide/EU769558.1?report=genbank)).

Assembly of this sequencing library with _coronaSPAdes_ yielded a [29264 nt viral genome](assets/Fr4NK.fa). This is a new species of coronavirus based on RdRP, Nucleprotein, Membrane protein and Replicase 1a, which all classify this virus an Alphacoronavirus most similar to a Pedacovirus.

This is a clear example of a novel CoV within the _Serratus_ data, there are likely scores more of these cases which we are actively working to uncover. It follows that other (non-CoV) can be identified with this workflow as well. Here is the [summary report](https://github.com/ababaian/serratus/wiki/.summary-Reports) for Fr4NK (partial):

```
SUMZER_COMMENT=sra=ERR2756788,genome=cov3ma,date=200607-01:47;
family=Coronaviridae;score=84;pctid=88;aln=7137;glb=615;panlen=30000;cvg=o____......o.Oo..........;top=EU769557.1;topaln=315;toplen=13467;topname=Bat coronavirus Trinidad/1FY2BA/2007 nonfunctional nonstructural protein 1b` gene, partial sequence;
acc=EU769558.1;pctid=85.3;aln=1694;glb=236;len=14335;cvgpct=28;len=14335;depth=16.5;cvg=..O....__________________;fam=Coronaviridae;name=Bat coronavirus Trinidad/1CO7BA/2007 nonstructural protein 1b` gene, partial cds;
acc=EU769557.1;pctid=82.1;aln=315;glb=9;len=13467;cvgpct=28;len=13467;depth=2.87;cvg=.._...O_.O_______________;fam=Coronaviridae;name=Bat coronavirus Trinidad/1FY2BA/2007 nonfunctional nonstructural protein 1b` gene, partial sequence;
acc=HQ728485.1;pctid=85.1;aln=119;glb=4;len=13015;cvgpct=20;len=13015;depth=0.723;cvg=.o..__..__o_________O____;fam=Coronaviridae;name=Miniopterus bat coronavirus/Kenya/KY33/2006 polyprotein (ORF1ab) gene, partial cds; and spike protein (S), ORF3 protein (ORF3), envelope protein (E), membrane protein (M), nucleocapsid protein (N), and hypothetical protein ORFx (ORFx) genes, complete cds;
acc=NC_032107.1;pctid=81.0;aln=134;glb=2;len=28363;cvgpct=20;len=28363;depth=0.551;cvg=_________.O__O_oO________;fam=Coronaviridae;name=NL63-related bat coronavirus strain BtKYNL63-9a, complete genome;
acc=MG923571.2;pctid=81.7;aln=170;glb=5;len=14035;cvgpct=16;len=14035;depth=1.52;cvg=___.._O._________________;fam=Coronaviridae;name=Bat alphacoronavirus isolate BtCoV/606_14/M.dau/FIN/2014 polyprotein gene, partial cds;
...
```

#### IGV screenshot of alignment

![igv screenshot](img/Fr4NK_igv.png)

#### Fr4NK classification (RdRP)

![RdRP classification for Fr4NK](img/Fr4NK_RdRP.png)

Generated with _Serratax_, the green arrow indicates the 'query' sequence, which in this case is Fr4NK.

### See also:

- [Fr4NK sequence assembly](assets/Fr4NK.fa)
- [ERR2756788.summary](https://lovelywater.s3.amazonaws.com/summary/ERR2756788.summary) 
- [ERR2756788.bam alignment](https://lovelywater.s3.amazonaws.com/summary/ERR2756788.bam)
- [BLAST of Fr4NK (may expire)](https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Get&RID=EFN2SDJS014)

--- 

![Frank and Ginger, Serratus Mascots](img/FnG.png)