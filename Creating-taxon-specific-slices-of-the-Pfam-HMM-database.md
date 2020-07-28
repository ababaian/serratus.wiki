# Introduction

Until now the DARTH annotation pipeline for the Serratus project has relied on a coronavirus-targeted set of curated HMM models for annotating our assemblies. Given the out-groups that we need to annotate, and some of the distant clades we believe we are uncovering, this CoV-centric resource is possibly too constraining. We need a resource that can cover all of Nidovirales domains, just to be sure we are not missing domains.

# Approach

We can use the manually-curated proteins in SwissProt to figure out what are the Pfam domains associated with Nidovirales.

On UniProt.org, you can specify that you want to search the SwissProt (i.e., manually curated) portion of the database. On the left-hand margin, you can click on 'Taxonomy' to get a taxonomic view of the results. Browsing to Nidovirales provides the following view (CoV sub-tree collapsed to emphasize the number of non-CoV Nidovirales sequences available):

![](https://slack-files.com/TV2KYQBQA-F017KAZLN06-e3c06936f5)

# Results