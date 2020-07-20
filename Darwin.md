# Darwin Deltavirus Detective Detour

In the pilot search of `vertebrate` SRA libraries for CoV and deltavirus (DV) there was a cluster of libraries matching the previously identifed `lassie` virus (Lesser Dog-like Bat deltavirus).

These libraries were identified via protein-level search and assembled with `coronaSPAdes`

![Darwin mfold](img/darwin_mfold.png)

### Cluster 1 -  Zebra Finch
From: Smithsonian Tropical Research Institute, Panama

Part of a [study](https://pubmed.ncbi.nlm.nih.gov/26745669/) on the effects of androgens on avian musclur transcriptomes. These are three [Zebra Finch](https://en.wikipedia.org/wiki/Zebra_finch), common to central Australia.


- [SRR2545943](https://www.ncbi.nlm.nih.gov/sra/?term=SRR2545943)
- [SRR2545944](https://www.ncbi.nlm.nih.gov/sra/?term=SRR2545944)
- [SRR2545946](https://www.ncbi.nlm.nih.gov/sra/?term=SRR2545946)

Animal Source: "Male zebra finches were collected from a laboratory colony at University of California, Los Angeles (Los Angeles, California), at which they were housed in open-flight aviaries (1.8 × 1.8 × 1.2 m)"


### Cluster 2 - Zebra Finch
From: East Carolina University

Part of a [study](https://pubmed.ncbi.nlm.nih.gov/28680683/) on the response to West Nile Virus.

- [SRR5001850](https://www.ncbi.nlm.nih.gov/sra/?term=SRR5001850)

Animal Source: Unknown

### Cluster 3 - Yellow Bellied Tit
From: Institute of Zoology, Chinese Academy of Sciences. 

Biostudy [link](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA470787) and references in this [paper](https://www.pnas.org/content/116/24/11851).

[Supplementary Table 1](https://www.pnas.org/content/pnas/suppl/2019/05/24/1819657116.DCSupplemental/pnas.1819657116.sapp.pdf) contains information about the source of these birds. Appear to be wild-caught in China and from a single animal (different organs). HufuM1_F captured in Huairou District, Beijing, China  - lat: 40.39° long: 116.66°.

- SRR7244693, HufuM1_F, lung ** Representative Genome sample
- SRR7244695, HufuM1_K, kidney
- SRR7244696, HufuM1_H, heart
- SRR7244698, HufuM1_L, liver

### Cluster 4 - Gouldian Finch
From: University of Porto, Portugal

Part of a [study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6191701/) on genome and transcriptome of Gouldian Finch. Samples were "regenerative skin". This animal is identified as `Gould03_RNA` or `Black_03`.

- SRR7504989, Black_03

Animal Source: "Black (n=21) and red-headed (n=21) captive birds 109were  obtained  from 13 private  aviaries  in  Portugal  (Table S1)" Table S1 doesn't have additional relevant information. 


### Cluster 5 - Black Headed Bunting
From: University of Dehli

Part of this [study](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA558524) on RNA-Seq study of blood collected from photosensitive and photorefractory blackheaded buntings exposed to first long day. Released 2020-04-17.

- [SRR9899549](https://www.ncbi.nlm.nih.gov/sra/?term=SRR9899549)

Animal Source: Unknown


## Sequence analysis

[Darwin DV sequence assemblies from each of the above libraries](assets/darwin_msa.fa) are available as well as [complete genome](assets/darwin.fa). Unclear if a whole genome has been acquired as the assembly from SRR7244693 did not over overlapping ends and the graph was isolated.

The available sequence shows characteristic folding for a deltavirus. (see above)


Each contig has a complete or near-complete dAg and these are invariable among samples (confirm this?).

What is perhaps the most surprsing is that sequence alignment of the available fragments shows that the sequenes are barely diverged with a few SNPs seperating each respective cluster. This suggests a very recent outbreak of this deltavirus but how it is linking these clusters is unclear.

This is also a clear example of zoonotic spillover between related species, Zebra Finch, Yellow-belly Tits, Gouldian Finch and Black Headed Bunting.

![Darwin MSA](img/darwin_msa.png)