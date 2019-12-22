# Introduction
* [About](https://github.com/Ecogenomics/CheckM/wiki/Introduction#about) - What is CheckM?
* [Citing](https://github.com/Ecogenomics/CheckM/wiki/Introduction#citing)  - How can I cite CheckM?
* [Contact Information](https://github.com/Ecogenomics/CheckM/wiki/Introduction#contact-information)  - Who should I contact?
* [Google Group](https://groups.google.com/forum/#!forum/supportm) - Post questions to the community!
* [Contributors](https://github.com/Ecogenomics/CheckM/wiki/Introduction#contributors) - People making CheckM better!

# Bugs and Feature Requests
* [Processing Large Numbers of Genomes](https://github.com/Ecogenomics/CheckM/wiki/Bugs-and-Feature-Requests#processing-large-numbers-of-genomes) - Process in batches!
* [Bug Report](https://github.com/Ecogenomics/CheckM/wiki/Bugs-and-Feature-Requests#bug-report) - How can I report a bug?
* [Feature Requests](https://github.com/Ecogenomics/CheckM/wiki/Bugs-and-Feature-Requests#feature-requests) - How can I request a new feature?
* [Known Issues](https://github.com/Ecogenomics/CheckM/wiki/Bugs-and-Feature-Requests#known-issues) - Are there any known issues?

# Installation

The latest release of CheckM is v1.1.2 (December 22, 2019). CheckM >=1.1.0 requires Python 3.

* [System Requirements](https://github.com/Ecogenomics/CheckM/wiki/Installation#system-requirements) - What sort of computer is required to run CheckM?
* [Installation](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-install-checkm) - How can I install CheckM?
* [Upgrade](https://github.com/Ecogenomics/CheckM/wiki/Installation#how-to-upgrade-checkm) - How can I upgrade CheckM to the latest release?
* [Unit Tests](https://github.com/Ecogenomics/CheckM/wiki/Installation#unit-tests) - How can I test my CheckM installation?
* [KBase](https://github.com/Ecogenomics/CheckM/wiki/Installation#web-version-through-kbase) - CheckM is available online through KBase!

# Quick Start
* [Typical Workflow](https://github.com/Ecogenomics/CheckM/wiki/Quick-Start#typical-workflow) - What is the typical workflow for CheckM?
* [Example Usage](https://github.com/Ecogenomics/CheckM/wiki/Quick-Start#example-usage) - How do I run CheckM?

# Command Line Overview
* [[Overview]] - list of all CheckM features

# Workflow Overview
* [Lineage-specific Workflow](https://github.com/Ecogenomics/CheckM/wiki/Workflows#lineage-specific-workflow) - quality estimates with lineage-specific markers
* [Taxonomic-specific Workflow](https://github.com/Ecogenomics/CheckM/wiki/Workflows#taxonomic-specific-workflow) - quality estimates with taxonomic-specific markers
* [Using Custom Marker Genes](https://github.com/Ecogenomics/CheckM/wiki/Workflows#using-custom-marker-genes) - genome quality estimates with custom markers

# Genome Quality Commands
* [tree](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#tree) - place bins in the reference genome tree
* [tree_qa](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#tree_qa) - assess phylogenetic markers found in each bin
* [lineage_set](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#lineage_set) - infer lineage-specific marker sets for each bin
* [taxon_list](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#taxon_list) - list available taxonomic-specific marker sets
* [taxon_set](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#taxon_set) - infer taxonomic-specific marker set
* [analyze](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#analyze) - identify marker genes in bins
* [qa](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#qa) - assess bins for contamination and completeness

# Reported Statistics

* [qa](https://github.com/Ecogenomics/CheckM/wiki/Reported-Statistics#qa) - description of statistics reported by [qa](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#qa) command

# Plots
* [bin_qa_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#bin_qa_plot) - bar plot of bin completeness, contamination, and strain heterogeneity
* [gc_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#gc_plot) - create GC histogram and delta-GC plot
* [coding_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#coding_plot) - create coding density (CD) histogram and delta-CD plot
* [tetra_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#tetra_plot) - create tetranucleotide distance (TD) histogram and delta-TD plot
* [dist_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#dist_plot) - create image with GC, CD, and TD distribution plots together
* [nx_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#nx_plot) - create Nx-plots
* [len_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#len_plot) - cumulative sequence length plot
* [len_hist](https://github.com/Ecogenomics/CheckM/wiki/Plots#len_hist) - sequence length histogram
* [marker_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#marker_plot) - plot position of marker genes on sequences
* [par_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#par_plot) - parallel coordinate plot of GC and coverage
* [gc_bias_plot](https://github.com/Ecogenomics/CheckM/wiki/Plots#gc_bias_plot) - plot bin coverage as a function of GC
* [cov_pca](https://github.com/Ecogenomics/CheckM/wiki/Plots#cov_pca) - PCA plot of coverage profiles
* [tetra_pca](https://github.com/Ecogenomics/CheckM/wiki/Plots#tetra_pca) - PCA plot of tetranucleotide signatures

# Bin Exploration and Modification
* [unique](https://github.com/Ecogenomics/CheckM/wiki/Bin-Exploration-and-Modification#unique) - ensure no sequences are assigned to multiple bins
* [merge](https://github.com/Ecogenomics/CheckM/wiki/Bin-Exploration-and-Modification#merge) - identify bins with complementary sets of marker genes
* [bin_compare](https://github.com/Ecogenomics/CheckM/wiki/Bin-Exploration-and-Modification#bin_compare) - compare two sets of bins (e.g., from alternative binning methods)
* [outliers](https://github.com/Ecogenomics/CheckM/wiki/Bin-Exploration-and-Modification#outliers) - identify outliers in bins relative to reference distributions
* [modify](https://github.com/Ecogenomics/CheckM/wiki/Bin-Exploration-and-Modification#modify) - modify sequences in a bin

# Utility Commands
* [unbinned](https://github.com/Ecogenomics/CheckM/wiki/Utility-Commands#unbinned) - identify unbinned sequences
* [coverage](https://github.com/Ecogenomics/CheckM/wiki/Utility-Commands#coverage) - calculate coverage of sequences
* [tetra](https://github.com/Ecogenomics/CheckM/wiki/Utility-Commands#tetra) - calculate tetranucleotide signature of sequences
* [profile](https://github.com/Ecogenomics/CheckM/wiki/Utility-Commands#profile) - calculate percentage of reads mapped to each bin
* [join_tables](https://github.com/Ecogenomics/CheckM/wiki/Utility-Commands#join_tables) - join tab-separated value tables containing bin information
* [ssu_finder](https://github.com/Ecogenomics/CheckM/wiki/Utility-Commands#ssu_finder) - identify SSU (16S/18S) rRNAs in sequences