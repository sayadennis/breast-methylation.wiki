# Quality metrics pre- and post-processing 

The following processing functions from the package SeSAMe were applied to the remaining data:

- Mask probes of poor design
- Infer channel for Infinium-I probes
- Dye bias correction (non-linear)
- Detection p-value masking using oob
- Background subtraction using oob

Together, the preprocessing function call for the software package sesame is `openSesame(prep="QCDPB", ...)`. (More information about these functions can be found on the [Supplementary Vignette of SeSAMe](https://zhou-lab.github.io/sesame/dev/supplemental.html#Quality_Mask).) The distributions of QA metrics prior to and following these processing functions are shown below.

Samples with `frac_dt` (proportion of probes with successful signal detection) lower than 90% were removed from downstream analysis. There were three samples removed via this criteria: `205103220066_R08C01` (`OQ`), `205134960024_R03C01` (`CUB`), and `205134960188_R08C01` (`OQ`). 

![Alt text](./img/qc_violin.png)

# Visualization on problematic signals

Visualizations of the signals from these samples were generated for further investigation.

- Problematic samples: `205103220066_R08C01` (`OQ`), `205134960024_R03C01` (`CUB`), `205134960188_R08C01` (`OQ`)
- Normal sample for comparison: `202234810048_R01C01`

## QQ plots for dye bias

![Alt text](./img/qq-plots.png)

## Heatmap of Intensity vs. Betas 

![Alt text](./img/qa-heatmaps.png)

# Other

## SNP probes heat map

![Alt text](./img/snp-heatmap.jpeg)

