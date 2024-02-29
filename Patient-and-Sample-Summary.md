# Patients

We have data from 72 breast cancer patients (cases) and 192 patients without breast cancer (normals).

# Type of tissue samples

Data from different types of tissues are available for breast cancer patients (cases) and those who did not have breast cancer (normals).

## Cases

| Tissue type | Often labeled as: | Description | Availability |
| ----------- | ----------------- | ----------- | ------------ |
| Tumor | `TU` | Breast cancer tumor tissue. | 72/72 (100%) |
| Adjacent normal | `AN` | Normal tissue adjacent to the tumor. | 63/72 (87.5%) |
| Opposite quadrant | `OQ` | Tissue from the opposite quadrant of the breast in relation to tumor. | 72/72 (100%) |
| Contralateral breast | `CUB` | Tissue from contralateral breast in relation to tumor. | 72/72 (100%) |

## Controls 

| Tissue type | Often labeled as: | Description | Availability |
| ----------- | ----------------- | ----------- | ------------ |
| Normal | `Normal` | Normal breast tissue. | 192/192 (100%) |

# Tumor characteristics of cases

| Histology     | count      |
|:--------------|-----------:|
| DCIS          | 4 (5.6%)   |
| IDC           | 54 (75.0%) |
| ILC           | 13 (18.1%) |
| IDC/ILC       | 1 (1.4%)   |

| Grade                        | count      |
|:-----------------------------|-----------:|
| No histological grade (DCIS) | 19 (26.4%) |
| I                            | 4 (5.6%)   |
| II                           | 17 (23.6%) |
| III                          | 32 (44.4%) |

| ER   | count      |
|:-----|:-----------|
| +    | 37 (51.4%) |
| -    | 35 (48.6%) |

| HER2     | count      |
|:---------|-----------:|
| Positive | 14 (19.4%) |
| Negative | 54 (75.0%) |
| Missing  | 4 (5.6%)   |

# Racial distribution

|        | Asian    | Black or African American   | White        | Other    |   Total |
|:-------|:---------|:----------------------------|:-------------|:---------|--------:|
| case   | 3 (4.2%) | 6 (8.3%)                    | 60 (83.3%)   | 3 (4.2%) |      72 |
| normal | 0 (0.0%) | 0 (0.0%)                    | 192 (100.0%) | 0 (0.0%) |     192 |

# Age and BMI distributions

![Alt text](./img/histograms_age_bmi.png)

