# A class of GATA3 mutation reprograms the breast cancer transcriptional network through gain and loss of function

| Field | Value |
|---|---|
| Report | 20261224_b6a1cc1_gse99479_rna / v1 |
| Topic | A class of GATA3 mutation reprograms the breast cancer transcriptional network through gain and loss of function |
| Resources | enabled: rna · not available: atac, cfdna, cfmeth, ctdna, mirna, tf, prot, metab |
| Evidence pack | sha256:0ccbd966caca9dc98ce0dd51d088989747d4810af8c12c4abca268ab89ac35b8 |
| Literature pack | none · sha256:cee481d656c6a0429dd92335baa3453f1ee17c49c994ab68f5dcbeb73f139c99 · retrieved never · NOT VERIFIED |
| Verification | V1–V12: PASS (48 sentences checked, 0 fixed) |
| Drafting model | qwen3:4b-instruct-2507-q4_K_M via ollama (temperature 0.2) |
| Human reviewer | [MISSING: name] · YYYY-MM-DD |

RUN FACT:
- total samples: 18 [F-0004]
- pass samples: 18 [F-0005]
- fail samples: 0 [F-0006]
- rebuild samples: 0 [F-0007]
- excluded samples: 0 [F-0008]
- quality check: samples were checked against the quality limits (min_reads 20000000) [F-0019]
- input checks: R.2 integrity PASS, R.3 reconcile PASS, R.3 contrasts PASS, R.4 QC PASS, R.6 matrix PASS, count PASS, R.7 anchors PASS, R.7 positions PASS [F-0020]
- comparison: CR3flp vs T47Dflp: samples in group 3, samples compared with 3 [F-0025]
- features tested: CR3flp vs T47Dflp: tested 15973, in table 27903 [F-0026]
- 703 features are higher in CR3flp than in T47Dflp [F-0027]
- 720 features are lower in CR3flp than in T47Dflp [F-0028]
- IFI27 is higher in CR3flp than in T47Dflp, with a log2 fold change of 6.76 (rank 1 by adjusted p) [F-0029]
- TNC is higher in CR3flp than in T47Dflp, with a log2 fold change of 6.04 (rank 2 by adjusted p) [F-0030]
- CD36 is higher in CR3flp than in T47Dflp, with a log2 fold change of 4.85 (rank 3 by adjusted p) [F-0031]
- MAPT is lower in CR3flp than in T47Dflp, with a log2 fold change of -4.26 (rank 1 by adjusted p) [F-0032]
- PIP is lower in CR3flp than in T47Dflp, with a log2 fold change of -3.57 (rank 2 by adjusted p) [F-0033]
- SATB1 is lower in CR3flp than in T47Dflp, with a log2 fold change of -2.65 (rank 3 by adjusted p) [F-0034]
- comparison: T47D_Exo-wtGATA3 vs T47D_Vector: samples in group 3, samples compared with 3 [F-0036]
- features tested: T47D_Exo-wtGATA3 vs T47D_Vector: tested 15596, in table 27903 [F-0037]
- 669 features are higher in T47D_Exo-wtGATA3 than in T47D_Vector [F-0038]
- 81 features are lower in T47D_Exo-wtGATA3 than in T47D_Vector [F-0039]
- MAOB is higher in T47D_Exo-wtGATA3 than in T47D_Vector, with a log2 fold change of 5.7 (rank 1 by adjusted p) [F-0040]
- MMP16 is higher in T47D_Exo-wtGATA3 than in T47D_Vector, with a log2 fold change of 3.3 (rank 2 by adjusted p) [F-0041]
- CHRD is higher in T47D_Exo-wtGATA3 than in T47D_Vector, with a log2 fold change of 3.19 (rank 3 by adjusted p) [F-0042]
- RAB18 is lower in T47D_Exo-wtGATA3 than in T47D_Vector, with a log2 fold change of -1.12 (rank 1 by adjusted p) [F-0043]
- MPP7 is lower in T47D_Exo-wtGATA3 than in T47D_Vector, with a log2 fold change of -1.04 (rank 2 by adjusted p) [F-0044]
- KLHL13 is lower in T47D_Exo-wtGATA3 than in T47D_Vector, with a log2 fold change of -1.52 (rank 3 by adjusted p) [F-0045]
- comparison: T47D_Exo-R330fs vs T47D_Vector: samples in group 3, samples compared with 3 [F-0047]
- features tested: T47D_Exo-R330fs vs T47D_Vector: tested 16043, in table 27903 [F-0048]
- 620 features are higher in T47D_Exo-R330fs than in T47D_Vector [F-0049]
- 66 features are lower in T47D_Exo-R330fs than in T47D_Vector [F-0050]
- TIMP3 is higher in T47D_Exo-R330fs than in T47D_Vector, with a log2 fold change of 8.0 (rank 1 by adjusted p) [F-0051]
- COL5A1 is higher in T47D_Exo-R330fs than in T47D_Vector, with a log2 fold change of 5.02 (rank 2 by adjusted p) [F-0052]
- NTN4 is higher in T47D_Exo-R330fs than in T47D_Vector, with a log2 fold change of 2.57 (rank 3 by adjusted p) [F-0053]
- PGR is lower in T47D_Exo-R330fs than in T47D_Vector, with a log2 fold change of -1.35 (rank 1 by adjusted p) [F-0054]
- AGR2 is lower in T47D_Exo-R330fs than in T47D_Vector, with a log2 fold change of -1.12 (rank 2 by adjusted p) [F-0055]
- ABCC11 is lower in T47D_Exo-R330fs than in T47D_Vector, with a log2 fold change of -1.26 (rank 3 by adjusted p) [F-0056]
- known issue: Batch is not stated in GEO [F-0022]
- known issue: 607 gene IDs repeat at several positions; each position is kept as its own row [F-0023]
- known issue: GEO's 'cell line' field contradicts the sample titles for several of these samples (it calls CR3flp-1 the control); Groups here follow the titles; the counts support the titles: progesterone receptor (PGR) is low in CR3flp, as the study reports for its GATA3 mutant [F-0024]
- CR3flp vs T47Dflp: batch adjustment not done; batch is unknown for some samples [F-0035]
- T47D_Exo-wtGATA3 vs T47D_Vector: batch adjustment not done; batch is unknown for some samples [F-0046]
- T47D_Exo-R330fs vs T47D_Vector: batch adjustment not done; batch is unknown for some samples [F-0057]

LITERATURE:
- No literature record is cited.
- no literature search was run

HYPOTHESIS / NEXT STEP:
- The batch effect across samples is unaccounted for and may confound interpretation of differences between groups [SUGGESTED — VERIFY].
- The high fold change of IFI27 in CR3flp suggests a strong biological response in that group; further validation in independent samples is needed [SUGGESTED — VERIFY].
- The downregulation of MAPT in CR3flp may reflect a key pathway alteration; functional assays should be conducted to confirm this effect [SUGGESTED — VERIFY].
