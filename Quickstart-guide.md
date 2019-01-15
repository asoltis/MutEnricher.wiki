# **MutEnricher Quickstart Guide**
**Contents:**
* [Requirements and Installation](https://github.com/asoltis/MutEnricher/wiki/Quickstart-guide#requirements-and-installation)
* [Required inputs](https://github.com/asoltis/MutEnricher/wiki/Quickstart-guide#required-inputs)
* [Output files](https://github.com/asoltis/MutEnricher/wiki/Quickstart-guide#output-files)
* [Coding analysis examples](https://github.com/asoltis/MutEnricher/wiki/Quickstart-guide#coding-analysis-examples)
* [Non-coding analysis examples](https://github.com/asoltis/MutEnricher/wiki/Quickstart-guide#non-coding-analysis-examples)

## **Requirements and Installation:**

See [installation guide](https://github.com/asoltis/MutEnricher/wiki#requirements-and-installation) on main page.

## **Usage**

**NOTE: For the below example runs, the working directory is assumed to be the `example_data` sub-direcotry within the main install directory.**

### **Required inputs:**
_Coding analysis_:
1. A GTF file containing gene model information, matching the genome used to align DNA sequencing data. This file can be gzip-compressed.
2. A text file listing paths to somatic VCF files (one per line, no header). This file can optionally include a second column (tab-separated) listing sample names for each VCF file. 

_NOTE: For the `coding` module, a user can provide a MAF format file as input instead of the VCF files list. An example of such usage is described in the following sections._

_Non-coding analysis_:
1. A BED-formatted file listing the regions on which the analysis should be run. The first three BED columns are required: chromosome (should match contig names from VCFs), start (0-based), and end (1-based). Optionally, a 4th column providing a name/identifier for the region is also usable for the analysis. This file can be gzip-compressed.
2. A text file listing paths to somatic VCF files (one per line, no header). This file can optionally include a second column (tab-separated) listing sample names for each VCF file. 

### **Output files:**

**See [tutorial](https://github.com/asoltis/MutEnricher/wiki/Tutorial) for detailed descriptions of the output files.**

_Coding analysis_:
1. [prefix]_gene_enrichments.txt
2. [prefix]_hotspot.txt
3. [prefix]_gene_hotspot_Fisher_enrichments.txt
4. [prefix]_gene_data.pkl
5. [prefix].log

_Non-coding analysis_:
1. [prefix]_region_WAP_enrichments.txt
2. [prefix]_hotspot.txt
3. [prefix]_region_data.pkl
4. [prefix].log

### Coding analysis examples:

#### _Basic run using default “global” background mutation frequency calculation method:_
By default, MutEnricher uses the implemented global method to compute per-gene background mutation rates. A simple example execution is:

```bash
python ../mutEnricher.py coding 
annotation_files/ucsc.refFlat.20170829.no_chrMY.gtf.gz vcf_files.txt 
--anno-type nonsilent_terms.txt 
-o test_out_coding 
--prefix test_global
```

To see the top significantly mutated gene results on the command line (overall gene p-value only):

`cat test_global_gene_enrichments.txt | cut -f1,3,10 | head`
```
Gene    num_nonsilent   FDR_BH
TP53    93      8.32e-200
KRAS    29      2.55e-54
MYOF    7       0.274
RPS24   3       0.518
SPG21   3       0.518
CTSH    3       0.518
SSUH2   3       0.518
GJC2    3       0.518
PCDHGA1 4       0.518
```
Checking the top genes from the combined overall gene and hotspot enrichments output:

`cat test_AP_precomp_gene_hotspot_Fisher_enrichments.txt | cut -f1,3,12 | head`
```
Gene    num_nonsilent   Fisher_FDR
TP53    93      9.48e-305
KRAS    29      7.92e-176
MYOF    7       0.372
RPS24   3       0.705
CTSH    3       0.705
SPG21   3       0.705
ZBTB8OS 2       0.705
DNAH3   8       0.705
PCDHGA1 4       0.705
```

You can see the genes _TP53_ and _KRAS_ at the top of the list with very significant associated FDR-corrected p-values. These are expected from the example files. 

#### _Basic run using "local" background mutation frequency calculation method:_
To use the local background method, set the `--use-local` option in the MutEnricher call:

```bash
python ../mutEnricher.py coding 
annotation_files/ucsc.refFlat.20170829.no_chrMY.gtf.gz vcf_files.txt 
--anno-type nonsilent_terms.txt 
-o test_out_coding 
--prefix test_local 
--use-local 
```

The output of this run on the example data should be very similar to the results with the global background method, but the numbers will differ slightly due to the different methodology.

#### _Run using covariate clustering as the background method (through pre-computed clusters):_
For the below run, use pre-computed gene covariate clustering results for the background frequency calculation method. We provide two pre-computed sets of clusters for coding genes contained in the supplied GTF annotation file: all genes (i.e. clustering performed on all ~19,000 genes contained) and by contig (i.e. clustering performed for all genes on each individual chromosome). NOTE: the affinity propagation code is not invoked when using pre-computed clusters.

To execute with pre-computed covariates, use the `--precomputed-covars` option, which accepts the path to the clustering results directory:
 
```bash
python ../mutEnricher.py coding 
annotation_files/ucsc.refFlat.20170829.no_chrMY.gtf.gz vcf_files.txt 
--precomputed-covars precomputed_apcluster/coding.ucsc.refFlat.20170829.no_chrMY/all_genes/apcluster_genes 
--anno-type nonsilent_terms.txt 
-o test_out_coding 
--prefix test_precompAP_all_genes 
```

Again, the results from this run on the sample data will be similar, but differ in the per-gene background mutation rates and resulting p-values. 

#### _Run with covariate clustering enabled (enable affinity propagation)_
To execute the analysis with covariate clustering enabled, provide the covariates table with the `-c` option. Optionally, the user can also supply covariate weights with the `-w` option. NOTE: the below example performs covariate clustering by contig (i.e. by chrmosome) using `--by-contig`; this option speeds the clustering calculations by performing multiple affinity propagation runs for genes on the same chromosome only. If this option is not set, the clustering analysis will be performed on all genes (~19,000 protein coding in the supplied GTF). With this latter option, the run time for the clustering analysis is considerably longer due to the large number of data points. Practically, the user may wish to restrict the number of genes considered with the `-g `option (e.g. for specific genes of interest or expressed genes). 

```bash
python ../mutEnricher.py coding 
annotation_files/ucsc.refFlat.20170829.no_chrMY.gtf.gz vcf_files.txt 
-c covariates/ucsc.refFlat.20170829.no_chrMY.covariates.txt 
-w covariates/ucsc.refFlat.20170829.no_chrMY.covariate_weights.txt 
--by-contig 
--anno-type nonsilent_terms.txt 
-o test_out_coding
--prefix test_APclust_byContig 
-p 10
```

Note in the above execution the number of processors is set to a larger value (i.e. `-p 10`) to run parallel operations.

### Non-coding analysis examples: