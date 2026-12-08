# Genetic Variant Annotation Analysis with Python

## 1. Project Overview
With a provided genetic data 
For security concerns, the provided gzipped file ('human_genetic_annotations.txt.gzip'), which contains the annotations of genetic variants observed in thousands of participants in an large biobank, is not included in this repository. 
The three columns are;
1) variant identifier (For example, 1:2:A:C represents a variant which lies on the first chromosome at position 2, with a change of allele A to a C.)
2) the unit to which this variant belongs
3) an annotation
The analysis includes:
- data cleaning and quality control
- analysis of annotation distributions across chromosomes
- aggregation of multiple annotations for each variant-unit combination

## 2. Objectives
This analysis aims to visualise and investigate the distributions of each annotation across chromosome positions, seeking for possible patterns, by cleaning and preprocessing the genetic data.

## 3. Methods
The methods of the analysis are broken down into the following three steps, which correspond to *Task1-3* in *Codes.ipynb* file. 
* Step1: Loaded the data into a Pandas DataFrame and preprocessed it, handling missing values.
* Step2: Created a function of the position on a chromosome to plot the distribution of each type of annotation as a kde plot, which expects a pandas DataFrame and chromosome number as inputs, with one plot corresponding to one chromosome. Then called the function for chromosome 1 and 2. Used Numpy for handling arrays and Matplotlib and Seaborn for plotting.
* Step3(extra): This is an optional extra step to further clean the data, while not having to do with the essence of this analysis. Manipulated the data into a new DataFrame where each variant has a ‘unique’ annotation within each unit.

## 4. Results and Discussions
<img width="1194" height="461" alt="image" src="https://github.com/user-attachments/assets/439a3365-48bb-4fd5-af49-6025434e4148" />

## 5. Main File
### Codes.ipynb
Note that the codes are runnable on jupyter lab only if you have access to the provided data (human_genetic_annotations.txt.gzip) on private linux server.


