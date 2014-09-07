CheckM is executed from the command line and consists of a series of commands in order to support a number of different analyses and workflows. These commands are organized into several related groups. The two most common workflows are to assess genomes using either _lineage-specific_ or _taxonomic-specific_ marker sets.

_Lineage-specific marker set_
* tree: place bins in the reference genome tree
* tree_qa: assess phylogenetic markers found in each bin
* lineage_set: infer lineage-specific marker sets for each bin

_Taxonomic-specific marker set_
* taxon_list: list available taxonomic-specific marker sets
* taxon_set: infer taxonomic-specific marker set

_Apply marker set to genome bins_
* analyze: identify marker genes in bins
* qa: assess bins for contamination and completeness

_Common workflows (combines above commands)_
* lineage_wf: runs tree, lineage_set, analyze, qa
* taxonomy_wf: runs taxon_set, analyze, qa

_Bin QA plots_
* bin_qa_plot: bar plot of bin completeness, contamination, and strain heterogeneity

_Reference distribution plots_
* gc_plot: create GC histogram and delta-GC plot
* coding_plot: create coding density (CD) histogram and delta-CD plot
* tetra_plot: create tetranucleotide distance (TD) histogram and delta-TD plot
* dist_plot: create image with GC, CD, and TD distribution plots together

_General plots_
* nx_plot: create Nx-plots
* len_plot: cumulative sequence length plot
* len_hist: sequence length histogram
* marker_plot: plot position of marker genes on sequences
* par_plot: parallel coordinate plot of GC and coverage
* gc_bias_plot: plot bin coverage as a function of GC

_Sequence subspace plots_
* cov_pca: PCA plot of coverage profiles
* tetra_pca: PCA plot of tetranucleotide signatures

_Bin exploration and modification:_
* unique: ensure no sequences are assigned to multiple bins
* merge: identify bins with complementary sets of marker genes
* outliers: [Experimental] identify outliers in bins relative to reference distributions
* modify: [Experimental] modify sequences in a bin

_Utility functions_
* unbinned: identify unbinned sequences
* coverage: calculate coverage of sequences
* tetra: calculate tetranucleotide signature of sequences
* profile: calculate percentage of reads mapped to each bin
* join_tables: join tab-separated value tables containing bin information
* ssu_finder: identify SSU (16S/18S) rRNAs in sequences
* bin_compare: compare two sets of bins (e.g., from alternative binning methods)

For more information on any of these commands type: `> checkm COMMAND –h`
