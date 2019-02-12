# MutEnricher
**Version: 1.1.2**

**Date: February 12, 2019**

## **MutEnricher Description:**

MutEnricher is a computational toolset designed to perform somatic mutation enrichment analysis of both coding and non-coding regions from whole genome sequencing (WGS) data. MutEnricher contains two distinct modules for performing these analyses: coding and noncoding. Both modules use negative binomial tests to determine gene/region somatic mutation enrichment significance. Background mutation rates for each gene/region are determined via one of three distinct user-selected methods: global, local, or covariate clustered. 

## **MutEnricher methods summary:**
See [MutEnricher methods page](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods).

## **Usage guides:**
1. [Quickstart guide](https://github.com/asoltis/MutEnricher/wiki/Quickstart-guide)
2. [Tutorial](https://github.com/asoltis/MutEnricher/wiki/Tutorial)

## **Requirements and Installation:**

### _Python packages_:

This software has been explicitly tested with Python versions 2.7.12 and 2.7.13, though compatibility with versions >= 2.7 is expected. Compatibility with Python versions > 3 has not been examined, but may be considered for future releases. Compatibility with versions < 2.7 is likely possible, though untested. The library [argparse](https://pypi.python.org/pypi/argparse), which is part of the standard Python library for versions >= 2.7, must be installed (in addition to the modules described below) if attempting use with versions < 2.7. Other packages and/or updates may also be necessary when running with older versions.

Beyond the basic standard Python library, several easily accessible Python packages must be installed (if not already present) for successful execution (some version restrictions noted):

* [NumPy](http://www.numpy.org/)
* [SciPy](https://scipy.org/) 
* [Cython](http://docs.cython.org/en/latest/src/quickstart/install.html)
* [cyvcf2](http://brentp.github.io/cyvcf2/) 
* [pysam](http://pysam.readthedocs.io/en/latest/) (>=0.8.1, tested with >= 0.10.0) 

The easiest way to obtain these additional packages is to use the Python package manager pip. Python versions >= 2.7.9 include pip by default; otherwise, this package can be installed separately on your system (https://pip.pypa.io/en/stable/installing/). 

### **Installation:**

#### _Install required python packages_:
Install the required python packages (listed above).

#### _Cythonize math functions code_:

This package utilizes “cythonized” code to enhance speed for some numerical functions. The user needs to compile these functions with his or her own version of Python/Cython to successfully run the programs:

1. From the package install directory, enter the `math_funcs` sub-directory: `cd math_funcs`
2. Run the following command to cythonize the code: `python setup.py build_ext --inplace`

These steps will produce the file `math_funcs.so` in the `math_funcs` directory.

#### _Initial usage and help pages_:

The package should now be successfully installed on your system. The main package driver script is `mutEnricher.py`. To see the main help page, use `python mutEnricher.py -h`. To see the detailed help pages for the two analysis types, use `python mutEnricher.py <command> -h`, where `<command>` is either `coding` or `noncoding`. 

#### _Additional package utilities_:

We provide additional utilities (in the `utilities` sub-directory) that can be used to help generate feature covariate files for use with the programs. Currently, this directory includes the Python scripts:
* get_gene_covariates.py
* get_region_covariates.py

These scripts use the same input gene/region files (GTF or BED files, more on these later) to calculate sequence (and other) covariates for the genes/regions considered in the analyses. Further usage instructions for these optional scripts are described in more detail in the quickstart guide and tutorial.

#### _Additional suggested external command-line utilities_:

We recommend that users install the HTSlib utilities bcftools, bgzip, and tabix (see http://www.htslib.org/download/). These tools are extremely useful for interfacing with and manipulating variant call format (VCF) files. 