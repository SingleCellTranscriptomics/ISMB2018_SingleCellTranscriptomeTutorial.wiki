Welcome to the ISMB2018_SingleCellTranscriptomeTutorial wiki!

## Presenters

```
Tyler Faits, Boston University, United States
Matan Hofree, Broad Institute, United States
Ayshwarya Subramanian, Broad Institute, United States
Alex Tsankov, Broad Institute, United States
```

## Overview
Single cell transcriptomics has emerged as a powerful tool to identify and interrogate novel cell types in homeostatic and perturbed states. Unlike bulk transcriptomics, single cell data provides resolution at the level of individual cells while working with much smaller quantities of RNA. As such, analysis of single cell RNA sequencing (scRNA-seq) data presents challenges of scale and technical noise, while providing the resolution necessary to pursue novel questions that earlier technologies did not allow.

The objective of the tutorial is to provide an overview of the laboratory and computational challenges involved in generating and analyzing scRNA-seq data. Participants will be introduced to popular molecular technologies for generating scRNA-seq data, and gain hands-on experience with existing software tools and computational methods for its analysis. The tutorial will briefly introduce approaches for preprocessing of scRNA-seq data, including demultiplexing, sequence alignment, and quality control. Then, starting from a cell x gene expression matrix, participants will learn standard methods to infer heterogeneity by identifying clusters of cells and perform analyses to assign cell identity and function. Participants will also be introduced to specialized analytical methods for exploring expression signatures of cell states, cellular differentiation trajectories, inference of cellular localization, and modern methods targeted towards better understanding of cancer biology. Analyses will be performed by executing commands in RStudio as well as leveraging newly developed point-and-click graphical R/Shiny interfaces.

The single cell toolkits that are the focus of this workshop include:

*  [Seurat](http://satijalab.org/seurat/) developed by [Rahul Satija and his group at New York Genome Center](https://satijalab.org/people/).
*  [SingleCellTK](https://compbiomed.github.io/sctk_docs/index.html) from [Evan Johnson and his group at Boston University](http://www.bumc.bu.edu/compbiomed/people/faculty/w-evan-johnson/).


## Audience
Familiarity with basic RNA-Seq data analysis and working knowledge of R.

## Requirements
The tutorial will utilize web/cloud-based computing infrastructure with all software preinstalled, such that the only user requirement will be a personal laptop with the Google Chrome web browser installed. From within the Chrome web browser, users will access RStudio and additional web-based utilities for computation.

## Schedule Overview
Time         |  Presenter |  Topic
:------------ | :----------: | :------------------------------------------------------------------------------ 
9:00-9:45 | Ayshwarya  | [Introduction - Single cell RNAseq what is it good for?](https://drive.google.com/file/d/1R7br_p1gxWlSSOYTWErXg3Hk4yT-JbKX/view?usp=sharing)
9:45-10:15 | Alex       | [Theory I - QC and basic analysis](https://github.com/SingleCellTranscriptomics/ISMB2018_SingleCellTranscriptomeTutorial/raw/master/slides/QC_and_basic_sc_analysis.pdf) 
10:15-11:00 | Ayshwarya  | Hands on 1 - Basic analyses of scRNA-seq data [--Rmd accessed within Rstudio --](https://github.com/SingleCellTranscriptomics/ISMB2018_SingleCellTranscriptomeTutorial/blob/master/src/single_cell_toolkit_lab.Rmd)
11:00-11:15 |	     | Coffee Break |
11:15-11:40 | Matan      | [Theory II - Batch correction, Pathway anaylsis, Diffusion Maps](https://github.com/SingleCellTranscriptomics/ISMB2018_SingleCellTranscriptomeTutorial/raw/master/slides/ISMB2018_scRNAseq_tutorial_theory2_v3.pdf) 
11:40-12:10 | Ayshwarya, Matan	     | Hands on 2 - Cell-type assignment, Diffusion Maps [--Rmd accessed within Rstudio --](https://github.com/SingleCellTranscriptomics/ISMB2018_SingleCellTranscriptomeTutorial/blob/master/src/single_cell_toolkit_lab.Rmd)
12:10-12:40 | Tyler      | [Interactive tools for visualization and analysis of scRNA-seq](https://compbiomed.github.io/sctk_docs/articles/v01-Introduction_to_singleCellTK.html#interactive-analysis) 
12:40-1:00 |	Matan  | Specialized scRNA-seq applications, learning more, available resources, data repositories, etc


## Instructions for Hands-on Rstudio Practicals

All registered participants will be given a unique number on a stickie tab.  

Access your corresponding Rstudio instance from within your web browser (Google Chrome required) at:

    http://35.168.111.32:PortNumber

The PortNumber value you use should be 10000 + 'stickie tab number'.

For example, if your stickie tab number is 61, you would visit:  http://35.168.111.32:10061

The user/pass will be provided on-site.

## Running the workshop on your own with a local installation

After the workshop is over, you can revisit this at any time by running it all locally.  

Instructions are available [here](ismb_sc_2018_ws_standalone)


 