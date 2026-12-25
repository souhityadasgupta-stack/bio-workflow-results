# A class of GATA3 mutation reprograms the breast cancer transcriptional network through gain and loss of function

| Field | Value |
|---|---|
| Report | 20261224_27b0a81_gse99479_rna_progesterone / v1 |
| Topic | A class of GATA3 mutation reprograms the breast cancer transcriptional network through gain and loss of function |
| Resources | enabled: rna · not available: atac, cfdna, cfmeth, ctdna, mirna, tf, prot, metab |
| Evidence pack | sha256:dab17316b3ae21ddad777f099daf988d13c80155c733ab14f0f2f2fd48d903d4 |
| Literature pack | none · sha256:cee481d656c6a0429dd92335baa3453f1ee17c49c994ab68f5dcbeb73f139c99 · retrieved never · NOT VERIFIED |
| Verification | V1–V12: [MISSING: run verify-report] |
| Drafting model | qwen3:4b-instruct-2507-q4_K_M via ollama (temperature 0.2) |
| Human reviewer | [MISSING: name] · YYYY-MM-DD |

RUN FACT:
- total samples: 12 [F-0004]
- quality check: not run: samples were not checked against quality limits [F-0015]
- comparison: T47Dflp_P4 vs T47Dflp_Veh: samples in group 3, samples compared with 3 [F-0020]
- 610 features are higher in T47Dflp_P4 than in T47Dflp_Veh [F-0022]
- 202 features are lower in T47Dflp_P4 than in T47Dflp_Veh [F-0023]
- MAFB is higher in T47Dflp_P4 than in T47Dflp_Veh, with a log2 fold change of 5.0 (rank 1 by adjusted p) [F-0024]
- ARL4D is higher in T47Dflp_P4 than in T47Dflp_Veh, with a log2 fold change of 3.37 (rank 2 by adjusted p) [F-0025]
- TSC22D3 is higher in T47Dflp_P4 than in T47Dflp_Veh, with a log2 fold change of 3.15 (rank 3 by adjusted p) [F-0026]
- CYP1A1 is lower in T47Dflp_P4 than in T47Dflp_Veh, with a log2 fold change of -4.1 (rank 1 by adjusted p) [F-0027]
- FAM84B is lower in T47Dflp_P4 than in T47Dflp_Veh, with a log2 fold change of -1.58 (rank 2 by adjusted p) [F-0028]
- SATB1 is lower in T47Dflp_P4 than in T47Dflp_Veh, with a log2 fold change of -1.81 (rank 3 by adjusted p) [F-0029]
- comparison: CR3flp_P4 vs CR3flp_Veh: samples in group 3, samples compared with 3 [F-0031]
- 228 features are higher in CR3flp_P4 than in CR3flp_Veh [F-0033]
- 46 features are lower in CR3flp_P4 than in CR3flp_Veh [F-0034]
- SGK1 is higher in CR3flp_P4 than in CR3flp_Veh, with a log2 fold change of 5.48 (rank 1 by adjusted p) [F-0035]
- MAFB is higher in CR3flp_P4 than in CR3flp_Veh, with a log2 fold change of 3.94 (rank 2 by adjusted p) [F-0036]
- TSC22D3 is higher in CR3flp_P4 than in CR3flp_Veh, with a log2 fold change of 1.98 (rank 3 by adjusted p) [F-0037]
- AMIGO2 is lower in CR3flp_P4 than in CR3flp_Veh, with a log2 fold change of -2.77 (rank 1 by adjusted p) [F-0038]
- ADM is lower in CR3flp_P4 than in CR3flp_Veh, with a log2 fold change of -1.45 (rank 2 by adjusted p) [F-0039]
- L3MBTL3 is lower in CR3flp_P4 than in CR3flp_Veh, with a log2 fold change of -1.33 (rank 3 by adjusted p) [F-0040]
- known issue: Batch is not stated in GEO [F-0018]
- known issue: 607 gene IDs repeat at several positions; each position is kept as its own row [F-0019]
- batch note: batch adjustment not done; batch is unknown for some samples [F-0030]
- batch note: batch adjustment not done; batch is unknown for some samples [F-0041]

LITERATURE:
- no literature record is cited [UNVERIFIED / REQUIRES LIVE LOOKUP: no literature search was run]

HYPOTHESIS / NEXT STEP:
- MAFB upregulation in both T47Dflp_P4 and CR3flp_P4 conditions warrants further investigation into its role in progesterone and flp-mediated signaling pathways [SUGGESTED — VERIFY]
- CYP1A1 downregulation in T47Dflp_P4 may indicate a suppression of xenobiotic metabolism under progesterone exposure; validate with functional assays [SUGGESTED — VERIFY]
- SGK1 upregulation in CR3flp_P4 suggests a potential role in cell survival or proliferation; explore downstream effectors in the context of flp activation [SUGGESTED — VERIFY]
