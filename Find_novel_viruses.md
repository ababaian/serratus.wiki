# Finding novel viruses

We are often asked, "How do I find novel RNA viruses related to _X_?". These tutorial outlines multiple lines of attack for this question, in increasing difficulty and rigour.

## A. [Serratus.io Lookup](Find_novel_viruses_A_serratus.io) [15 m]

The easiest way to navigate to a novel virus is to use the [serratus.io](https://serratus.io) graphical web interface. "Click to discover".

## B. [RdRP palmprint sequence-search](Find_novel_viruses_B_palmdb) [2-4 h]

Sequence-based search with **high specificity** for novel viruses based on [PalmDB](https://github.com/rcedgar/palmdb) sequences. "Script to discover".

## C. [RdRP microassembly sequence-search](Find_novel_viruses_c_microassembly)  [4-8 h]

Sequence-based search with **high sensitivity** for novel viruses based on micro-assembled sequences. "Script to discover".

## D. [DIAMOND `nr` search on AWS EC2](DIAMOND-nr) [0.5 - 4h]

Searching against BLAST `nr` non-redudant protein database with `DIAMOND` on AWS EC2.