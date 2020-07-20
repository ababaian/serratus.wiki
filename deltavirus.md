# Case Study: Deltaviruses

While coronaviruses are well characterized, other viral families offer higher probability for identifying novel strains. In a personal correspondance with D. Streiker following a [comment on the Serratus virological post](https://virological.org/t/serratus-the-ultra-deep-search-to-discover-novel-coronaviruses/516) and in extension to the recent pre-print from [Bergner et al.](https://www.biorxiv.org/content/10.1101/2020.06.17.156745v2) we were interested if we could identify novel deltaviruses.

### Serratus Nucleic Acids Search

In a quick search of [.summary](https://github.com/ababaian/serratus/wiki/.summary-Reports) files from vertebrates, we could identify a signature for a deep-hit in [`SRR4256033`](https://www.ncbi.nlm.nih.gov/sra/?term=SRR4256033), an RNA sequencing of _Odocoileus virginianus_ (White-tailed deer) pedicle sample. `coronaSPAdes` assembly of this libray yielded a complete, [1739 nt deltavirus genome](assets/bambi.fa).

![Figure 1. Bambi Aligments in IGV](img/bambi_alignments.png)

##  Serratus Protein Search

A recent develpoment to `Serratus` is the use of [diamond](https://pubmed.ncbi.nlm.nih.gov/25402007/) for searching reads against reference database containing protein amino acid sequences to complement nucleotide alignments by `bowtie2`. This enables the detection of more highly diverged viruses. The pilot search reference included viral UniProt sequences and all known deltavirus antigen proteins, as well as two representative dAg from vampire bats provided by Streiker and collegues, and dAg from the bambi sample. 100K sequencing libraries from non-human mammals were selected as the pilot search space [mamm_SraRunInfo.csv](SRA-queries).

With this we were able to identify two novel deltaviruses; Murray (`SRR2136906`) in _Marmota monax_ (Eastern woodchuck) and Lassie (`SRR7910143`) in _Peropteryx macrotis_ (Lesser dog-like bat).

In an expanded search including non-mammal vertebrates we identified Pete (`SRR8954566`) in the frog, _Indira chiravasi_, Darwin in several Zebra Finch and songbirds (`SRR5001850`) _Taeniopygia guttata_ and a partial genome for Andy (`SRR8242383`) in the lantern fish _Benthosema glaciale_.

 # Viral Characterization

### Bambi - white tailed deer

- [Bambie Genome](assets/bambi.fa)
- [SRR4256033.summary](https://lovelywater.s3.amazonaws.com/summary/SRR4256033.summary) 
- [SRR4256033.bam alignment](https://lovelywater.s3.amazonaws.com/summary/SRR4256033.bam)
- [SRR4256033.psummary](https://serratus-public.s3.amazonaws.com/out/200628_pmamm/psummary/SRR4256033.psummary)


### Murray - woodchuck
The murray virus was assembled from `SRR2136906` to yield [a 1712 nt](assets/murray.fa) circular genome. The virus has the characteristic 'bar' folding of a deltavirus.

![Figure 2: Mfold base-pairing of Murray Virus](img/murray_mfold.png)

The groundhog samples from this study by [Fletcher et al., 2015](https://journals.plos.org/plospathogens/article?id=10.1371/journal.ppat.1005103) on the effects of IFNa on experimental infection with Woodchuck Hepatitis Virus (WHV). `SRR2136906` and `SRR2136907` samples with high titre Murray are replicate liver samples from the placebo-treated (WHV, no IFNa) animal designated `1008` taken on week 1 of the study. The same animal `1008` shows trace amounts of Murray virus at weeks 4, 8, 12, and 16 and no deltavirus reads on weeks 3, 20 and 24 suggesting waning viral levels following WHV challenge.  WHV infection is confirmed in the [summary](https://lovelywater.s3.amazonaws.com/summary/SRR2136906.summary) file for `1008`. Within this study the placebo treated animal `1016` shows trace Murray virus on week 24.

Similiar to how human deltavirus (HDV) is a satellite virus that requires hepetitis virus B (HBV) for it's replication, it is likely that Murray is a satellite virus requiring WHV for it's replication, although this will have to be tested experimentally to be validated. The woodchuck is a model organism for hepatocellular carcionoma (HCC) caused by WHV, the inconsistent precence of Murray virus and it's possible effects on HCC development in this model system may be a confounding variable complicating studies using this model system.

- [Murray Genome](assets/murray.fa)
- [SRR2136906.summary](https://lovelywater.s3.amazonaws.com/summary/SRR2136906.summary) 
- [SRR2136906.bam alignment](https://lovelywater.s3.amazonaws.com/summary/SRR2136906.bam)
- [SRR2136906.psummary](https://serratus-public.s3.amazonaws.com/out/200628_pmamm/psummary/SRR2136906.psummary)

See also:
- [Characterization of newt, toad, termite deltavirus](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6628682/#!po=62.5000)
- [Detailed review article on HDV infection](https://www.mdpi.com/1999-4915/12/6/648/htm)
- [Ponzetto et al., 1984. Human deltavirus infection worsens WHV pathology in groundhogs](https://www.pnas.org/content/81/7/2208.short)
- [Human Deltavirus Wiki](https://en.wikipedia.org/wiki/Hepatitis_D)
- [Woodchuck adaptation](https://jvi.asm.org/content/80/13/6469.short)

### Lassie - Lesser dog-like bat

- [Lassie Genome](assets/lassie.fa)
- [SRR7910143.summary](https://lovelywater.s3.amazonaws.com/summary/SRR7910143.summary) 
- [SRR7910143.bam alignment](https://lovelywater.s3.amazonaws.com/summary/SRR7910143.bam)
- [SRR7910143.psummary](https://serratus-public.s3.amazonaws.com/out/200628_pmamm/psummary/SRR7910143.psummary)

### Pete - Amboli jumping frog

- [Pete Genome](assets/pete.fa)
- [SRR8954566.summary](https://lovelywater.s3.amazonaws.com/summary/SRR8954566.summary) 
- [SRR8954566.bam alignment](https://lovelywater.s3.amazonaws.com/summary/SRR8954566.bam)
- [SRR7910143.psummary](https://serratus-public.s3.amazonaws.com/out/200706_pvert3/psummary/SRR8954566.psummary)

### Andy - Glacier fish

- [Andi Partial Genome](assets/andy.fa)
- [SRR8242383.summary](https://lovelywater.s3.amazonaws.com/summary/SRR8242383.summary) 
- [SRR8242383.bam alignment](https://lovelywater.s3.amazonaws.com/summary/SRR8242383.bam)
- [SRR8242383.psummary](https://serratus-public.s3.amazonaws.com/out/200706_pvert3/psummary/SRR8242383.psummary)

### Darwin - Zebra finch & co

See: [[Darwin]]