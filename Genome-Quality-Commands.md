# tree

```
> checkm tree <bin folder> <output folder>
```

_Required parameters_:
* bin_folder: folder containing bins (fasta format)
* out_folder: folder to write output files

_Optional paramters_:
* --ali: generate HMMER alignment file for each bin in `./<output folder>/bins/<bin name>`.
* --nt: generate nucleotide gene sequences for each bin in `./<output folder>/bins/<bin name>`.
* -x, --extension: extension of bins (other files in folder are ignored)
* -t, --threads: number of threads
* -q, --quiet: suppress console output

# tree_qa

```
> checkm tree_qa <output folder>
```

_Required parameters_:
* tree_folder: output folder specified during `tree` command

_Optional paramters_:
* -o, --out_format: specifies desired output (1-5)
** 1. brief summary of genome tree placement
** 2. detailed summary of genome tree placement including lineage-specific statistics
** 3. genome tree in Newick format decorated with IMG genome ids
** 4. genome tree in Newick format decorated with taxonomy strings
** 5. multiple sequence alignment of reference genomes and bins
* -f, --file: print results to file
* --tab_table: print tab-separated values table
* -q, --quiet: suppress console output

# lineage_set

# taxon_list

# taxon_set

# analyze

# qa