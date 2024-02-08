This page is a work in progress.

### Exploring methods 

Method from (Ding et a. 2023 from Briefings in Bioinformatics)[https://academic.oup.com/bib/article/24/1/bbac617/6974838?login=true#403754692]. In "Methods" > "Strain-specific differential methylation analysis" section:

> The median DNA methylation level across all strains was used as the reference level. Sex-specific probes (with modeled beta difference ≥ 0.01 between the two sexes) were excluded. Probes with an absolute value of slope coefficient ≥ 0.2 are considered SDMCs. Excluding all probes with variants, we calculated the effect sizes of strain and tissue-specific methylation differences (between the maximum and the minimum coefficient). For each strain, we define tissue independent SDMCs as CpGs whose methylation slope coefficients ≥0.2 in at least three of the four tissue types. Tissue-dependent hypermethylated SDMCs are defined as CpG probes that are hypermethylated in only one of the four tissue types.

Equation for this multiple regression model:

```math
B = \mathrm{Ref} + C_{\mathrm{Normal}} \times \mathbb{1}_{\mathrm{Normal}} + C_{\mathrm{CUB}} \times \mathbb{1}_{\mathrm{CUB}} + C_{\mathrm{OQ}} \times \mathbb{1}_{\mathrm{OQ}} + C_{\mathrm{AN}} \times \mathbb{1}_{\mathrm{AN}} + C_{\mathrm{TU}} \times \mathbb{1}_{\mathrm{TU}}
```

where $B$ is the methylation beta value, $C$ denotes the coefficient, $\mathbb{1}$ denotes the binary dummy variable indicating tissue category. $Ref$ is the reference value, or intercept, which is set to the grand median beta value of a given probe across all tissue categories.
