CheckM is executed from the command line and consists of a series of commands in order to support a number of different analyses and workflows. These commands are organized into several related groups:

  _Lineage-specific marker set:_
    tree		→ Place bins in the reference genome tree
    tree_qa      	→ Assess phylogenetic markers found in each bin
    lineage_set  	→ Infer lineage-specific marker sets for each bin

  Taxonomic-specific marker set:
    taxon_list   	→  List available taxonomic-specific marker sets
    taxon_set    	→  Infer taxonomic-specific marker set

  _Apply marker set to genome bins:_
    analyze      	→  Identify marker genes in bins
    qa           	→  Assess bins for contamination and completeness

  _Common workflows (combines above commands):_
    lineage_wf   	→  Runs tree, lineage_set, analyze, qa
    taxonomy_wf  	→  Runs taxon_set, analyze, qa

  _Bin QA plots:_
    bin_qa_plot  	→  Bar plot of bin completeness, contamination, and strain heterogeneity

  _Reference distribution plots:_
    gc_plot      	→  Create GC histogram and delta-GC plot
    coding_plot  	→  Create coding density (CD) histogram and delta-CD plot
    tetra_plot   	→  Create tetranucleotide distance (TD) histogram and delta-TD plot
    dist_plot    	→  Create image with GC, CD, and TD distribution plots together

  _General plots:_
    nx_plot      	→  Create Nx-plots
    len_plot     	→  Cumulative sequence length plot
    len_hist     	→  Sequence length histogram
    marker_plot  	→  Plot position of marker genes on sequences
    par_plot     	→  Parallel coordinate plot of GC and coverage
    gc_bias_plot 	→  Plot bin coverage as a function of GC

  _Sequence subspace plots:_
    cov_pca      	→  PCA plot of coverage profiles
    tetra_pca    	→  PCA plot of tetranucleotide signatures

  _Bin exploration and modification:_
    merge        	→  Identify bins with complementary sets of marker genes
    outliers     	→  Identify outlier in bins relative to reference distributions
    modify       	→  Modify sequences in a bin
    unique       	→  Ensure no sequences are assigned to multiple bins

  _Utility functions:_
    unbinned     	→  Identify unbinned sequences
    coverage     	→  Calculate coverage of sequences
    tetra        	→  Calculate tetranucleotide signature of sequences
    profile      	→  Calculate percentage of reads mapped to each bin
    join_tables  	→  Join tab-separated value tables containing bin information
    ssu_finder   	→  Identify SSU (16S/18S) rRNAs in sequences
    bin_compare  	→  Compare two sets of bins (e.g., from alternative binning methods)

For more information on any of these commands type:
`> checkm COMMAND –h`
