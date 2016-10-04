# Splicing Annotations and Protein Associations

A number of annotation files are built prior to running AltAnalyze that are necessary for:

1. Organizing exons and introns from discrete transcripts into consistently ordered sequence blocks (`UCSCImport.py` and `EnsemblImport.py`).

2. Identifying which exons and introns align to alternative annotations (`alignToKnownAlt.py` and `EnsemblImport.py`).

3. Identifying exons and junctions with likely constitutive annotations (`EnsemblImport.py`).

4. Identifying which probe sets align to which exons and introns (`ExonArrayEnsemblRules.py`).

5. Extracting out protein sequences with functional annotations (`ExtractUniProtFunctAnnot.py` and `EnsemblSQL.py`).

6. Identifying features that overlap with microRNA binding sites (`MatchMiRTargetPredictions.py` and `ExonSeqModule.py`).

7. Matching feature genomic coordinates to cDNA exon coordinates and identify the optimal matching and non-matching mRNA/protein for each feature (`IdentifyAltIsoforms.py`).

8. Identifying features that overlap with protein domains and UniProt motifs (`ExonAnalyze_module.py` and `FeatureAlignment.py`)

    These annotation files are necessary for all exon and junction analyses. Junction analyses further require:

9. Matching reciprocal junctions to annotated exons or introns (`JunctionArray.py`, `EnsemblImport.py` and `JunctionArrayEnsemblRules.py`), creating a file analogous to (4) above.

10. Matching reciprocal junction sequence to microRNA binding sites (`JunctionSeqSearch.py`), creating a file analogous to (6) above.

11. Matching junction sequence to cDNA sequences (`mRNASeqAlign.py`), prior to identification of optimal matching and non-matching mRNA/proteins (`IdentifyAltIsoforms.py`).

With the creation/update of these files, the user is ready to perform alternative exon analyses for the selected species and platform. Since many of these analyses utilize genomic coordinate alignment as opposed to direct sequence comparison, it is import to ensure that all files were derived from the same genomic assembly.

***Note: Although all necessary files are available with the AltAnalyze program at installation and some files can be updated automatically from the AltAnalyze server, users can use these programs to adjust the content of these files, use the output for alternative analyses, or create custom databases for currently unsupported species.***

# Building Ensembl-Exon Associations

# Extracting UniProt Protein Domain Annotations Overview

# Extracting Ensembl Protein Domain Annotations Overview

# Extracting microRNA Binding Annotations Overview

# Inferring Protein-Exon Associations Overview

# Required Files for Manual Update