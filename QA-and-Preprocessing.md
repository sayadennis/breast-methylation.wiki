# Quality assessment (QA) metrics pre- and post-processing 

The following processing functions from the package SeSAMe were applied to the remaining data:

- Mask probes of poor design
- Infer channel for Infinium-I probes
- Dye bias correction (non-linear)
- Detection p-value masking using oob
- Background subtraction using oob

Together, the preprocessing function call for the software package sesame is `openSesame(prep="QCDPB", ...)`. (More information about these functions can be found on the [Supplementary Vignette of SeSAMe](https://zhou-lab.github.io/sesame/dev/supplemental.html#Quality_Mask).)

The distributions of QA metrics prior to and following these processing functions are shown below.

![Alt text](./img/qc_violin.png)

# Removal of problematic samples

Two opposite quadrant (`OQ`) samples have been removed due to problematic raw signals, namely <25% probes with successful signal detection, and >1.5 Dye bias. These samples are excluded from the violin plots above. Further visualizations of these samples were generated alongside the raw signal of another normal sample.

- Problematic samples: 205103220066_R08C01, 205134960188_R08C01
- Normal sample for comparison: 202234810048_R01C01

## QQ plots for dye bias

![Alt text](./img/qq-plots.jpeg)

## Heatmap of Intensity vs. Betas 

![Alt text](./img/qa-heatmaps.jpeg)

# Other

## SNP probes heat map

![Alt text](./img/snp-heatmap.jpeg)

