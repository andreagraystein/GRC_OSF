<<<<<<< HEAD
# Code for: How Humans Organize and Differentiate the Emotions of Others

### File Naming Conventions
* **CHEC**: analysis in Chinese early childhood sample
* **CHMC**: analysis in Chinese middle childhood sample
* **CHAD**: analysis in Chinese adult sample
* **USEC**: analysis in US early childhood sample
* **USMC**: analysis in US middle childhood sample
* **USAD**: analysis in US adult sample
* **CHr**: uses Chinese stimulus norms
* **USr**: uses US stimulus norms


### Folder Structure
- **\_Preprocessing**: contains files for pre-processing data (both sort data & stimulus norming survey data)
- **Chinese_Norms**: contains all main analyses using Chinese stimulus norms
- **US_Norms**: contains all main analyses using US stimulus norms
- **\_Norming**: contains files for generating results related to the stimulus norming surveys
- **\_Folds**: contains the folds used in each sample for grouped-by-participant 10-fold cross-validation (generated in GRC_analyses_\*\*\*\*_USr_crossvalidation.Rmd; see below)
- **\_Extras**: contains files for generating figure legends & additional exploratory analyses of stimulus norming data

### Preprocessing (\_Preprocessing)
- **GRC_analyses_preprocessing_ratings_\*\*.Rmd**: takes raw stimulus norming survey data and computes stimulus norms to be used in the main analyses
- **GRC_analyses_preprocessing_sorts_\*\*\*\*.Rmd**: takes raw sort data and computes sort distances to be used in the main analyses

### Main Analyses (Chinese_Norms & US_Norms)
Each set of analyses is within its own folder, meaning there is a separate folder for each combination of sample (CHEC, CHMC, CHAD, USEC, USMC, or USAD) and stimulus norm set (CHr vs USr).

Each analysis folder contains:    

- **GRC_analyses\_\*\*\*\*\_\*\*\*\_01_modelrunning.Rmd**: takes the sort data & stimulus norms and fits the models (see Method -> Analytic Strategy -> Model Fitting in the manuscript) 
- **GRC_analyses\_\*\*\*\*\_\*\*\*\_02_crossvalidation.Rmd**: takes the models and runs grouped-by-participant 10-fold cross-validation to estimate the ELPD for each model (see Method -> Analytic Strategy -> Model Comparison in the manuscript).
  - Folds are either generated and exported (for _USr files) or imported (for _CHr files) for consistency across stimulus norm sets
- **GRC_analyses\_\*\*\*\*\_\*\*\*\_03_results.Rmd**: takes the models & cross-validation results to arrive at all main study results (see Method -> Analytic Strategy -> Model Comparison & Identifying the Contributions of Individual Affective Dimensions in the manuscript). These results include: 
  - Model diagnostics
  - Model comparison results (see Results -> Model Comparison in the manuscript)
  - Model fixed effect estimates & their distributions (see Results -> Contributions of Individual Affective Dimensions in the manuscript)
=======

>>>>>>> 631d3382cbbffe48efb09703a7c4033ba2215202
