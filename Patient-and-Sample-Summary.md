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

## Histological type

The majority of our cases has IDC (invasive ductal carcinoma). One patient (`CUB-194`) had Invasive carcinoma with both lobular and ductal features. 

| Histology     | count      |
|:--------------|-----------:|
| DCIS          | 4 (5.6%)   |
| IDC           | 54 (75.0%) |
| ILC           | 13 (18.1%) |
| IDC/ILC       | 1 (1.4%)   |

## Histological grade

DCIS and ILC patients do not have histological grade. Only a small proportion of our cases are Grade I and the largest group is Grade III.

| Grade                 | count      |
|:----------------------|:-----------|
| No histological grade | 19 (26.4%) |
| I                     | 4 (5.6%)   |
| II                    | 17 (23.6%) |
| III                   | 32 (44.4%) |

## ER Status

We have about equal number of patients with ER-positive and ER-negative tumors.

| ER   | count      |
|:-----|:-----------|
| +    | 37 (51.4%) |
| -    | 35 (48.6%) |

## HER2 Status

HER2 was coded in the standard 4-level integers: 0 = Negative; 1 = Negative; 2 = Equivocal; 3 = Positive. For patients with equivocal results, results from an additional FISH test was used to determine HER2 status. Furthermore, HER2 status was missing for 3 DCIS and 1 ILC patient. (Test was likely not performed.) The majority of our cases were HER2 negative.

| HER2     | count      |
|:---------|-----------:|
| Positive | 14 (19.4%) |
| Negative | 54 (75.0%) |
| Missing  | 4 (5.6%)   |

# Racial distribution

The majority of our cases and 100% of our controls were white.

|        | Asian    | Black or African American   | White        | Other    |   Total |
|:-------|:---------|:----------------------------|:-------------|:---------|--------:|
| case   | 3 (4.2%) | 6 (8.3%)                    | 60 (83.3%)   | 3 (4.2%) |      72 |
| normal | 0 (0.0%) | 0 (0.0%)                    | 192 (100.0%) | 0 (0.0%) |     192 |

# Age and BMI distributions

![Alt text](./img/histograms_age_bmi.png)

