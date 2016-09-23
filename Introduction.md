# Program Description

AltAnalyze [http://altanalyze.org](http://altanalyze.org) is a freely available, easy-to-use, cross-platform application for the end-to-end analysis of **microarray**, **RNA-Seq**, proteomic, metabolomic and other quantitative datasets. These analyses include QC, gene-expression summarization, **alternative exon/junction identification**, expression clustering, **single-cell analysis**, PCA, network analysis, cell type and sample classification, alternative exon visualization, batch effects removal, ID-mapping, Venn diagram analysis, pathway/TF target enrichment and pathway visualization. For splicing-sensitive platforms (RNA-Seq and Affymetrix Exon, Gene and Junction arrays), AltAnalyze specializes in evaluating changes in protein sequence, domain composition, and microRNA targeting that result from differential isoform expression. To do this, AltAnalyze associates user sequence-level changes in exon or junction expression that lead to the alternative expression of associated mRNAs. This software requires no advanced knowledge of bioinformatics programs or scripting.  Once the analysis is complete, a user-friendly **Results Viewer** can be run as an independent program or directly from AltAnalyze. As input from RNA-Seq experiments, AltAnalyze accepts **raw RNA sequence** files, **aligned BAM** files, genomic **aligned exons and junctions** from several external packages, or previously **normalized expression values**. For Affymetrix analyses, all that is required are your microarray files or a list of regulated probe sets along with some simple descriptions of the conditions that you’re analyzing. Step-by-step tutorials are available from our support site at [http://altanalyze.org](http://www.altanalyze.org).

AltAnalyze is composed of a set of modules designed to (A) summarize, organize and filter exon and junction-level data; (B) annotate and calculate statistics for differential gene expression, (C) calculate scores for alternative splicing (AS), alternative promoter selection (APS) or alternative 3’ end-processing; (D) annotate regulated alternative exon events (e.g., mutually-exclusive splicing); and (E) assess downstream predicted functional consequences at the level of protein domains, microRNA binding sites (miR-BS) and biological pathways. The resulting data will be a series of text files (results and over-representation analyses) that you can directly open in a computer spreadsheet program for analysis and filtering (Figure 1.1). Graphical QC plots, hierarchical clustering heatmaps, PCA, network diagrams, exon expression graphs and pathway diagrams are also produced. In addition, export files are created for the Cytoscape (1) program DomainGraph (**BROKEN LINK**) to graphically view domain and miR-BS exon alignments and AltAnalyze statistics, however, these can now also be viewed in AltAnalyze directly through the AltAnalyze Viewer using a new tools called Subgene Viewer.

***
![](http://www.altanalyze.org/help_files/imageNew004.gif)

**Figure 1.1. AltAnalyze Overview.** Simplified graphic illustration of the analysis steps and output files produced by AltAnalyze. All of these results can be easily browsed from using the **AltAnalyze Results Viewer**.
***
Alternative exon analysis is currently compatible with the RNA-Seq unaligned and aligned exon and junction data, Affymetrix Exon 1.0 ST, Affymetrix Gene 1.0 ST, Affymetrix HJAY, HTA2.0, MJAY, hGLUE, HTA2.0 arrays and the custom exon-junction Affymetrix AltMouse A array, however, data from **other platforms** can be imported if supplied in BED format for over 50 species (See [Pre-Processing, External Files and Applications](Introduction#pre-processing-external-files-and-applications)).  Analysis of these and conventional Affymetrix microarrays is supported for array normalization (**RMA**), batch effects removal (**combat**), calculation of array group statistics, dataset annotation and pathway over-representation analysis. For non-Affymetrix arrays, all these steps are supported with exception to array normalization.

# Updates

For past and current updates, see [Update History](UpdateHistory) and [News](News).

# Implementation

# Requirements

# Installation

# Pre-Processing, External Files and Applications

# Help with AltAnalyze