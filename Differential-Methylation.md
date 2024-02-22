# Differential analysis overview

As described in [Patient and Sample Summary](Patient-and-Sample-Summary.md), we have five tissue categories: 

* `Normals` (cancer-free normals)
* `CUB` (Normal tissue from contralateral breast in relation to tumor)
* `OQ` (Normal tissue from opposite quadrant of the breast in relation to tumor)
* `AN` (Adjacent normal tissue)
* `TU` (Tumor tissue)

For interpretability, we performed pairwise differential methylation analysis between neighboring tissue categories with regards to proximity to tumor. In other words, we compared methylation in: 

* `Normal` vs. `CUB`
* `CUB` vs. `OQ`
* `OQ` vs. `AN`
* `AN` vs. `TU`

The `DML()` function from `SeSAMe` was used for differential methylation analysis, controlled for patient age. We defined "differentially methylated" as those that had an adjusted p-value < 0.01 and slope > 0.01 or < 0.01.

# Number of differentially methylated probes

In the Sankey diagram below, the thickness of the flow and nodes represent the number of probes that belong to each category.

![Alt text](./img/dml_sankey_jsfiddle.png)

Some interpretations:

* `Normal` and `CUB` appear to have distinct methylation profiles
* `CUB` and `OQ` appear to have virtually no difference in their methylation profiles
* `OQ` and `AN` appear to have similar methylation profiles with minor differences
* `AN` and `TU` have quite distinct methylation profiles

The table below summarizes the number of probes that belong to probe sets of interest. In the tissue category comparisons, the category that comes first is used as the reference category.

|                    | Higher methylation | Lower methylation |
|:-------------------|:-------------------|:------------------|
| `Normal` vs. `CUB` | 831                | 47545             |
| `CUB` vs. `OQ`     | 0                  | 0                 |
| `OQ` vs. `AN`      | 194                | 93                |
| `AN` vs. `TU`      | 39872              | 61486             |

It is noteworthy that there were 79 probes that had lower methylation in `AN` than `OQ` but had higher methylation in `TU` than `AN`, and 126 probes that had higher methylation in `AN` than `OQ` but lower methylation in `TU` compared to `AN`.

