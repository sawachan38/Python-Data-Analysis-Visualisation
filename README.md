# Genetic Variant Annotation Analysis with Python

## 1. Project Overview
With a provided plain text file, which contains data on the annotations of genetic variants observed in thousands of participants in an large biobank, as a table with three columns of;
1) variant identifier (For example, 1:2:A:C represents a variant which lies on the first chromosome at position 2, with a change of allele A to a C.),
2) the unit to which this variant belongs, and
3) an annotation,<br>

I conducted data analysis using Python by identifying annotation distributions across chromosomes.<br>
Overall, this project demonstrates the use of Pandas and Matplotlib for data cleaning, data manipulation, data visualisation.

## 2. Objectives
This analysis aims to visualise and investigate the distributions of each annotation across chromosome positions, seeking for possible patterns, by cleaning and preprocessing the genetic data.

## 3. Methods
The methods of the analysis are broken down into the following three steps, which correspond to *Task1-3* in *Genetic_Annotation_Codes.ipynb*. 
* Step1: Loaded the data into a Pandas DataFrame and preprocessed it, handling missing values.
* Step2: Created a function of the position on a chromosome to plot the distribution of each type of annotation as a kde plot, which expects a pandas DataFrame and chromosome number as inputs, with one plot corresponding to one chromosome. Then called the function for chromosome 1 and 2. Used Numpy for handling arrays and Matplotlib and Seaborn for plotting.
* Step3(extra): This is an optional extra step to further clean the data by aggregating multiple annotations into each variant-unit combination, while not having to do with the essence of this analysis.

## 4. Results 
Below are the distributions of each annotation across chromosome positions as kde plots for chromosome 1 and chromosome2, gained by passing the dataframe created in Task1 and each chromosome number in to the function created in Task2.
<img width="1221" height="810" alt="image" src="https://github.com/user-attachments/assets/3d0738d2-206d-42ba-a82f-8bfde45d283a" /><br>
Fig.1 Kde plots of annotations across chromosome1. The upper and lower plot represents the distribution of all and minor annotaions, respectively. The x-axes represent position (Mb) on a chromosome, and the y-axes represent probability density.<br>
  * As Fig.1 shows, on chromosome 1, *constrained* density is multi-modal with sharp peaks around 25.2 Mb (0.6e-6), 25.8 Mb (1.0e-6), a dominant peak around 26.4-26.5 Mb (1.5-1.6e-6), and another around 26.8 Mb (~1.1e-6). 
  
<img width="1222" height="807" alt="image" src="https://github.com/user-attachments/assets/2e04590f-82f1-416e-9e68-59fadbadce50" /><br>
Fig.2 Kde plots of annotations across chromosome2. The upper and lower plot represents the distribution of all and minor annotaions, respectively. The x-axes represent position (Mb) on a chromosome, and the y-axes represent probability density.<br>
* As Fig.2 shows, on chromosome 2, the distribution is more front-skewed toward the start of the region compared to chromosome 1, which is more evenly spread with a late major peak; Chromosome 2 has the earlier primary double peaks around 25.4-25.5 Mb (~1.5e-6) and 25.6 Mb (~1.4e-6), preceded by the two minor peaks around 25.1 Mb and 25.3 Mb, and followed by the secondary peaks around 26.2 Mb (~0.7e-6) and 26.9 Mb (~0.5e-6), which tend to be duller compared to the peaks on chromosome 1.

## 5. Discussions
Based on the distributions of annotations across the two chromosomess, a few clear patterns have been suggested;
#### 5-1. *Constrained* annotation dominating by far over the rest
  * On both chromosomes, the *constrained* annotation accounts for the whole annotations roughly as ten times largely as any other annotation.
#### 5-2. Annotations clustering locally together across chromosome positions
* The densities of minor annotations do not peak randomly, but the positions of their peaks almost synchronise with those of “constrained” annotation;
 * On chromosome 1, minor annotations cluster near 25.2 Mb, 25.8 Mb, 26.4-26.5 Mb, and 26.8 Mb, all of which *constrained” annotation also has peaks at. 
 * On chromosome2, minor annotations cluster near 25.3 Mb, 25.7 Mb, 26.2 Mb, 26.5 Mb, and 26.8-26.9 Mb, all of which “constrained” annotation also has peaks including smaller ones at.  
* While the relative magnitudes of the peak densities for the minor annotations almost correspond with those for the “constrained” annotation on chromosome 1, they do not necessarily do so on chromosome 2.
#### 5-3. A possibly consistent hierarchy for the minor annotations
* For each of the two chromosomes, ranking the minor annotations based on their peak densities from the highest to lowest, the hierarchy of the top three annotations (upstream_jarvis_over_0.99, missense_cadd_less_25, synonymous) and the bottom two (intron_splice_AI_050_donor_gain/loss) could be considered as consistent beyond chromosomes, although this needs to be verified by the results of the other chromosomes.
## 6. Main File
#### 6-1. Genetic_Annotation_Codes.ipynb
This file contains the actual Python codes used for the entire process of analysis and data cleaning.
Note that the codes are runnable on jupyter lab only if you have access to the provided data (human_genetic_annotations.txt.gzip) on private linux server, which, for security concerns, is not included in this repository. 


