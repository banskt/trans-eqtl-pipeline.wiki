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

## How to run?
1. Specify preprocessing options in `preprocess/gtex/CONFIG` file.
2. **Manually create** the `preprocess/gtex/tissue_table.txt` file.
3. Run the initial preprocessing
```
cd preprocess/gtex
./01_preprocess_gene_expression.sh CONFIG
./02_preprocess_genotype.sh CONFIG
```
4. Run the GNetLMM formatting process only after all jobs from the above two is complete.
./03_gnetlmm_format.sh CONFIG
```