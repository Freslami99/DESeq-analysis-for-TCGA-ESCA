# DESeq-analysis-for-TCGA-ESCA
Differential gene-expression analysis of TCGA Esophageal cancer (ESCA): Tumor versus solid normal tissue in R studio
DESeq analysis for TCGA-ESCA dataset in R Studio using GDCRNATools package.
The main question is: which genes are significantly differentially expressed between tumor and normal tissues. 
In which biological pathways are these genes enriched?
Which genes are significantly associate with overall survival in patients with esophageal cancer?

1.	Download and filter RNAseq and miRNA data 
Dataset for RNAseq and MIRseq are “downloaded” from The Cancer Genome Atlas (TCGA) database.
ID the project with “parse” and “filter” for duplications in samples.
2.	Merge and normalize
Merge raw counts data that is downloaded from GDC to a single expression matrix.
Normalize raw counts by voom in limma. Counts are different in each sample based on the amount of tissue used to extract RNA. Normalizing counts will make them comparable to each other.
3.	Differential gene expression analysis (DEG)
Counts will be analyzed according to their sample type: tumor vs normal tissue. Using gdcDEAnalysis
We can get report for all RNAs, protein coding RNA or long non-coding RNA to see how gene expression differs in two tissues (tumor vs normal)
4.	CE RNA Network
(Competing Endogenous RNA) To show the correlation between how a long non-coding RNA (lncRNA) affects the numbers of miRNAs and ultimately the amounts of mRNA and gene expression. Using gdcCEAnalysis and CeOutput, we get edges and nodes files which will be used in CytoScape to draw relations between lncRNA>miRNA>mRNA
5.	Enrichment analysis
gdcEnrich analyses pathways that are enriched for the target genes. Performs Gene Ontology (GO), Kyoto Encyclopedia of Genes and Genomes (KEGG) pathway and Disease Ontology (DO) enrichment analyses by clusterProfiler and DOSE packages. There are some new changes in the package that cannot read old ont = "DO" and should be adjusted (ont = "HDO") with gdcEnrichAnalysis
