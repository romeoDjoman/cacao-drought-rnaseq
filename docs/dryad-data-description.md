# The cacao gene atlas: A transcriptome developmental atlas reveals highly tissue-specific and dynamically-regulated gene networks in Theobroma cacao L

## Description of the Data and file structure

1. The first row lists all tissues, replicates and time points for each sample. The first column lists each cacao gene that was detected. All other cells contain the number of transcripts that were mapped for each gene/sample combination.
2. CPM counts are normalized by counts per million, they are used on the BAR website
3. To compare values in the gene expression matrix with the BAR website, be sure to use the CPM read counts
4. Fractional reads are unnormalized raw reads to be used for downsteam analysis such as DESeq2, do not compare these counts with the counts on BAR
5. Genotype of the tissue is indicated in the metadata, the data was mapped to multiple genomes which may differ from the genotype of the tissue
6. Ex: CCN51 tissues were mapped to the CCN51 genome AND SCA6 genome
7. The Leaf Development and Leaf Infection atlases were mapped to the Criollo v2.0 genome
8. Note that gene accession numbers for identical genes are different across the different assemblies
9. To determine identical genes across assemblies, a reciprocal BLAST must be performed or reference additional file 11.

## Sharing/access Information

Links to other publicly accessible locations of the data:
NCBI Master Bioproject Guiltinan-Maximova Lab: [https://www.ncbi.nlm.nih.gov/bioproject/936437](https://www.ncbi.nlm.nih.gov/bioproject/936437)

The Cacao SCA eFP Browser is at  [https://bar.utoronto.ca/efp_cacao_sca/cgi-bin/efpWeb.cgi](https://bar.utoronto.ca/efp_cacao_sca/cgi-bin/efpWeb.cgi)  

The Cacao CCN eFP Browser is at [https://bar.utoronto.ca/efp_cacao_ccn/cgi-bin/efpWeb.cgi](https://bar.utoronto.ca/efp_cacao_ccn/cgi-bin/efpWeb.cgi)  

The Cacao TC eFP Browser is at  [https://bar.utoronto.ca/efp_cacao_tc/cgi-bin/efpWeb.cgi](https://bar.utoronto.ca/efp_cacao_tc/cgi-bin/efpWeb.cgi)

[Was](https://www.ncbi.nlm.nih.gov/bioproject/936437Was) data derived from another source? No
If yes, list source(s) Original data produced in the Guiltinan-Maximova lab at Penn State.