## qa

* _bin id_: unique identifier of genome bin (derived from input fasta file)
* _marker lineage_: indicates the taxonomic rank of the lineage-specific marker set used to estimated genome completeness, contamination, and strain heterogeneity. More detailed information about the placement of a genome within the reference genome tree can be obtained with the [tree_qa](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#tree_qa) command. The UID indicates the branch within the reference tree used to infer the marker set applied to estimate the bins quality.
* _# genomes_: number of reference genomes used to infer the lineage-specific marker set
* _markers_: number of marker genes within the inferred lineage-specific marker set
* _marker sets_: number of co-located marker sets within the inferred lineage-specific marker set
* _0-5+_: number of times each marker gene is identified
* _completeness_: estimated completeness of genome as determined from the presence/absence of marker genes and the expected collocalization of these genes (see Methods in the [PeerJ preprint](https://peerj.com/preprints/554/) for details)
* _contamination_: estimated contamination of genome as determined by the presence of multi-copy marker genes and the expected collocalization of these genes (see Methods in the [PeerJ preprint](https://peerj.com/preprints/554/) for details)
* _strain heterogeneity_: estimated strain heterogeneity as determined from the number of multi-copy marker pairs which exceed a specified amino acid identity threshold (default = 90%). High strain heterogeneity suggests the majority of reported contamination is from one or more closely related organisms (i.e. potentially the same species), while low strain heterogeneity suggests the majority of contamination is from more phylogenetically diverse sources (see Methods in the [CheckM manuscript](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4484387/) for more details).
* _genome size_: number of nucleotides (including unknowns specified by N's) in the genome
* _# ambiguous bases_: number of ambiguous (N's) bases in the genome
* _# scaffolds_: number of scaffolds within the genome
* _# contigs_: number of contigs within the genome as determined by splitting scaffolds at any position consisting of more than 10 consecutive ambiguous bases
* _N50 (scaffolds)_: N50 statistics as calculated over all scaffolds
* _N50 (contigs)_: N50 statistics as calculated over all contigs
* _longest scaffold_: the longest scaffold within the genome
* _longest contig_: the longest contig within the genome
* _GC_: number of G/C nucleotides relative to all A,C,G, and T nucleotides in the genome
* _coding density_: the number of nucleotides within a coding sequence (CDS) relative to all nucleotides in the genome
* _translation table_: indicates which [genetic code](http://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi) was used to translate nucleotides into amino acids
* _# predicted genes_: number of predicted coding sequences (CDS) within the genome as determined using [Prodigal](http://prodigal.ornl.gov/)