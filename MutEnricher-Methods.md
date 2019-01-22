# MutEnricher Methods Description
### Contents
* [Introduction](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#introduction)
* [Features and somatic mutations](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#features-and-somatic-mutations)
* [Background mutation rates](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#background-mutation-rates)
    * [Global](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#global)
    * [Local](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#local)
    * [Covariate clustered](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#covariate-clustered)
* [Statistical tests](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#statistical-tests)
    * [Overall genes and regions](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#overall-genes-and-regions)
    * ["Hotspots"](https://github.com/asoltis/MutEnricher/wiki/MutEnricher-Methods#hotspots)

## Introduction

## Features and somatic mutations

**_Genes_ are the features of interest for coding analyses.** Genes are defined by an input gene transfer format (GTF) file; annotated coding domain sequences (CDS) are used to define coding regions. A gene's _total length_ is defined as the distance from the beginning of its lowest position annotated exon (i.e. 5' most exon) to the end of its highest position annotated exon (i.e. 3' most exon), while a gene's _coding length_ is defined as the total number of positions annotated as CDS. All annotated gene isoforms possessing the same name are merged into a single composite gene, with CDS annotation taking precedence over untranslated region or intron. Any gene name/symbol annotated to multiple distinct locations in the genome (e.g. the same gene symbol annotated to two different chromosomes) are removed from the analysis. 

**_Regions_ are the features of interest for non-coding analyses.** Regions are defined as contiguous loci within the target genome (e.g. chr1:100-200) and are defined by an input BED-formatted file. 

**Somatic mutations** for individual samples are provided with input somatic variant call format (VCF) files (see [Tutorial](https://github.com/asoltis/MutEnricher/wiki/Tutorial) or [Quickstart guide](https://github.com/asoltis/MutEnricher/wiki/Quickstart-guide) for exceptions). In _coding analyses_, somatic mutations are classified as either: 1) _non-silent_ if they reside in an annotated CDS and are protein altering, or if they are annotated to a splice site; and 2) _silent_ if they are not protein altering when residing in a CDS or if they are present in an intron (and not annotated as altering a splice site). No distinction between silent and non-silent is made during _non-coding analyses_. 

## Background mutation rates
For each gene/region, MutEnricher calculates a background mutation rate from the mutation profiles of the input samples which are used during statistical testing. Users can select from three distinct background rate calculation methods (described below). **NOTE:** All mutations (non-silent + silent) are considered when computing background mutation rates; this behavior can be modified during _coding_ analyses (see `--bg-vars-type` in [run options](https://github.com/asoltis/MutEnricher/wiki/Tutorial#other-run-options) section). 

### Global
With this method (the default), MutEnricher counts the total number of somatic mutations within all input features (i.e. genes in input GTF for coding analyses, regions in input BED for non-coding) in each sample. The per-sample background mutation rates are then simply calculated as the total number of mutations divided by the total queried space in base-pairs. In this scheme, all features within a sample have the same background mutation rate. 

### Local


### Covariate clustered

## Statistical tests

### Overall genes and regions

### "Hotspots"

