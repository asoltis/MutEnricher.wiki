# MutEnricher Methods Description
### Contents
* [Introduction](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#introduction)
* [Features and somatic mutations](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#features-and-somatic-mutations)
* [Statistical tests](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#statistical-tests)
    * [Overall genes and regions](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#overall-genes-and-regions)
    * ["Hotspots"](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#hotspots)
* [Background mutation rates](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#background-mutation-rates)
    * [Global](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#global)
    * [Local](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#local)
    * [Covariate clustered](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#covariate-clustered)

## Introduction

## Features and somatic mutations

**_Genes_ are the features of interest for coding analyses.** Genes are defined by an input gene transfer format (GTF) file; annotated coding domain sequences (CDS) are used to define coding regions. A gene's _total length_ is defined as the distance from the beginning of its lowest position annotated exon (i.e. 5' most exon) to the end of its highest position annotated exon (i.e. 3' most exon), while a gene's _coding length_ is defined as the total number of positions annotated as CDS. All annotated gene isoforms possessing the same name are merged into a single composite gene, with CDS annotation taking precedence over untranslated region or intron. Any gene name/symbol annotated to multiple distinct locations in the genome (e.g. the same gene symbol annotated to two different chromosomes) are removed from the analysis. 

**_Regions_ are the features of interest for non-coding analyses.** Regions are defined as contiguous loci within the target genome (e.g. chr1:100-200) and are defined by an input BED-formatted file. 

**Somatic mutations** for individual samples are provided with input somatic variant call format (VCF) files (see [Tutorial](https://github.com/asoltis/MutEnricher/wiki/Tutorial) or [Quickstart guide](https://github.com/asoltis/MutEnricher/wiki/Quickstart-guide) for exceptions). In _coding analyses_, somatic mutations are classified as either: 1) _non-silent_ if they reside in an annotated CDS and are protein altering, or if they are annotated to a splice site; and 2) _silent_ if they are not protein altering when residing in a CDS or if they are present in an intron (and not annotated as altering a splice site). No distinction between silent and non-silent is made during _non-coding analyses_. 

## Statistical tests
MutEnricher uses the [negative binomial distribution](https://en.wikipedia.org/wiki/Negative_binomial_distribution) to determine somatic mutation enrichment in genes and regions. Negative binomial p-values are computed with the [regularized incomplete beta function](https://en.wikipedia.org/wiki/Beta_function#Incomplete_beta_function) for each gene/region:

_NB p-value = Ip(k, x - k + 1)_.

In _coding analyses_, _k_ is the total number of non-silent somatic mutations observed from all samples in the gene, _x_ is the gene's _coding length_ multiplied by the total number of samples, and _p_ is the background mutation rate for the gene. In _non-coding analyses_, _k_ is the total number of somatic mutations found within the region's boundary, _x_ is the region's total length multiplied by the number of samples queried, and _p_ is the region's background mutation rate. Internally, the above function is computed with the [`betainc` function in SciPy](https://docs.scipy.org/doc/scipy-0.15.1/reference/generated/scipy.special.betainc.html) with parameters _k_, _x - k + 1_, and _p_. 

**_Feature background mutation rates_** are determined with one of three distinct methods described in the next section.

**MutEnricher reports overall feature and "hotspot" p-values for genes and regions**. Overall feature p-values are determined as described above. For hotspots, MutEnricher progressively aggregates somatic mutations within close proximity (e.g. 50 bp, a user-defined parameter) of one another and tests these focal regions separately using the negative binomial distribution. In these cases, _k_ is adjusted such that it is the total number of hotspot mutations, and _x_ is proportional to the hotspot length. In _coding analyses_, candidate hotspots are determined from neighboring mutations within exons; in _non-coding_ analyses, candidate hotspots are found within the full region. Note that a given gene/region can have more than one candidate hotspots that is tested. 



## Background mutation rates
For each gene/region, MutEnricher calculates a background mutation rate from the mutation profiles of the input samples which are used during statistical testing. Users can select from three distinct background rate calculation methods (described below). **NOTE:** All mutations (non-silent + silent) are considered when computing background mutation rates; this behavior can be modified during _coding_ analyses (see `--bg-vars-type` in [run options](https://github.com/asoltis/MutEnricher/wiki/Tutorial#other-run-options) section). 

### Global
With this method (the default), MutEnricher counts the total number of somatic mutations within all input features (i.e. genes in input GTF for coding analyses, regions in input BED for non-coding) in each sample. The per-sample background mutation rates are then simply calculated as the total number of mutations divided by the total queried space in base-pairs. In this scheme, all features within a sample have the same background mutation rate. 

### Local
With this method (selected with the `--use-local` optional flag), MutEnricher computes per-sample and per-feature background mutation rates by scanning the local neighborhoods around each feature for somatic mutations. 

During _coding analysis_, if the gene's total length is greater than 10 kb and there is at least one somatic mutation present in its boundary, the local background is reported as the total number of somatic mutations within the gene boundary divided by its _total_ length; otherwise, the somatic VCFs are scanned for mutations in variable length windows (e.g. 10 kb, 100 kb, up to 1 Mb, with windows greater than the total gene length) and the window producing the highest overall background mutation rate (total somatic mutations divided by total window length) for the gene in a given sample is used. 

During _non-coding analysis_, the same sliding window approach is used for all input regions.  Again, the maximum observed background mutation rate from this analysis is used.

### Covariate clustered




