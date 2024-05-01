Welcome to the **What is a strain- Short Read Approach** wiki!

# Design Doc 

## Overview 
This project builds upon the ongoing research efforts led by Dr. Putonti and Dr. Banerjee, aiming to address a fundamental question: **What defines a bacterial strain?** In pursuit of this inquiry, the project has developed Python and R code to statistically evaluate the likelihood that two genomes denote the same strain, employing a combination of simulation and empirical probability techniques. Within the realm of bacterial taxonomy, an "average nucleotide identity" (ANI) exceeding 95% typically indicates species similarity. However, the scientific community has yet to establish a consensus regarding the ANI threshold requisite for considering two bacterial genomes as identical strains. ANI serves as a straightforward yet powerful metric for gauging genetic relatedness between samples, thus offering valuable insights into phylogenetic relationships. Moreover, ANI values are not significantly affected by varied evolutionary rates or by horizontal gene transfer. While ANI has proven effective in discriminating between bacterial species, the unresolved question persists regarding the variability of ANI thresholds necessary for strain differentiation and its potential dependence on genomic variability. This pipeline introduces a novel statistical approach to ascertain the probability that two genomes correspond to the same strain, leveraging a probability density function derived from both simulation and empirical data.
### References 
Arahal, David R. "Chapter 6 - Whole-Genome Analyses: Average Nucleotide Identity." Edited by Michael Goodfellow, Iain Sutcliffe, and Jongsik Chun. Methods in Microbiology, vol. 41, Academic Press, 2014, pp. 103-122.

## Context 
In the field of microbiology, the identification and classification of bacterial strains are fundamental for understanding microbial diversity. In recent years, advances in genomic sequencing technologies have revolutionized bacterial taxonomy, allowing for high-resolution genetic relatedness, particularly among bacterial species. However, despite the wealth and high resolution of genomic data available, the lack of consensus on an average nucleotide identity (ANI) threshold for strain differentiation inhibits accurate taxonomic classification between strains of the same species. Here we built a pipeline capable of processing raw reads from samples, generating a distribution of ANI values. This distribution will aid in determining a potential threshold for strain discrimination, addressing the current ambiguity surrounding ANI threshold for bacterial strains, which are higher than the commonly accepted species differentiation threshold of 95% ANI. By establishing a method for ANI threshold determination specific to bacterial strains, our pipeline not only contributes to refining bacterial taxonomy but also enhances our ability to accurately characterize microbial diversity and evolution. These findings will be important, particularly in the study of infectious disease management and antibiotic resistance, where accurate bacterial strain identification is crucial for effective treatment strategies.

## Goals 
**Goal:** The goal of this project is to develop an efficient Python pipeline enabling users to analyze Illumina sequencing data effortlessly. By simply providing a directory containing raw reads for two sample strains and a corresponding metadata file, users can determine whether the strains are identical.

**Sub-goal:** Rather than automating comparisons across all samples indiscriminately, the pipeline will compare one designated sample against others within the directory. ANI values will be generated for each comparison, iterating through all samples in the directory. These ANI values will then be cross-referenced to establish a basic phylogenetic relationship based on sample similarity. This approach has potential implications for elucidating evolutionary connections between samples initially perceived as similar strains, offering valuable insights for virus cataloging endeavors.

**Non-goal:** This pipeline will look at two samples and compare. It will not automate comparisons between ALL samples in a provided directory (this would be too multidimensional and likely overkill for this project). Only two samples at a time provided by the user will be analyzed. 

## Proposed Solution 
Our proposed solution entails constructing a streamlined pipeline designed to analyze a user-selected sample against all other samples within the directory. Input will consist of fastq files, enabling the calculation of the probability that two genomes denote the same strain. This analysis will leverage both simulation and empirical probability techniques.

The pipeline will generate a comprehensive statistical report alongside graphical representations of the results. These visualizations will empower users to discern matches—indicating identical strains—while providing robust statistical support. By offering a blend of quantitative analysis and intuitive visuals, our solution aims to enhance the user's ability to identify strain matches effectively.

We will test the code with a sample dataset that will be provided in the repo containing the genomes of 6 different bacterial strains. The pipeline is broken down into four steps: subsampling of the genome, calculating distribution of ANI values, writing statistical reports, and comparing against other genomes. 

![image](https://github.com/vicmmer/What-is-a-strain---Short-Read-Approach-approach/assets/65916041/1290b8a5-7945-46d4-a632-ac08b5a98dfe)

Below is an updated workflow chart that we hope to employ for the duration of our pipeline project. 

<img width="644" alt="Screenshot 2024-03-27 at 1 52 41 PM" src="https://github.com/vicmmer/What-is-a-strain/assets/104623187/79b9f10c-1c76-405a-9d0a-9109197a0fbf">


The project workflow that has been completed as of 03-27-2024 includes a majority of the python script which will parse an argument by the user with raw sequence files from the SRA database, and then utilize SPAdes to assemble the sequences to match the same number of contigs that of the Putonti lab recorded in their paper. As of 03-27-2024, we are currently working on a fragmentation protocol to split the sequence into 500 bp fragments as this is a short-read project. A meeting was held with Dr. Banerjee to discuss the statistical implementation which was desired by her in this project.

## Milestones 
| Week  | Notable Happenings | Vic | Adri | Ali | Anmol |
| --- | --- | --- | --- | --- | --- |
| March 3 | Spring Break  |Spring Break |Spring Break | Spring Break| Spring Break|
| March 13 | Meeting with Dr. Putonti  |Work on Design Document - Github |Work on Design Document - Github |Work on design doc  | Work on design doc |
| March 20 | First presentation due |Work on and practice presentation| Work on and practice presentation | Work on and practice presentation|Work on and practice presentation|
| March 27 | GitHub repo check #1 due |Fine-tune Github Wiki |Upload sample data to repo | Upload stats code (R) to repo | Upload subsampling code to repo (python) |
| April 3 | 5-min Group Progress Presentation #1 | Blend python + R code | Blend python + R code | Blend python + R code | Blend python + R code | 
| April 10 | GitHub repo check #2 Due,5-min Group Progress Presentation #2 | Work on automating pipeline and comment code| Work on automating pipeline and comment code | Work on automating pipeline and comment code | Work on automating pipeline and comment code | 
| April 17 | Rough Draft Application Note | Work on App Note and presentation and finalize README |Work on App Note and presentation and finalize README |Work on App Note and presentation and finalize README |Work on App Note and presentation and finalize README |
| April 24 | Final Presentation | Practice presentation | Practice presentation | Practice presentation | Practice presentation | 



  



