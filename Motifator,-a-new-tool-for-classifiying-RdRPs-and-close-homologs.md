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

All output options are optional. Fev is "field equals value" format, which is tabbed text with fields such as `qlen=10`.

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

`Motifator` reports a score which is the sum of PSSM log-odds scores minus a penalty if the A-B-C spacings are out of the typical range. If score>=25, the query is reported as RdRP or RT with high confidence (threshold determined by empirical testing).

## Validation

<pre>
<b>N        N_RdRP   N_RT     Name                  Description</b>
795      682      0        PF00680_RdRP_1        PFAM RdRP
397      367      0        PF00978_RdRP_2        PFAM RdRP
205      194      0        PF00998_RdRP_3        PFAM RdRP
216      192      0        PF02123_RdRP_4        PFAM RdRP
11       0        0        PF04197_Birn_RdRP     PFAM RdRP
181      54       0        PF05919_MitoVir_RdRP  PFAM RdRP
4        0        0        PF17501_Viral_RdRP_C  PFAM RdRP
50       0        0        quenya.protref        Quenya (1 medium-conf, 27 low-conf RdRP)
14659    11679    0        rdrp1_DELTA           Serratus RdRP reference for search
46876    0        14200    PF00078_RT1           PFAM RT
12037    0        1        PF07727_RT2           PFAM RT
296536   0        49956    decoy                 Serratus decoy set for testing classifiers
</pre>

N=nr sequences, N_RdRP=nr classified as high-confidence RdRP by `motifator`, N_RT=number classified as high-confidence RT.
