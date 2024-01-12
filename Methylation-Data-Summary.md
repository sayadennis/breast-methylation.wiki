# Clustering with beta values

Shown below are scatter plots from PCA, tSNE, UMAP. The input matrix to these dimensionality reduction algorithms are shape 463 x 639,712. The rows represent samples (463 = 192 Normal + 70 CUB + 70 OQ + 61 AN + 70 TU) and the columns represent the methylation probes.

Interpretations of these plots:

* Normals seem to be separated from all others 
* CUB and OQ are mostly overlapping with each other 
* TU are somewhat separated from CUB/OQ/AN 
* Much of AN is overlapping with CUB/OQ, but some AN are overlapping with TU 

Some papers have found that, based on a small subset of CpGs, ANs were distinguished from cancer-free normals ([Gao et al. 2018](https://www.sciencedirect.com/science/article/pii/S2352396418301531), based on 269 CpGs), but others have found a clear distinction between tumor and ANs, with ANs appearing more similar to cancer-free normals ([Castle et al. 2020](https://clinicalepigeneticsjournal.biomedcentral.com/articles/10.1186/s13148-020-00834-4), based on 286 CpGs). In our dataset, it appears that the cancer-free normals are distinct from all case-samples. However, there is a possibility that this is partially due to batch effect.

![Alt text](./img/clustering_by_sample_betas.png)

# Inferred vs. True age

Age was inferred using the `predictAge()` function of `SeSAMe`, using the Horvath Clock model (downloaded from [here](https://github.com/zhou-lab/InfiniumAnnotationV1/blob/main/Anno/EPIC/Clock_PhenoAge.rds)). True age at the time of sample collection is known for all of our samples. 

For most samples, the true age is lower than the predicted age (points lie to the bottom right of the dashed `x=y` line). This conflicts with the accelerated aging of breast, which has been documented in many publications. ([Hofstatter et al. 2018](https://clinicalepigeneticsjournal.biomedcentral.com/articles/10.1186/s13148-018-0534-8), [Sehl et al. 2017](https://link.springer.com/article/10.1007/s10549-017-4218-4))

The `R` values in the plots are the Pearson correlation coefficients. The slope of the regression line (red) is steeper in tumor (`TU`) compared to other tissue types. This potentially indicates accelerated epigenetic aging in tumor tissues.

![Alt text](./img/pred_age_scatter.png)

# Estimated fractions of leukocytes

Leukocyte fractions were inferred using the `estimateLeukocyte()` function of `SeSAMe`. Normals appear to have generally lower levels of leukocytes. Distributions appear comparable between CUB/OQ/AN, but the spread is slightly wider in ANs. Tumor samples have a much wider spread, as well as a noticeably higher median.

![Alt text](./img/EstLeukFrac_violin.png)

# Inferred sex and race

100% of the samples were predicted correctly as female.

In the table below, the rows show the true labels and the columns are the race predicted by `SeSAMe`. Most non-white races were predicted to be white. The race prediction has three categorical predictions: `ASIAN`, `BLACK OR AFRICAN AMERICAN`, `WHITE`.

|                             | BLACK OR AFRICAN AMERICAN | WHITE |
|-----------------------------|---------------------------|-------|
| Asian                       | 0                         | 12    |
| Black or African American   | 19                        | 4     |
| Other                       | 0                         | 12    |
| White                       | 0                         | 422   |

