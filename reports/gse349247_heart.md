# Immune-Inflammatory, Autophagy, and JNK Remodeling in Ischemic and Nonischemic Human Myocardium

| Field | Value |
|---|---|
| Report | 20261225_6e3a5ac_gse349247_heart / v1 |
| Topic | Immune-Inflammatory, Autophagy, and JNK Remodeling in Ischemic and Nonischemic Human Myocardium |
| Resources | enabled: rna · not available: atac, cfdna, cfmeth, ctdna, mirna, tf, prot, metab |
| Evidence pack | sha256:f58f664afa1047ccf2fcb15fb71ac1947074ecff6c469b98599d81fed36bbd7b |
| Literature pack | none · sha256:cee481d656c6a0429dd92335baa3453f1ee17c49c994ab68f5dcbeb73f139c99 · retrieved never · NOT VERIFIED |
| Verification | V1–V12: PASS (51 sentences checked, 0 fixed) |
| Drafting model | qwen3:4b-instruct-2507-q4_K_M via ollama (temperature 0.2) |
| Human reviewer | [MISSING: name] · YYYY-MM-DD |

RUN FACT:
- total samples: 75 [F-0004]
- excluded samples: 0 [F-0005]
- analysis method: method deseq2, adjusted p method BH, adjusted p below 0.05, absolute log2 fold change above 0.0, fold change shrinkage none [F-0011]
- organism and assembly: organism Homo sapiens, assembly hg38 [F-0015]
- quality check: not run: samples were not checked against quality limits [F-0016]
- input checks: R.2 integrity PASS, R.3 reconcile PASS, R.3 contrasts FLAG, R.6 matrix PASS, count PASS, R.7 anchors PASS, R.7 positions PASS [F-0017]
- dataset: accession GSE349247, database GEO [F-0018]
- Sex and age of the samples come from: the sample pages of GEO record GSE349247 [F-0022]
- The 18 Ischemic samples: 1 female, 17 male [F-0023]
- The 13 Control samples: 7 female, 6 male [F-0024]
- The 44 Nonischemic samples: 12 female, 32 male [F-0025]
- The 18 Ischemic samples: age 34 to 68, median 56 [F-0026]
- The 13 Control samples: age 42 to 58, median 55.5, not given for 5 [F-0027]
- The 44 Nonischemic samples: age 18 to 70, median 58 [F-0028]
- comparison: Ischemic vs Control: samples in group 18, samples compared with 13 [F-0029]
- features tested: Ischemic vs Control: tested 20835, in table 63140 [F-0030]
- 1755 features are higher in Ischemic than in Control [F-0031]
- 2452 features are lower in Ischemic than in Control [F-0032]
- ENSG00000106809 is higher in Ischemic than in Control, with a log2 fold change of 1.87 (rank 1 by adjusted p) [F-0033]
- ENSG00000139410 is higher in Ischemic than in Control, with a log2 fold change of 1.41 (rank 2 by adjusted p) [F-0034]
- ENSG00000198088 is higher in Ischemic than in Control, with a log2 fold change of 2.18 (rank 3 by adjusted p) [F-0035]
- ENSG00000103415 is lower in Ischemic than in Control, with a log2 fold change of -0.99 (rank 1 by adjusted p) [F-0036]
- ENSG00000155659 is lower in Ischemic than in Control, with a log2 fold change of -2.94 (rank 2 by adjusted p) [F-0037]
- ENSG00000160075 is lower in Ischemic than in Control, with a log2 fold change of -0.57 (rank 3 by adjusted p) [F-0038]
- Ischemic vs Control: the comparison allows for batch [F-0039]
- comparison: Nonischemic vs Control: samples in group 44, samples compared with 13 [F-0040]
- features tested: Nonischemic vs Control: tested 18892, in table 63140 [F-0041]
- 1890 features are higher in Nonischemic than in Control [F-0042]
- 2199 features are lower in Nonischemic than in Control [F-0043]
- ENSG00000139410 is higher in Nonischemic than in Control, with a log2 fold change of 1.66 (rank 1 by adjusted p) [F-0044]
- ENSG00000158301 is higher in Nonischemic than in Control, with a log2 fold change of 0.82 (rank 2 by adjusted p) [F-0045]
- ENSG00000118777 is higher in Nonischemic than in Control, with a log2 fold change of 2.25 (rank 3 by adjusted p) [F-0046]
- ENSG00000103415 is lower in Nonischemic than in Control, with a log2 fold change of -0.95 (rank 1 by adjusted p) [F-0047]
- ENSG00000160075 is lower in Nonischemic than in Control, with a log2 fold change of -0.54 (rank 2 by adjusted p) [F-0048]
- ENSG00000155659 is lower in Nonischemic than in Control, with a log2 fold change of -2.71 (rank 3 by adjusted p) [F-0049]
- Nonischemic vs Control: the comparison allows for batch [F-0050]
- comparison: Nonischemic vs Ischemic: samples in group 44, samples compared with 18 [F-0051]
- features tested: Nonischemic vs Ischemic: tested 47692, in table 63140 [F-0052]
- 0 features are higher in Nonischemic than in Ischemic [F-0053]
- 0 features are lower in Nonischemic than in Ischemic [F-0054]
- Nonischemic vs Ischemic: the comparison allows for batch [F-0055]
- known issue: The batches are uneven between the groups, and so are the sexes, so an adjustment can only partly make up for it [F-0019]
- known issue: Age is not given for 5 of the 13 controls, so the comparisons are not adjusted for age [F-0020]
- known issue: Race is given in GEO for 68 of the 75 samples and is not used here [F-0021]

LITERATURE:
- No literature record is cited.
- no literature search was run

HYPOTHESIS / NEXT STEP:
- Examine whether the sex distribution differences across groups affect the observed gene expression patterns by stratifying results by sex and comparing within-sex subgroups [SUGGESTED — VERIFY]  
- Investigate if the age range overlap between groups introduces bias in expression differences by creating age-matched subsets for comparison [SUGGESTED — VERIFY]  
- Explore whether the batch effect, despite being adjusted, still influences gene expression trends by testing batch-specific variance in expression profiles [SUGGESTED — VERIFY]  
- Assess whether the absence of race information limits the generalizability of findings by comparing expression patterns across potential racial subgroups if available [SUGGESTED — VERIFY]  
- Check if the lack of expression differences between Nonischemic and Ischemic samples reflects biological equivalence or an analytical limitation by re-running the analysis with stricter fold change thresholds [SUGGESTED — VERIFY]
