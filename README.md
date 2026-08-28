# Eastern tailed-blue life history
Eastern tailed-blues (_Cupido comyntas_; ETBs) are small blue butterflies commonly found across eastern North America! You have probably seen them fluttering along roadsides, fields, or backyards, stopping to rest and nectar on clover. Fifteen of the 39 butterflies currently listed as endangered or threatened under the U.S. Endangered Species Act belong to the same family as the ETB - Lycaenidae - but there is very little published data about this family's sensitivity to insecticides. Therefore, it is critical that we have an appropriate surrogate species, such as the ETB, to assess insecticide risk to listed Lycaenids. **In this project, we established laboratory rearing methods and the life history of the ETB to facilitate its use as a surrogate species in future toxicity testing.**

**Citation**: Humke, L., Kato, M., Villandiar, D., Adu-Brew, M., & Krishnan, N. (2026). Development of laboratory rearing methods and generation of life cycle data for the eastern tailed-blue butterflies cupido comyntas(Lycaenidae: Polyommatinae). The Journal of the Lepidopterists’ Society, 80(2). [https://doi.org/10.18473/lepi.80i2.a2](https://doi.org/10.18473/lepi.80i2.a2)

## What is this repo? 
This repo contains the raw data (collected by Luke, Daffa, and me) and R scripts (written by me) for data analysis in this project. We measured the head capsule width, body length, body width, weight, and amount (surface area) of clover leaves consumed for captive-reared ETB larvae, as well as the wing surface area and weight for female and male captive-reared and wild-caught adults. Using this data, we found that ETBs typically have four larval instars and established the average head capsule width, weight, and surface area for each instar. We also found that wild-caught adults had a significantly greater mass than lab-reared adults. This data will be used to benchmark ETB responses to insecticide exposure as a surrogate for listed Lycaenids. 

## File descriptions if you really want to know
_code_: scripts used for analysis
- ETB-analysis-final.Rmd: primary file for analysis of each life stage's duration and characteristics (head capsule width, surface area, weight)
- ETB-data-cleaning.Rmd: used to compute Dyar's ratio for each successive measurement per larva
 (Dyar's ratio = new head capsule width / old head capsule width; >1.3 indicates an instar change)
- ETB-figures.Rmd: used to generate figures for the paper (linked above)
- ETB-instar-analysis.Rmd: fit the average head capsule width into instars using the Gaussian distribution, then classified our data into instars based on the distribution

_raw_data_: original collected data
- ETB_Data_v9_pupated.csv: length, width, weight, head capsule width, date of hatching, date of pupation, and date of eclosion for individual ETBs hatched in captivity
- ETB_adultweights.csv: weight of adult ETBs, including wild-caught and lab-reared
- ETB_adultwingdata.csv: wing surface area of adult ETBs, including wild-caught and lab-reared
- ETB_consumption.csv: surface area of leaves consumed for individual ETBs hatched in captivity

_derived_data_: intermediate files generated during data analysis
- Averaged_HC_instar.csv: head capsule width for individual ETB larvae with one averaged measurement per instar
- ETB_Data_v10_pupated.csv: length, width, weight, head capsule width, date of hatching, date of pupation, and date of eclosion for individual ETBs hatched in captivity, with abnormal measurements removed
- HC estimate_ALL DATA.csv: calculations of Dyar's ratio with annotations about skipping instars and excluded measurements (from a previous analysis of data)
- HC estimate instar_ALL DATA2.csv: calculations of Dyar's ratio with most recent data (ETB_Data_v9_pupated.csv)
- HC_estimate_instar_ALL_DATA_FINAL.csv: calculations of Dyar's ratio with most recent data (HC estimate instar_ALL DATA2.csv) and old annotations (HC estimate_ALL DATA.csv)
- HC_estimate_instar_ALL_DATA_CLEANED.csv: calculations of Dyar's ratio with most recent data and all excluded measurements removed; this was done manually using HC_estimate_instar_ALL_DATA_FINAL.csv
- larval_durations.csv: intermediate file giving number of days from each successive instar to the next per larva

## Acknowledgements
This project was a group effort! The authors of the paper ([DOI above](https://doi.org/10.18473/lepi.80i2.a2)) are Luke Humke, Margaret Kato, Daffa Villandiar, Michael Adu-Brew, and Niranjana Krishnan. 
