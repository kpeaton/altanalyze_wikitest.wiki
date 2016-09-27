# Where to Save Input Expression Files?

When performing analyses in AltAnalyze, the user needs to store all of their Affymetrix CEL files or sequence alignment count files (BED or TAB) in one directory. This directory can be placed anywhere on your computer and will be later selected in AltAnalyze. Example files are available for [Affymetrix Exon Array Data](ftp://ftp.ncbi.nih.gov/pub/geo/DATA/supplementary/series/GSE13297/GSE13297_RAW.tar) and [BED and TAB Files](RNASeq_sample_data). Extract any downloaded TAR and/or GZIP compressed files prior to analysis.

For Affymetrix array analyses, if the user has already run normalization on their CEL files outside of AltAnalyze or have downloaded already analyzed expression data from another source, you can save the expression and DABG p-value file (optional) anywhere on your computer. These files should be tab delimited text files that only consist of probe sets, expression values and headers for each column. Example files can be downloaded [here](http://AltAnalyze.org/normalized_hESC_differentiation.zip).

If beginning with a tabular expression file, simply save this file to an accessible file location and create an appropriate output directory, prior to starting AltAnalyze. If using the command-line for analysis, you will need to create you groups and comps files prior to calling AltAnalyze as described (see [Groups and Comparisons](GroupsAndComps) and [Creating Groups and Comparisons](ManualGroupsCompsCreation)).

# Running AltAnalyze from the Graphical User Interface

## Windows and Mac Directions

Once you have saved your BAM, FASTQ, BED, TAB, CEL, TXT or normalized expression value files to a single directory on your computer, open the AltAnalyze application folder and double-click on the executable file named “AltAnalyze.exe” (Windows) or “AltAnalyze” (Mac). This will open a set of user interface windows where you will be presented with a series of program options (see following sections). These compiled versions of AltAnalyze can also be run via a command-line to run remotely or as headless processes (see [Running AltAnalyze from the Command-Line](RunningAltAnalyze#running-altanalyze-from-the-command-line)). Once the analysis is complete, you can open the other application **AltAnalyzeViewer** to easily browse your results, rather than navigate the result files stored on your computer (see the ViewerManual for details or [Interactive Results Viewer](https://code.google.com/p/altanalyze/wiki/InteractiveResultsViewer)(OLD LINK?)).

## Unix/Linux and Source Code Directions

On Linux, download the Linux executable and python source code archive version of AltAnalyze. To run the compiled version, double-click the executable file named “AltAnalyze” or open this file from command-line (./AltAnalyze). These compiled versions of AltAnalyze can also be run via a command-line to run remotely or as headless processes (see [Running AltAnalyze from the Command-Line](RunningAltAnalyze#running-altanalyze-from-the-command-line)). If this file is not compatible with your configuration, you should download the Python source-code version instead. Start AltAnalyze by opening a terminal window and changing directories to the AltAnalyze main program (e.g. “cd AltAnalyze_v.2.X.X” from the program parent directory). Once in this directory, typing “python AltAnalyze.py” in the terminal window will begin to run AltAnalyze (you should see the AltAnalyze main menu within a matter of seconds). Prior to running, you will likely wish to install dependencies required for visualization and advanced analyses. To do so, see the instructions [here](StandAloneDependencies).

## AltAnalyze Graphical Interface Options

There are many options in AltAnalyze, which allow the user to customize their output, the types of analyses they run and the stringency of those analyses. The following sections show the sequential steps involved in running and navigating AltAnalyze. For detailed descriptions of each option, see [AltAnalyze Analysis Options](RunningAltAnalyze#altanalyze-analysis-options). Interactive tutorials for different analyses are provided from the AltAnalyze website. ***Please note: if you will be using AltAnalyze on a machine that does NOT have internet access, follow instructions 1-5 below on an online machine and then copy the AltAnalyze program directory to an offline machine.***

***

1. **Introduction window** – Upon opening AltAnalyze, the user is presented with the AltAnalyze splash screen and additional information. To directly open the AltAnalyze download page, follow the hyperlink under “About AltAnalyze”, otherwise select “Begin Analysis”.

    ![](introGUI.gif)
    ***

2. **Species database installation** – The first time AltAnalyze is used, the user will be prompted to download one or more species database (requires internet connection). Independent of the data source (e.g., RNASeq or array type) you are analyzing, select a species and continue. The user can select from different versions of Ensembl. If your species is not present, select the button **Add New Species**. Selecting the option **Download/update all gene-set analysis databases** will additionally download GO-Elite annotation databases needed for performing a wide-array of biological enrichment analyses (pathways, ontologies, TF-targets, miR-targets, cellular biomarkers) and network visualization analyses.

    ![](databaseGUI.jpg)
    ***

3. **Select species and platform** – Next, the user must select a species, array vendor or data type and platform for analysis ([Figure 2.1](RunningAltAnalyze#figure-21)). Array vendors include Affymetrix, Illumina, Agilent and Codelink. The data type, **Other ID** can be selected if loading non-normalized or normalized values from a different data source (select ID type under Select Platform). This applies also to RNA-Seq normalized gene values from a different workflow, such Cufflinks, eXpress or RSEM. In these cases, match the input ID type (e.g., Symbol, Ensembl) under Select Platform. If multiple database versions have been downloaded, the user will also be able to select a version pull-down menu. After selecting these options click **Continue**.

    ### Figure 2.1
    ![](speciesPlatformGUI.jpg)

     **Select a species and vendor or data type for analysis:** (Left) Options for selecting currently supported species, array vendors or data types (RNASeq). Select the check box to download the latest AltAnalyze gene and exon databases.
    ***

4. **Select analysis option** – In this window, the user must select the type data being analyzed. There are four main types of data: 1) FASTQ, BAM, BED, CEL or Feature Extraction files, 2) Expression files (normalized or read counts), 3) AltAnalyze filtered files and 4) results from third-party applications (Annotate External Results). Alternatively, the user can open the Interactive Results Viewer or perform **Additional Analyses**. Processing of CEL files will produce the two file types (expression and DABG), while processing of BED files will produce a file of exon and/or junction counts. Processing of Expression files, allows the user to select tab-delimited text files where the data has already been processed (e.g. RMA or read counts), which will also produce AltAnalyze filtered files. AltAnalyze filtered files are written for any splicing array analysis (not for gene expression only arrays).  These later files allow the user to directly perform splicing analyses, without performing the previous steps. The AltAnalyze filtered files are stored to the folder “AltExpression” under the appropriate array and species directories in the user output folder. Since CEL file normalization and array filtering and summarization can take a considerable amount of time (depending on the number of arrays), if re-performing an alternative exon analysis with different parameters, it is recommended that the user select the **Process Expression file** or **Process AltAnalyze filtered**, depending on which options the user wants to change. Users can also import lists of regulated probe sets with statistics obtained from a third-party application (e.g., JETTA) other than AltAnalyze using the **Annotate External Results** option. In addition, expression clustering, pathway visualization, pathway enrichment and lineage classification can be independently run on a user expression file using the option **Additional Analyses**.

    ### Figure 2.2
    ![](analysisOptionsGUI.png)

    **Select the analysis type:** Options available for the select species and array or data type. AltAnalyze filtered is only available for alternative exon analyses.
    ***

5. **Processing CEL, feature extraction or exon/junction files** - If you selected the first option from "Main Dataset Parameters", you will be presented with a new window for selecting the location of your CEL/FE/BED/TAB files and desired output directory. Clicking the "select folder" icon will allow you to browse your hard-drive to select the folder with these data files. You can double-check the correct directory is selected by looking at the adjacent text display. For Agilent Feature Extraction files, you will be presented with the option of selecting which channels or channel ratios to extract data from. For Affymetrix CEL files, this window will be followed by an indicator window that will automatically download the library and annotation files for that array. If the array type is unrecognized and you do not already have Affymetrix library files for your array (e.g. PGF or CDF), you will need to download these files from the Affymetrix website. To do so, select the link at the bottom left side of this window named "Download Library Files". Select the array type being analyzed from the web page and select the appropriate library files to download and extract to your computer (requires an Affymetrix username and password) ([Figure 2.3 Bottom](RunningAltAnalyze#figure-23)). For RNA-Seq data, the user selects the folder containing their exon and junction input files in either BED (e.g., TopHat) or TAB (BioScope) files. If the user is analyzing junction alignment results but does not have exon-level results, the user can build an annotation file for the program BEDTools, to derive these results from an available BAM file (e.g., produced by TopHat). To do this, select the option "Build exon coordinate bed to file obtain BAM file exon counts". Instead of running the full AltAnalyze pipeline, AltAnalyze will immediately produce the exon annotation file for BEDTools to the BAMtoBED folder in the user output directory. See [Building a Dataset Exon Database for BEDTools](BAMtoBED) for additional details.

    ### Figure 2.3
    ![](selectFilesGUI.png)

    **Select folder and file locations:** (Top) Pre-built BED or TAB files are currently required to run AltAnalyze on RNA-Seq data. To properly run RMA using the APT software (included with AltAnalyze), the user must select a valid folder containing CEL files. (Bottom) The first time you analyze a certain type of array you will be prompted to download a library file(s) for that array. For some arrays, you will be prompted for AltAnalyze to download these plus annotation files for you. Otherwise, you will be prompted by the program for such files.
    ***

6. **Summarizing gene data and filtering for expression** – After obtaining summary read counts or normalized CEL expression values, a number of options are available for summarizing gene level expression data, filtering out RNA-Seq reads and probe sets prior to alternative exon analysis and performing additional automated analyses ([Figure 2.4](RunningAltAnalyze#figure-24)). Selection of a comparison group test statistic, allows the user to calculate a p-value for gene expression and splicing analyses based on different tests (e.g., paired versus unpaired t-test). Batch-effect correction can be optionally performed with the [combat library](https://github.com/brentp/combat.py). For applicable platforms, the option to perform quantile normalization is also provided here. For Affymetrix splicing arrays, AltAnalyze calculates a “gene-expression” value based on the mean expression of all “core” (Affymetrix core probe sets and those aligning to known transcript exons) or “constitutive” (probe sets aligning to those exon regions most common among all transcripts) probe sets that have a mean DABG p-value less than and a mean expression value greater the user indicated thresholds for each gene. The same methods are used for RNA-Seq exon or junction counts, using the same Ensembl and UCSC combined constitutive evidence. Rather than observed counts, RPKM normalized counts are selected by default, with counts as an alternative options (see [Algorithm Descriptions](Algorithms#algorithm-descriptions)). These values are used to report predicted gene expression changes (independent of alternative splicing) for all user-defined comparisons (see following section). In addition, fold changes and ttest p-values are calculated for each of these group comparisons. These statistics along with several types of gene annotations exported to a file in the folder “ExpressionOutput” in the user-defined results directory. Along with this tab-delimited text file, a similar file with those values most appropriate for import into the pathway analysis program GenMAPP will also be produced ([Figure 5.1](SoftwareInfrastructure#figure-51)). For splicing analyses, RNA-Seq reads or probe sets with user defined splicing cutoffs (expression and DABG p-values) will be retained for further analysis (see [ExpressionBuilder Module](SoftwareInfrastructure#expressionbuilder-module)). Other analyses, such as QC, PCA, hierarchical clustering (significant genes and outliers), prediction of which cell lineages are detected and pathway analysis are also automatically run using these options. If the user selects no for any these, they can be run again later using the **Additional Analyses** option from the **Select Analysis Method** menu.

    ### Figure 2.4
    ![](summarizationOptionsGUI.png)

    **Select summarization and filtering options:** Users are presented with options for filtering RNA-Seq reads or probe sets for alternative exon analyses (DAGB and mean group expression) and options for how to derive gene expression values.
    ***

7. **Select alternative exon analysis parameters:** – If using a junction (RNA-Seq or junction array) or exon-sensitive array (e.g., Human Affymetrix Exon 1.0 or Gene 1.0 ST), the user will be presented with specific options for that platform ([Figure 2.5](RunningAltAnalyze#figure-25)). These options include alternative exon analysis methods, statistical thresholds, and options for additional analyses (e.g., MiDAS), however, the default options are typically recommended. Users can also choose whether to analyze biological groups as pairwise group comparisons, comparison of all groups to each other or both. These include combining values for exon-inclusion junctions and restricting an analysis to a conservative set of Affymetrix probe sets (e.g., **core**) and changing the threshold of splicing statistics. Note: that AltAnalyze’s **core** includes any probe set associated with a known exon. When complete, the user can select “Continue” in AltAnalyze to incorporate these statistics into the analysis.

    ### Figure 2.5
    ![](exonAnalysisParametersGUI.png)

    **Select summarization and filtering options:** Splicing analysis options for (Left) RNA-Seq or junction arrays and (Right) exon arrays (e.g., Exon 1.0 and gene 1.0).
    ***

8. **Assigning groups to samples** – When analyzing a dataset for the first time, the user will need to establish which samples correspond to which groups. Type in the name of the group adjacent to each sample name from in your dataset ([Figure 2.6 Left](RunningAltAnalyze#figure-26)). When selecting batch-effect correction (**combat**), an additional menu similar to the group annotation will appear afterwards asking the user to enter the batch effect for each one. For **single-cell datasets** or other datasets where you wish to predict de novo groups, select the **Run de novo cluster prediction (ICGS) to discover groups** option to discover clustered sample groups for further analysis in AltAnalyze (see Step #11 below and [Algorithm Descriptions](Algorithms#algorithm-descriptions) for details.)

    ### Figure 2.6
    ![](groupComparisonGUI.png)

    **Establish groups and comparisons:** (Left) Enter a name for each group for all samples. Optionally, select “Predict Groups from Unknown Sample Types” to predict groups. (Right) Enter all group comparisons for any possible pairwise group comparisons (in this case there is only one). These relationships can be created in advance in a spreadsheet program for command-line analysis in AltAnalyze or for large sample datasets. For more details see [Creating Groups and Comparisons](ManualGroupsCompsCreation).
    ***

9. **Establishing comparisons between groups** – Once sample-to-group relationships are added, the user can list which comparisons they wish to be performed ([Figure 2.6 Right](RunningAltAnalyze#figure-26)). For splicing and non-splicing arrays, folds and p-values will be calculated for each comparison for the gene expression summary file. For RNA-Seq read or splicing arrays, each comparison will be run in AltAnalyze to identify alternative exons. Thus, the more pairwise comparisons the longer the analysis. If the user designates to compare “all groups” and not designate a pairwise comparison, this window will not be displayed.

10. **AltAnalyze status window** - While the AltAnalyze program is running, several intermediate results files will be created, including probe set or RNA-Seq read, gene and dataset level summaries (see [AltAnalyze Analysis Options](RunningAltAnalyze#altanalyze-analysis-options)). The results window ([Figure 2.7](RunningAltAnalyze#figure-27)) will indicate the progress of each analysis as it is running. When finished, AltAnalyze will prompt the user that the analysis is finished and a new “Continue” button will appear. A summary of results appears containing a basic summary of results from the analysis. This window contains buttons that will open the folder containing the results and suggestions for downstream interpretation and analysis. Selecting the button “Start DomainGraph in Cytoscape” will allow the user to directly open a bundled version of Cytoscape and DomainGraph (see [Analysis of AltAnalyze Results DomainGraph](ResultsAnalysis)). In addition to viewing the program report, this information is written to a time-stamped log text file in the user-defined output directory.

    ### Figure 2.7
    ![](statusGUI.jpg)

    **AltAnalyze status:** The AltAnalyze status window will appear once all user options are defined. Analysis run-time will depend on the number of samples, comparisons and array type. (Top) Gene expression analysis results are shown for Affymetrix array data (alternative exon analysis omitted). Links to data plots (PNG files) are shown for the default selected QC, clustering and lineage analyses. (Bottom) Summary of alternative exon results is shown for an exon or junction-sensitive platform. By selecting the option **Start DomainGraph in Cytoscape**, users can immediately proceed to results visualization in DomainGraph at the level of transcripts, proteins, domains, exons and microRNA binding sites.
    ***

11. **Analyze ontologies and pathways with GO-Elite** – If the user selects this option during the analysis or following, they will be presented with a number of options for filtering their expression data to identify significant regulated genes, perform pathway, ontology or gene-set over-representation analyses and filter/prune the subsequent results. Selecting to visualize WikiPathways may significant time to the analysis. Regulated alternative exons will also be analyzed using GO-Elite. A similar summary results window as above will also appear with the GO-Elite WikiPathways and Gene Ontology results ([Figure 2.8](RunningAltAnalyze#figure-28)). For additional information, see [http://genmapp.org/go_elite](http://genmapp.org/go_elite).

    ### Figure 2.8
    ![](GOEliteGUI.png)

    **Perform pathway over-representation analysis:** (Left) Options to analyze both differentially expressed and alternative expressed genes from AltAnalyze summary statistics. Options include how stringent the gene expression statistics are, whether or not to visualize pathways and methods for redundancy filtering between Gene Ontology (GO) terms from the program GO-Elite. Additional ontologies (Disease, Phenotype), pathways (KEGG, PathwayCommons) and gene-sets (e.g., BioMarkers, transcription factor targets) can be updated and analyzed. (Right) Results are reported for GO and WikiPathways are reported when the user runs GO-Elite after the primary analysis.
    ***

12. **Predict groups from unknown populations (ICGS)** – When a priori sample groups are unknown, such as with **Single-Cell RNA-Seq analyses**, it is recommended that the user discover sample groups clustered based on highly distinct gene or alternative isoform expression patterns. This can be accomplished by selecting the **Run de novo cluster prediction (ICGS) to discover groups** option from the Group selection menu. This menu implements a robust algorithm for iteratively filtering, correlating and clustering the data to find coherent gene expression patterns that can inform which sample groups are present. Iterative Clustering and Guide-gene Selection (ICGS) identifies the predominant correlated expression patterns from a given gene or splicing dataset to identify predominant, rare and transitional cell or tissue states. The resulting menu ([Figure 2.9](RunningAltAnalyze#figure-29)), will present the user with options for filtering their dataset (RNA-Seq or other input datasets), based on the maximal non-log expression for each row (Gene TPM or RPKM filer cutoff), number of associated reads for each gene (if applicable, otherwise set equal to the above), minimum required fold change difference between the minimum and maximum expressed samples for each gene and associated number of samples for this comparison, correlation threshold between genes for identification of coherent gene set clusters, which features to evaluate (gene, alternative exons, or both) and which gene sets to optionally build off. Although designed for RNA-Seq, any datasets can be analyzed with these menu options. The results will be presented in the form of clustered heatmaps, from which you can select from different options. Each heatmap will have somewhat distinct sample clusters from which you can select to perform the conventional AltAnalyze comparison analysis workflows, using the parameters established in the prior menu options. As results can vary based on the clustering algorithm used, we recommend that you have R installed on your computer (not required), to use the HOPACH clustering algorithm which provides improved results. For Windows operating systems, R is now included with the binary version of AltAnalyze. Additional information on ICGS and video tutorials can be found [here](http://altanalyze.org/ICGS.html).

    ### Figure 2.9
    ![](ICGSGUI.png)

    **Iterative clustering and guide-gene selection (ICGS):** (Left) Available options for unsupervised and supervised identification of differentially regulated gene or splicing sets and associated sample populations from the ICGS menu. Analysis options include the selection of specific pathways from which to correlate to all other genes to build coherent gene clusters (supervised analysis), removal of cell-cycle effects and initial filtering and correlation parameters. (Right) Resulting hierarchically clustered results from which to select from for further downstream comparison analyses in AltAnalyze. Selection of each icon will preview the entire cluster (specific genes can be identified from the resulting files saved in the ICGS directory). Cluster options can be selected from the top pull-down menu for further comparison analyses.
    ***

## AltAnalyze Viewer

AltAnalyze is now distributed with an integrated application called the AltAnalyze Viewer which allows users to immediately and interactively navigate the results from an AltAnalyze workflow analysis (Section 2.2 (LINK?)). This viewer allows the users to navigate all heatmap images, networks, colored pathways, quality control plots and result tables. In addition, various interactive plots can be called from this viewer using built-in AltAnalyze functions, including heatmaps, PCA, SashimiPlots, Domain and exon expression plots ([Figure 2.10](RunningAltAnalyze#figure-210)). Tables themselves can be interactively searched for genes and expression data plotted. An example use of the viewer is shown [here](https://www.youtube.com/watch?v=JNA087qBZsc).

### Figure 2.10
![](AltAnalyzeViewerGUI.png)

**AltExon Viewer application:** The AltAnalyze exon viewer can be initiated from by selecting the executable from the AltAnalyze program folder or through the AltAnalyze main menu. Selection of various interactive splicing plots in the AltAnalyze Viewer from an ASPIRE splicing result table view (right click option).
***

## Additional Analysis Options

Many of the analysis tools present in AltAnalyze can be run independent of the above described workflows on user input text files. The input text files are either a table of log2 expression values, fold-changes or identifiers for over-representation analysis in GO-Elite. The options are available from the menu **Additional Analyses** from the menu **Select Analysis Methods** ([Figure 2.11](RunningAltAnalyze#figure-211)) as well as from the command-line. In addition to the below overviews, more information on these methods and available options can be found in [Overview of Analysis Results](RunningAltAnalyze#overview-of-analysis-results) and [Additional à la carte Analyses](RunningAltAnalyze#additional-à-la-carte-analyses).

### Figure 2.11
![](AdditionalAnalysesGUI.png)

**Additional analysis options:** Analyses that can be run on any properly formatted user data. This includes pathway over-representation, visualization, hierarchical clustering, principal component, lineage analysis, network visualization, alternative exon graphs, Venn diagrams, identifier translation and file merging options.
***

1. **Pathway Enrichment** – Performs GO-Elite analysis as described in the previous section on any existing directory of input and denominator identifiers. This method runs GO-Elite independent of other AltAnalyze functions. In addition to saving lists of enriched biological categories, this tool produced hierarchically clustered heatmaps of enriched terms between input ID lists along with network graphs displaying interactions between genes and enriched pathways, ontology terms or gene sets. When the pathway visualization option is also selected, all enriched WikiPathways will also be exported as colored PDF and PNG images. If selecting already produced GO-Elite inputs produced by AltAnalyze, see the folder **GO-Elite/input** in the AltAnalyze results folder.
<br>
<br>
2. **Pathway Visualization** – Using the same GO-Elite input files, the user can select any current WikiPathway and visualize log2 fold changes on the selected pathway through the AltAnalyze user interface. The input file must have three columns (ID, SystemCode, FoldChange). Images will be saved as PNG and PDF files to the same directory as the input file ([Figure 2.12](RunningAltAnalyze#figure-212)). When running from source-code, ensure that the python packages **lxml** and **requests** are installed (see [Installation](Introduction#installation)).

    ### Figure 2.12
    ![](WikiPathwaysGUI.jpg)

    **Visualize WikiPathways in AltAnalyze:** Users can select pathways to visualize their GO-Elite input files upon for any WikiPathway. (Left) The selection window opened from the Additional Analyses menu and (Right) an example visualized pathway is shown. Default red = positive values, blue = negative values.
    ***

# Running AltAnalyze from the Command-Line

# AltAnalyze Analysis Options

# Overview of Analysis Results

# Additional à la carte Analyses

# AltAnalyze Results Viewer