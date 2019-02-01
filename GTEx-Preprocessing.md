## Required input files
The required input files are specified in `preprocess/gtex/DATA` file. Here is a list of the input files required and the corresponding variable name in parentheses:
* Imputed gzipped VCF file (`SRCVCF`)
* Lookup table for converting GTEx variant ids to standard rsids (`SRCLOOKUP`)
* RPKM file for the gene expression (`SRCRPKM`)
* Read counts for the gene expression (`SRCREAD`)
* Phenotype file (`SRCFILE`)
* GENCODE file (`GENCODEFILE`) **Note:** This is not distributed with GTEx

## Required softwares
* [HTSlib](http://www.htslib.org/)
* [VCFtools](https://vcftools.github.io/index.html)
* [PLINK 2.0](https://www.cog-genomics.org/plink/2.0/)
* Python (above 3.6)
* [gunzip](http://www.gzip.org/)

## How to run?
1. Specify the file paths of the GTEx source data in `preprocess/gtex/DATA`
2. Specify preprocessing options in `preprocess/gtex/CONFIG` file.
3. **Manually create** the `preprocess/gtex/tissue_table.txt` file.
4. Specify the location of the external programs in `preprocess/gtex/EXTERNAL` file
5. Run the initial preprocessing
```
cd preprocess/gtex
./01_preprocess_gene_expression.sh CONFIG
./02_preprocess_genotype.sh CONFIG
```
6. Run the GNetLMM formatting process only after all jobs from the above two is complete.
```
./03_gnetlmm_format.sh CONFIG
```