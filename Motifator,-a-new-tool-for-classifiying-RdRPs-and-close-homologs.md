## Downloads

Binary: [https://serratus-public.s3.amazonaws.com/rce/motifator/bin/motifator](https://serratus-public.s3.amazonaws.com/rce/motifator/bin/motifator)

Model: [https://serratus-public.s3.amazonaws.com/rce/motifator/model/rdrp_model.txt](https://serratus-public.s3.amazonaws.com/rce/motifator/model/rdrp_model.txt)

Validation data and results: `aws s3 cp --recursive s3://serratus-public/rce/motifator/`

## Usage

`motifator -search_rdrp input.faa -model rdrp_model.txt ...outputfiles...`

Query is an amino acid sequence. Output files are:   
   
` -tsvout output.tsv`   
` -report report.txt`    
` -fevout output.fev`   
` -trim_fastaout trim.fa`   
` -motifs_fastaout motifs.fa`   

All output options are optional. Fev is "field equals value" format, which is tabbed text with fields such as `qlen=10`. Trimmed output is the segment from the beginning of motif A to the end of motif C (or C..A if the domain is permuted). Motifs output is the three motifs in canonical A, B, C order separated by xxx. By default, FASTA output is written if the query is predicted to be RdRP. If `-hionly` is specified, only high-confidence predictions are written, with `-medhionly` only medium- and high-confidence predictions are written.

## Description

This is typical report output for a valid RdRP which illustrates what `motifator` is designed to do.

<pre>
>A0A1L3KJH1_9VIRU/1426-1810
Length 385aa ABC 173-282(110)

   A:173-184(17.3)   B:237-250(22.6)   C:275-282(12.3)
   VAGDFKNFDKRV      SGCFFTSIVNNIVN    VLGDDHIY
   +||||+|||+++      |||++|||.|.|||    |.|||.|+
   iagDySkFDssl      SGsplTsidNSivN    vyGDDnii

Score 52.3, high-confidence-RdRP: good-ABC-order.good-motif-spacing.high-PSSM-score.
</pre>

`Motifator` looks for the characteristic functional motifs called A, B and C in the catalytic "palm" of the RdRP domain. [Position Specific Scoring Matrices](https://en.wikipedia.org/wiki/Position_weight_matrix) (PSSMs) are used to search for the motifs. Additional evidence comes from the distances between the motifs. There are PSSMs for RdRP and for RT (reverse transcriptase). RT is an RdRP homolog which also has A, B and C motifs.

`Motifator` reports a score which is the sum of PSSM log-odds scores minus a penalty if the A-B-C spacings are out of the typical range. The query is reported in categories such as `high-confidence-RdRP` based on this score and other heuristics.

## Validation

<pre>
<b>                Name       N  N_RdRP   N_RT     Description</b>
      PF00680_RdRP_1     795     765      0     PFAM RdRP_1
      PF00978_RdRP_2     397     369      0     PFAM RdRP_2
      PF00998_RdRP_3     205     196      0     PFAM RdRP_3
      PF02123_RdRP_4     216     193      0     PFAM RdRP_4
   PF04197_Birn_RdRP      11       0      0     RdRP Birna_RdRP
PF05919_MitoVir_RdRP     181      57      0     PF05919_MitoVir_RdRP
PF17501_Viral_RdRP_C       4       0      0     PFAM Viral_RdRP_C
         rdrp1_DELTA   14659   12507      0     Serratus RdRP query
           Flavi_NS5      14       8      0     PFAM Flavi RdRP
      quenya.protref      50      21      0     Quenya proteins
         PF00078_RT1   46876       4  20351     PFAM RVT_1 (RT)
         PF07727_RT2   12037       0     10     PFAM RVT_2 (RT)
          gitb-decoy  296536       0  50732     Curated non-RdRP
</pre>

N=nr sequences, N_RdRP=nr classified as high-confidence RdRP by `motifator`, N_RT=number classified as high-confidence RT.
