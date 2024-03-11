# What is NRPS-motif-Finder
NRPS-motif-Finder is a tool for standardization of Non-ribosomal peptide synthetase (NRPS). It partitions the input NRPS protein sequence by locating these conserved motif, to output a motif-and-intermotif architecture that feeds in subsequent analysis such as C domain classification, NRPS re-engineering.

<img src="https://github.com/RuolinHe/NRPS-motif-Finder-matlab-version/assets/76482251/a0358bd6-3431-4bda-9477-20898debc41a" alt="logo" width="388.9" height="200">

***

**Note**: NRPS-motif-Finder is **the only one** that can classify **all fungal** C domain subtypes so far!

***

# Supported domains and motifs
Adenylation (A) domain has 12 domain: Aalpha, A1-A5, G-motif, A6-A10. Among them, Aalpha and G-motif were two new motifs proposed in [our paper](https://doi.org/10.1371/journal.pcbi.1011100).

Condensation (C) domain has 10 domain: C1-C10.

Thiolation (T) domain has 2 domain: Talpha, T1. Talpha was one new motif [our paper](https://doi.org/10.1371/journal.pcbi.1011100).

Thioesterase (TE) domain has 1 domain: TE1.

Epimerization (E) domain has 7 domains: E1-E7.

# Source code of NRPS-motif-Finder
There are two version of NRPS-motif-Finder applied in Matlab and Python.

We recommend Matlab version because it will be update frequently for solving bug. And Python version is stable version used in our [online platform](https://www.bdainformatics.org/page?type=NRPSMotifFinder).

## NRPS-motif-Finder-matlab-version
[Matlab code](https://github.com/RuolinHe/NRPS-motif-Finder/tree/main/script/NRPS-motif-Finder-matlab-version) of NRPS motif Finder.

## NRPS-motif-Finder-Python-version
[Python code](https://github.com/RuolinHe/NRPS-motif-Finder/tree/main/script/NRPS-motif-Finder-Python-version) of NRPS motif Finder.
