# Quality assessment scores

## Proportion of probes with successful signal detection

If a high proportion of probes is missing raw intensity, might call for investigation.

Two samples from opposite quadrant tissue appear to have abnormally low detection success rate. (205103220066_R08C01, 205134960188_R08C01)

![Alt text](./img/qa1.jpeg)

## Mean signal intensity

If there are any large discrepancies in mean signal intensity, it might call for further investigation.  

Two samples from opposite quadrant tissue appear to have abnormally low mean signal intensity. (205103220066_R08C01, 205134960188_R08C01)

![Alt text](./img/qa2.jpeg)

## Median Beta values for CG probes

Beta values are a metric of methylation levels. CG probes target CpG sites, where methylation can regulate expression. 

Same two samples from opposite quadrant tissue appear to have low median beta values. (205103220066_R08C01, 205134960188_R08C01)

![Alt text](./img/qa3.jpeg)

## Median Beta values for CH probes

CH probes target non-CpG sites, which are less common than CpG methylation but can still play an important role in regulation. 

Same two samples from opposite quadrant tissue appear to have high median beta values. (205103220066_R08C01, 205134960188_R08C01)

![Alt text](./img/qa4.jpeg)

## Ratio of Red-to-Green median signal intensity

The chip has red (methylated?) and green (unmethylated?) channels. The ratio indicates degree of methylation. 

Some lower ratios are observed in adjacent normal samples. (Is this within expected range?) Normal samples have higher ratio overall (Is this within expected range?) 

![Alt text](./img/qa5.jpeg)

## Ratio of Top vs. Global Red/Green Ratios

A high ratio indicates potential dye bias or RG distortion in the measurements. This can be caused by technical factors such as uneven labeling efficiency or scanner sensitivity. Dye bias can result in inaccurate methylation measurements. 

Same two samples have ratio > 1.5. (205103220066_R08C01, 205134960188_R08C01)

![Alt text](./img/qa6.jpeg)

# Further visualizations for problematic samples

- Problematic samples: 205103220066_R08C01, 205134960188_R08C01
- Normal sample for comparison: 202234810048_R01C01

## QQ plots for dye bias

![Alt text](./img/qq-plots.jpeg)

## Heatmap of Intensity vs. Betas 

![Alt text](./img/qa-heatmaps.jpeg)

# Other

## SNP probes heat map

![Alt text](./img/snp-heatmap.jpeg)

