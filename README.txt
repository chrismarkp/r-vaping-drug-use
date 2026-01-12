Introduction
This readme file will  give instructions on how to install the R software and necessary R packages to run the codes, the order in which the codes should be run and the datasets required.

Installation of Software
1. To install R go to https://www.r-project.org/ and click the ‘download R’  link.
2. Once you have downloaded the appropriate file for your operating system (Mac Os, Windows, Linux, etc.), go through the installation process.

Required libraries
For the data analysis and cleaning, you will need the following packages in RStudio.
	1. tidyverse
	2. Rmisc
	3. scales
	4. patchwork
	5. stargazer
	6. vtable

If this is the first time you will be using these packages, you will have to install it first. To install packages run the following code.

install.packages(“[insert package name here]”)

Example:
To install “tidyverse” package, run the code 
install.packages(“tidyverse”)

Required Datasets
For the files, you will need the attached datasets in the zipfile. They were sourced from the CDC website and converted over to CSVs by me.

Getting Started
	1. Make sure the datasets are saved in the same subfolder as your RMarkdown file.
	2. Running the Data cleaning and merging file before the blog post file is necessary for the blog post file to work.

Code Execution
1. If you want to run the entire script at once, click the ‘Run All’ button from the ‘Run’ Tab located at the top-right of the screen.
2. If you only want to run a particular code chunk, make sure that you have ran all code chunks written before it. In short, you want to run the codes written at the the very top first and then move sequentially to the one written at bottom.
3. Sometimes the code will crash when run multiple times, just go to 'Run All' and select 'Restart R and run all chunks'.