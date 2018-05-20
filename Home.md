Welcome to the My BigData project

The main Aim of this project is to predict the patient diabetic status based of input parameters by preserving security in the patient data

I have created the project from an IEEE paper named 'INFORMATION SECURITY IN BIG DATA : PRIVACY AND DATA MINING' INFORMATION SECURITY IN BIG DATA : PRIVACY AND DATA MINING'

Created a fake testdata set on diabetes which is size of 1tb  with following paramters

Number_of_times_pregnant,
Plasma_glucose_concentration,
Diastolic_blood_pressure,
Triceps_skin_fold_thickness,
2 Hour_serum_insulin,
Body_mass_index,
Diabetes_pedigree_function,
Age(years)

Stored the above data in hadoop file system with a block size memory of 64mb.  

Implemented Mapreduce in java & connect the hdfs file system to R using hadoop connector

Data anonymizing is done using ARX tool as it's Data transformation is done with generalization, suppression, microaggregation and top/bottom-coding as well as global and local recoding

Later applied prediction analysis using decision tree algorithm in R Studio 

Based on User Input parameters, algorithm will predict the patent diabetics status 





