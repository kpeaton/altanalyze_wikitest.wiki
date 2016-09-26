# Where to Save Input Expression Files?

When performing analyses in AltAnalyze, the user needs to store all of their Affymetrix CEL files or sequence alignment count files (BED or TAB) in one directory. This directory can be placed anywhere on your computer and will be later selected in AltAnalyze. Example files are available for [Affymetrix Exon Array Data](ftp://ftp.ncbi.nih.gov/pub/geo/DATA/supplementary/series/GSE13297/GSE13297_RAW.tar) and [BED and TAB Files](RNASeq_sample_data). Extract any downloaded TAR and/or GZIP compressed files prior to analysis.

For Affymetrix array analyses, if the user has already run normalization on their CEL files outside of AltAnalyze or have downloaded already analyzed expression data from another source, you can save the expression and DABG p-value file (optional) anywhere on your computer. These files should be tab delimited text files that only consist of probe sets, expression values and headers for each column. Example files can be downloaded [here](http://AltAnalyze.org/normalized_hESC_differentiation.zip).

If beginning with a tabular expression file, simply save this file to an accessible file location and create an appropriate output directory, prior to starting AltAnalyze. If using the command-line for analysis, you will need to create you groups and comps files prior to calling AltAnalyze as described (see [Groups and Comparisons](GroupsAndComps) and [Creating Groups and Comparisons](ManualGroupsCompsCreation)).

# Running AltAnalyze from the Graphical User Interface

# Running AltAnalyze from the Command-Line

# AltAnalyze Analysis Options

# Overview of Analysis Results

# Additional à la carte Analyses

# AltAnalyze Results Viewer