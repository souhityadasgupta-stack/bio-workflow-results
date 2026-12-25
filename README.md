# Bio Workflow Engine: results on real public data

I'm building an engine that takes public genomics files, compares the sample groups and writes a report in which every
fact can be traced to its source. This page shows what it did with **8 public datasets from 5 GEO records**, covering
**4 kinds of data**, from about 1 MB to 18 GB. The engine's code is private for now.

All 8 reports were made on my own laptop, on 24 and 25 December 2026, with a small AI model that also runs on the laptop.

## Results

| Kind of data | Study | Size | What the engine found | Published result | Report |
|---|---|---|---|---|---|
| Gene activity (RNA-seq) | Breast cancer cells with changed GATA3, [GSE99479](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE99479) | 18 samples, 1.1 MB | 1,423 changed genes in the GATA3 mutant cells; 686 with the added mutant | It found all 1,173 and all 528 genes on the authors' lists, plus 250 and 158 more | [read](reports/gse99479_rna.md) |
| Gene activity (RNA-seq) | The same cells with and without progesterone, GSE99479 | 12 samples, 0.9 MB | Changes after progesterone in both cell lines | It found 756 of 824 and 238 of 254 of the authors' genes | [read](reports/gse99479_rna_progesterone.md) |
| Gene activity (RNA-seq) | Human heart tissue, [GSE349247](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE349247) | 75 samples, 3.6 MB | 4,089 changed genes in non-ischemic disease and 4,207 in ischemic disease | [4,276 and 3,974](https://pmc.ncbi.nlm.nih.gov/articles/PMC13703238/) | [read](reports/gse349247_heart.md) |
| Protein binding sites (ChIP-seq) | The same breast cancer cells, GSE99479 | 13 peak lists, 3.5 MB | 2,944 shared sites, and 3,295 and 6,751 found in one list only | The same three numbers | [read](reports/gse99479_peaks.md) |
| Open DNA (ATAC-seq) | The same breast cancer cells, GSE99479 | 2 files, 0.8 GB | Signal at 46,508 GATA3 sites | Not compared | [read](reports/gse99479_atac.md) |
| Open DNA (ATAC-seq) | Liver tumours and normal liver, [GSE327857](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE327857) | 5 files, 338 MB | FAM230F fragment 5.3 times higher in tumours | [5.85 times](https://pmc.ncbi.nlm.nih.gov/articles/PMC13564257/) | [read](reports/gse327857_atac.md) |
| Cell-free DNA in blood | Breast cancer, pancreatic cancer and healthy, [GSE279542](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE279542) | 19 files, 3.3 GB | Breast cancer: no more differences than chance could give | Not compared | [read](reports/gse279542_cfdna.md) |
| Cell-free DNA in blood | Liver cancer and healthy, [GSE328835](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE328835) | 56 files, 18 GB | FAM230F fragment 6.25 times higher in cancer | [4.87 times](https://pmc.ncbi.nlm.nih.gov/articles/PMC13564257/) | [read](reports/gse328835_cfdna.md) |

I don't yet know why some numbers differ from the published ones.

## Problems it brought up

- **GSE328835:** by their X and Y chromosome signal, all 23 cancer files look male and all 33 healthy files look female.
  So the liver cancer result cannot be put down to cancer rather than sex.
- **GSE327857 and GSE328835:** the FAM230F fragment lies in a part of the genome known to give false signal.
- **GSE279542:** GEO labels the samples ATAC-seq, but they are cell-free DNA.
- **GSE99479:** one GEO field contradicts the sample titles for several samples.
- **GSE349247:** the samples were sequenced in two batches. Ignoring that gives 7,975 changed genes in non-ischemic
  disease instead of 4,089.

## Mistakes I found in my own engine

- The report checker accepted reports with facts deleted. I tested it with 72 errors planted in the
  facts of finished reports, and after the fix it stops all 72.
- The AI wrote ideas that the data did not support. The engine now removes the ones it recognises, but it only matches
  words, so a person still has to read them. The older ChIP-seq report above still says "significant overlap" although no
  test was run. I left it unchanged.

## How a report is made

1. **Read:** public files are checked against a recorded checksum.
2. **Compare:** groups are compared, and adjusted for sex, age or batch where the study records them.
3. **Report:** code writes the facts. The AI only suggests next steps, marked `[SUGGESTED — VERIFY]`.
4. **Verify:** 12 automatic checks, then a person reads it.

## Limits

This is a research prototype. It is not for diagnosis or treatment, and nobody outside the project has reviewed these
results yet. The reports are unedited. The older ones are worded differently
because the engine changed in between, and the progesterone one passed its checks but does not show it in its header. The data
belongs to the studies linked above.
