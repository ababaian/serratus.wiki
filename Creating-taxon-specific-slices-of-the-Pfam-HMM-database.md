# Introduction

Until now the DARTH annotation pipeline for the Serratus project has relied on a coronavirus-targeted set of curated HMM models for annotating our assemblies. Given the out-groups that we need to annotate, and some of the distant clades we believe we are uncovering, this CoV-centric resource is possibly too constraining. We need a resource that can cover all of Nidovirales domains, just to be sure we are not missing domains.

# Approach

## UniProt queries

We can use the manually-curated proteins in SwissProt to figure out what are the Pfam domains associated with Nidovirales.

On UniProt.org, you can specify that you want to [search the SwissProt](https://www.uniprot.org/uniprot/?query=reviewed:yes) (i.e., manually curated) portion of the database. On the left-hand margin, you can [click on 'Taxonomy'](https://www.uniprot.org/uniprot/?query=reviewed:yes#orgViewBy) to get a taxonomic view of the results. Browsing to Nidovirales provides a view of the distribution of sequences.

You can click on (541 results) next to Nidovirales on the tree to get [the following result set](https://www.uniprot.org/uniprot/?query=taxonomy:76804%20reviewed:yes).

## Scraping out the unique Pfam accessions

You can then click on 'Download' and select the 'text' format, to get the attribute-value format used internally by UniProt. From there, scraping out the unique Pfam domains is easy-peasy-lemon-squeezy:

```
awk -F';' '$1 ~ /Pfam/ { print $2 }' ~/Downloads/uniprot-reviewed\ yes+taxonomy\ 76804.txt | tr -d ' ' | sort | uniq | wc -l
```
... which reports that there are 91 unique Pfam accessions used across the 541 curated Nidovirales proteins in UniProt.

## Slicing the Pfam-A.hmm file with the list of Pfam accessions

Now that we have the accessions, we compare them with the existing CoV Pfam database, to make sure that we now have a super-set of that set:

```
(base) ubuntu@ip-172-31-65-128:~/repos/darth/data/pfam$ comm -12 <(awk '/^NAME/ { print $2}' ../Pfam-A.SARS-CoV-2.hmm | sort ) <(awk '/^NAME/ { print $2 }' Pfam-A.hmm | sort )| wc -l
40
```
This demonstrates that we have exactly 40 entries which are present in both databases, which is the number of HMMs in `Pfam-A.SARS-CoV-2.hmm`.

We now slice the full Pfam-A.hmm file to get what we want:

```
(base) ubuntu@ip-172-31-65-128:~/repos/darth/data/pfam$ time awk 
'NR==FNR   {ids[$1]; next} 
 /^HMMER3/ { print_p = 0; hmmer_line = $0} 
 /^NAME/   { name_line=$0} 
 /^ACC/ && gsub(/\..*$/,"",$2) && $2 in ids { print hmmer_line; print name_line; print_p = 1} 
 print_p' ../../src/nidovirales-pfam-ids.txt Pfam-A.hmm > Nido-Pfam-A.hmm
```

Then, we index the HMMs:

```
(base) ubuntu@ip-172-31-65-128:~/repos/darth/data/pfam$ hmmpress Nido-Pfam-A.hmm 
Working...    done.
Pressed and indexed 91 HMMs (91 names and 91 accessions).
Models pressed into binary file:   Nido-Pfam-A.hmm.h3m
SSI index for binary model file:   Nido-Pfam-A.hmm.h3i
Profiles (MSV part) pressed into:  Nido-Pfam-A.hmm.h3f
Profiles (remainder) pressed into: Nido-Pfam-A.hmm.h3p
```

# Results



Why bother, and not just run all of Pfam-A.hmm? Two reasons:
* Much slower (2 seconds versus 7.5 minutes)
* Running with the full Pfam database leads to a huge increase in false-positive alignments, especially when operating at max sensitivity.