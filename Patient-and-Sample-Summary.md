# Patients

We have data from 72 breast cancer patients (cases) and 182 patients without breast cancer (normals).

# Type of tissue samples

Data from different types of tissues are available for breast cancer patients (cases) and those who did not have breast cancer (normals).

## Cases

| Tissue type | Often labeled as: | Description | Availability |
| ----------- | ----------------- | ----------- | ------------ |
| Tumor | `TU` | Breast cancer tumor tissue. | 72/72 (100%) |
| Adjacent normal | `AN` | Normal tissue adjacent to the tumor. | 63/72 (87.5%) |
| Opposite quadrant | `OQ` | Normal tissue from the opposite quadrant of the breast in relation to tumor. | 70/72 (97.2%) |
| Contralateral breast | `CUB` | Normal tissue from contralateral breast in relation to tumor. | 71/72 (98.6%) |

## Controls 

| Tissue type | Often labeled as: | Description | Availability |
| ----------- | ----------------- | ----------- | ------------ |
| Cancer-free normal | `CFN` | Normal breast tissue from cancer-free patients. | 182/182 (100%) |

# Tumor characteristics of cases

## Histological type

* Histology: The majority of our cases has IDC (invasive ductal carcinoma). One patient (`CUB-194`) had Invasive carcinoma with both lobular and ductal features. 
* Histological grade: DCIS and ILC patients do not have histological grade. Only a small proportion of our cases are Grade I and the largest group is Grade III.
* ER Status: We have about equal number of patients with ER-positive and ER-negative tumors.
* HER2 Status: HER2 was coded in the standard 4-level integers: 0 = Negative; 1 = Negative; 2 = Equivocal; 3 = Positive. For patients with equivocal results, results from an additional FISH test was used to determine HER2 status. Furthermore, HER2 status was missing for 3 DCIS and 1 ILC patient. (Test was likely not performed.) The majority of our cases were HER2 negative.

![Alt text](./img/tumor_characteristics.png)

# Racial distribution

The majority of our cases and 100% of our controls were white.

|        | Asian    | Black or African American   | White        | Other    |   Total |
|:-------|:---------|:----------------------------|:-------------|:---------|--------:|
| case   | 3 (4.2%) | 6 (8.3%)                    | 60 (83.3%)   | 3 (4.2%) |      72 |
| normal | 0 (0.0%) | 0 (0.0%)                    | 182 (100.0%) | 0 (0.0%) |     182 |

# Age and BMI distributions

![Alt text](./img/histograms_age_bmi.png)

