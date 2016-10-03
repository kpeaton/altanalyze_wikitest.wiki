Multiple algorithms are available in AltAnalyze to identify individual features (for exon-sensitive platforms (EP)) or reciprocal probe sets (exon-exon junction platforms (JP)) that are differentially regulated relative to gene expression changes. These include the splicing index method (EP & JP), FIRMA (EP & JP), MiDAS (EP & JP), ASPIRE (JP) and Linear Regression (JP). For junction sensitive platforms (RNA-Seq and junction arrays), single feature analyses (e.g., splicing-index) are performed immediately after reciprocal junction analyses (e.g., ASPIRE) on the same list of expressed features. This allows the user to examine alternative exons predicted by pairs of reciprocal junctions in addition to those predicted by a single regulated exons/junctions (JP). In addition to these statistical methods, several novel methods are used to predict which alternative proteins correspond to a regulated exon, which protein domain/features differ between these and which RNA regulatory sequences differ between the associated transcripts (e.g., miR-BS).

# Default Methods

The default options are stored in external text files in the folder “Config” as “defaults-expr.txt”, “defaults-alt_exon.txt”, and “defaults-funct.txt”.

| --------------------- | ------------------------------------------------------ |
| defaults-expr.txt     | Default expression analysis options (Figure 2.4)       |
| defaults-alt_exon.txt | Default alternative exon analysis options (Figure 2.5) |
| defaults-funct.txt    | Default functional analysis options (Figure 2.5)       |

These options correspond to those found in the configuration file “options.txt”. The user is welcome to modify the defaults and theoretically even the options in the “options.txt” file, however, care is required to ensure that these options are supported the by the program. Since AltAnalyze is an open-source program, it is feasible for the user to add new species and array support or to do so with AltAnalyze support. The default algorithms for the currently supported arrays are as follows:

| Exon/Gene        | splicing-index (score > 2 and t-test p<0.05), no MiDAS |
| Junction/RNA-Seq | ASPIRE (score > 0.2 and permute p<0.05)                |
| 3’ array         | NA                                                     |

# Algorithm Descriptions

# Probe set Filtering

# Constitutive and gene expression calculation

# Alternative Splicing Prediction

# Protein/RNA Inference Analysis

# Gene Annotation Assignment