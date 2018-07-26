Author: Robert Jirsaraie | Date: 06/12/2018 | Replicator: Antonia Kaczkurkin

# Replication of Sample Selection

### Timepont 1 Sample (TP1)
All demographic, clinical, quality assurance, and neuroimaging data for TP1 sample was pulled from the PNC datafreeze using the _**TP1_AllData.R**_ script. This script matches the bblids from TP1 and TP2 to find the 144 subjects of interest, recodes variables for consistency, and creates separate spreadsheets of their baseline neuroimaging and psychometric data. Of these 144 subjects, 3 were excluded from the analyses due to poor image quality and 1 from missing clinical data to create a final TP1 sample of 140 subjects.

Neuroimaging File: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n140_TP1_NMF/n140_Nmf24BasesCT_COMBAT_TP1.csv`    
Psychometric File: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n140_TP1_NMF/n140_ARI+DEMO+QA_20180531.rds`

### Timepoint 2 Sample (TP2)
The TP2 sample consisted of the first 144 participants that were recruited into the follow-up study (GRMPY). All subjects had a T1-weighted scan that was processed in the same cohort through the XCP pipeline (version 5), and R.J.J. completed quality assurance ratings of each image. The _**TP2_Psychometrics.R**_ script pulled all demographic and clinical data from Psycha1, created summary scores, and combined the demographic, clinical, and quality control data into a single spreadsheet. 3 subjects were excluded from analyses due to poor image quality resulting in a final TP2 sample of 141 subjects.

Neuroimaging File: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n141_TP2_NMF/n141_Nmf24BasesCT_COMBAT_TP2.csv`  
Psychometric File: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n141_TP2_NMF/n141_Demo+ARI+QA_20180322.rds`

### Longitudinal Sample
The longitudinal sample consisted of 281 observations from both timepoints, as 6 T1-weighted images were excluded because of poor image quality and 1 due to missing clinical data. The 281 usable neuroimages were used to create the NMF raw values and loadings. To prepare the data for analyses, the _**APR_Psychometrics.R**_ script prepared the psychometric data and the _**APR_Neuroimaging.R**_ script calculated the annualized percent change in cortical thickness for the 137 participants that had usable data from both timepoints.

Neuroimaging File: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n137_Rate_NMF/n137_Nmf24BasesCT_COMBAT_Rate.csv`         
Psychometric File: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n137_Rate_NMF/n137_Demo+ARI+QA_20180401.rds`


# Non-Negative Matrix Factorization Loadings

### Processing on CfN

1) The XCP pipeline generated cortical thickness maps that were normalized to the custom PNC template with 2 mm voxels and these images were needed to complete NMF analyses. The CITE script created copies of the raw CT maps from both timepoints and a transform was applied to increase the voxel size by 2mm for better resolution.



2) Using the CITE script, additional copies of the raw CT maps were made to create subject-level masks by binarizing and thesholding (0.100) each image. These masks were then combined to create a group-level mask using the CITE script.

3) 




made subject-level masks by binarizing and thresholding by 

script made additional copies of the raw CT maps to create subject-level masks by binarizing and thresholding the 

be binarized and thresholded by 0.100 

 Gather all the TP2_CorticalThicknessNormalizedToTemplate_2mm images that passed QA from both time points into one directory: `/data/jux/BBL/studies/grmpy/processedData/NMF/ctRaw`
2) Make copies of the TP2_CorticalThicknessNormalizedToTemplate_2mm images and smooth them by 4mm then transfer into a seprate directory:`/data/jux/BBL/studies/grmpy/processedData/NMF/ctSmooth`
3) Make additional copies of the TP2_CorticalThicknessNormalizedToTemplate_2mm then binarize and threshold by .1 to create subject-level masks that will be stored in a separate directory: `/data/jux/BBL/studies/grmpy/processedData/NMF/ctMasks`
4) Merge the subject-level masks together to create a group-level mask: `/data/jux/BBL/studies/grmpy/processedData/NMF/ctMasks/n281_ctMask_thr9_2mm.nii.gz`
5) Create a subject list of bblids and scanids from all the subjects that are in the ctRaw directory.
{@robert: provide path to file}
6) Create two separate subject list that will be used for the split-half reproducibility analysis, which was split while controlling for age, sex, race, QArating, and irritability (ARI). The original separation generated these two subject files: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/creationNMF/n140_T1_test_bblids_scanids.csv`
`/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/creationNMF/n141_T1_train_bblids_scanids.csv`
7) Transfer the group-level mask, all ctSmooth images, and the three cohort file to CBICA where they will be used for NMF.

### Processing on CBICA

8) Create two additional cohort files that contain the paths of the two separate samples:
`/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/subjectdata/n140_ctSmooth_test_2018.csv`
`/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/subjectdata/n141_ctSmooth_train_2018.csv`
9) Run NMF separately on both samples and save the output in separate directories:
`/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/n140_test`
`/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/n141_train`
10) Run a script that will calculate the reproducibility between the two samples by making a graph of the Adjusted Rand Index: `/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/graphs/splithalf/AdjustedRandIndex_CT.png`

{@robert:you skipped a step! what about running NMF on the complete sample w/ 24 components?}{

11) After choosing 24 components, run a format script that will transport the data into a single spreadsheet: `/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/dataset/NmfResults24Bases_CT.csv`
12) Run a script that will combine the master spreadsheet with the bblids and scanids that were produced from the cohort file of all subjects that was transferred from CfN: `/cbica/projects/pncNmf/grmpyNMF/n281_Final_201804/output/dataset/n281_Nmf24Bases_CT_bblids.csv`
13) Transfer the Final spreadsheet with bblids and scanids to CfN for statistical Analysis
`/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/creationNMF/n281_Nmf24Bases_CT_bblids.csv`

# TP2 Main Cross-sectional Analysis

### RDS File: Covariates
1) Download all demographic and irritability data from RedCap (GRMPY DataEntry Interviews #tracker & BBL Self-report and State/Trait Scales #collection). 
2) Load these two downloaded data-sets, a cohort file, and the QA data into R so they may be merge into one spreadsheet that contains only subjects from the cohort file. {@robert: need a script for this}
3) Create summary score of ARI by taking the sum of the 6 ARI items. Apply a log transform to normalize the skewed distribution: log(ARI+1).
4) Save the final spreadsheet as an RDS file, which can be found here: 
Final RDS:`/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n141_TP2_NMF/n141_Demo+ARI+QA_20180322.rds`

### CSV File: Cortical Thickness
5) Read the NMF data and the cohort file from TP2 subjects into R. Merge the datasets by scanids to select only the NMF data from TP2 subjects into a single file, then save the output without the covariates: 
`/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n141_TP2_NMF/n141_Nmf24BasesCT_TP2.csv`

{@robert: need code}

### Analysis

6) Data was analyzed with the GAM regional wrapper using FDR correction and the model that consisted of: `gam(NMFnetworks~s(Age, k=4)+log(ARI+1)+sex+manualQArating)`

{@robert: need code for GAM wrapper}

7) The output of the main TP2 analysis was saved here:
`/data/jux/BBL/projects/jirsaraieStructuralIrrit/output/n141_TP2_NMF/n141_rds_n141_Demo+ARI+QA_20180322_inclusion_T1exclude_ROI_n141_Nmf24BasesCT_TP2/gam_formula_sageatscank4_ari_log_rating_sex_coefficients.csv`

# Longitudinal Annual Percent Change Analysis

### RDS File: Covariates  {@robert need code}
1) Collect Time point 1 data from the GO1 datafreeze, but only select subjects that have the same bblids as TP2:
`/data/jux/BBL/studies/pnc/pncDataFreeze20170905/n1601_dataFreeze/demographics/n1601_demographics_go1_20161212.csv `
2) Add a prefix to variables from the TP1 data set indicating they are from baseline then bind columns from both time points to create master rds file: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n137_Rate_NMF/n137_Demo+ARI+QA_20180401.rds`

### CSV File: Cortical Thickness

3) Read in the NMF master data set into R then separate the two time points by merging them with their scanids that can be found in the given RDS files.
4) Write function to first subtract NMF columns from TP2 by NMF columns from TP1 then divide those values by TP1 columns. This would give us the percent of change between both timepoints: `PercentChange<-(TP2[c] - TP1[c])/TP1[c]`
5) Read in the longitudinal RDS file into R to create a deltaAge variable by subtracting TP2age by TP1age then divide the percent change between the two time point by delta age to get annual rate change: `Final<-PercentChange/RDS['DeltaAge']`
6) Save the final data set for analysis: `/data/jux/BBL/projects/jirsaraieStructuralIrrit/data/n137_Rate_NMF/n137_Nmf24BasesCT_Rate.csv`
 
### Analysis

6) Data was analyzed with the GAM regional wrapper using FDR correction and the model that consisted of: `gam(AnnualRateChangeNetworks~gam(s(AgeTP1, k=4)+log(ARI+1)+Sex+Avg(manualQARating))`
7) The output of the main longitudinal analysis was saved here:
`/data/jux/BBL/projects/jirsaraieStructuralIrrit/output/n137_Rate_NMF/n137_rds_n137_Demo+ARI+QA_20180401_inclusion_DeltaEXCLUDE_ROI_n137_Nmf24BasesCT_Rate/gam_formula_TP1ageAtScan1_ari_log_DeltaManualRating_sex_coefficients.csv`




