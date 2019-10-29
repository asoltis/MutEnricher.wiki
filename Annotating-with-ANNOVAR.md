# **Annotating mutations with ANNOVAR**
#### Last updated: October 29, 2019

## Introduction
When running MutEnricher's `coding` module, somatic VCFs must be annotated with some form of gene and non-silent term annotations (in the VCF INFO field). Several bioinformatic tools are available for this purpose; this page describes how this can be done with the popular ANNOVAR tool. 

## Annotation procedure
#### 1. Download ANNOVAR and databases
Download and install ANNOVAR from the [ANNOVAR download and instructions page](http://annovar.openbioinformatics.org/en/latest/user-guide/download/). Follow the instructions to obtain the gene annotation database of interest. 

#### 2. Prepare somatic VCF(s) for annotation
ANNOVAR can run on VCF files directly with the `-vcfinput` flag; however, we have encountered errors when attempting to run on VCFs without the genotype (i.e. GT) field set (which may not be set in somatic VCFs depending on the program). A workaround for this is to modify somatic VCFs to include only the first 8 columns, e.g.:

```bash
# With bcftools
bcftools view somatic.vcf.gz | cut -f1-8 | bcftools view -Oz > somatic.cut.vcf.gz
bcftools index -t somatic.cut.vcf.gz

# with bgzip/tabix
zcat somatic.vcf.gz | cut -f1-8 | bgzip > somatic.cut.vcf.gz
tabix -p vcf somatic.cut.vcf.gz
```



