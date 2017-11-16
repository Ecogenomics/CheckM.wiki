## System requirements

CheckM is designed to run on Linux. The limiting requirement for CheckM is memory. Inference of [lineage-specific marker sets](https://github.com/Ecogenomics/CheckM/wiki/Workflows#lineage-specific-workflow) using the full reference genome tree required approximately **40 GB** of memory. However, a reduced genome tree (--reduced_tree) can also be used to infer lineage-specific marker sets which is suitable for machines with as little as **16 GB** of memory. We recommend using the full tree if possible, though our results suggest that the same lineage-specific marker set will be selected for the vast majority of genomes regardless of the underlying reference tree. System requirements are **far more modest** if you plan to make use of [taxonomic-specific marker sets](https://github.com/Ecogenomics/CheckM/wiki/Workflows#taxonomic-specific-workflow) or your own [custom marker genes](https://github.com/Ecogenomics/CheckM/wiki/Workflows#using-custom-marker-genes) as this bypasses the need to place genomes in the reference genome tree.

If you plan to process a large number of genomes, you may wish to break these into smaller batches. On a 64GB machine running a 1000 genomes at a time with 40 threads works well. Exceeding the available memory of your machine will cause CheckM to use swap space (as per any program) which will substantially increase the time to process genomes.
 
## How to install CheckM

CheckM requires the following programs to be [added to your system path](http://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path):
* [HMMER](http://hmmer.org/) (>=3.1b1)
* [prodigal](http://prodigal.ornl.gov/) (2.60 or >=2.6.1)
  * executable must be named <code>prodigal</code> and not <code>prodigal.linux</code>
* [pplacer](http://matsen.fhcrc.org/pplacer/) (>=1.1)
  * guppy, which is part of the pplacer package, must also be on your system path
  * pplacer binaries can be found on the [pplacer GitHub](https://github.com/matsen/pplacer/releases/tag/v1.1.alpha17) page

CheckM is a Python 2.x program and we recommend installing it through [pip](https://pypi.python.org/pypi):

`> sudo pip install numpy`<br>
`> sudo pip install checkm-genome`

This will install CheckM and all other required Python libraries. 

CheckM relies on a number of precalculated data files. To install these run:

`> sudo checkm data update`

This will prompt you for an installation directory for the required data files. You can update the data files in the future by re-running this command. If you are unable to automatically download these files (e.g., you are behind a proxy), the files can be manually downloaded from https://data.ace.uq.edu.au/public/CheckM_databases/checkm_data_v1.0.7.tar.gz. Decompress this file to an appropriate folder and run `checkm data setRoot <data_directory>` to inform CheckM of where the files have been placed.

CheckM is now ready to run. For a list of CheckM commands type:

`> checkm`

If desired, you can also download the [latest release of CheckM](https://github.com/Ecogenomics/CheckM/releases) and install it manually. CheckM makes use of the following Python libraries:

* python >= 2.7 and < 3.0
* numpy >= 1.8.0
* scipy >= 0.9.0
* matplotlib >= 1.3.1
* pysam >= 0.8.3
* dendropy >= 4.0.0
* ScreamingBackpack >= 0.2.3

## How to upgrade CheckM

You can upgrade CheckM through [pip](https://pypi.python.org/pypi):

`> sudo pip install checkm-genome --upgrade --no-deps`<br>
`> sudo checkm data update`

If you have problems with the automatic update of the CheckM data, you can manually download it from the [ACE ftp](https://data.ace.uq.edu.au/public/CheckM_databases/) and decompress the tarball to a directory of your choice. The location of this directory can be set with:

`checkm data setRoot <directory>`

## Unit tests

If you wish to test your installation, you can run CheckM's unit tests. This isn't necessary and is primarily meant for development purposes. However, some system administrators may find this useful. A general test of CheckM which will verify all 3rd party dependencies can be run using:

`> checkm test ~/checkm_test_results`

This runs the E.coli K12-W3310 genome through the standard CheckM pipeline and verifies the resulting output files. The output directory can be removed once the test has run.

Additional unit tests are provided in the `test` directory. These are designed to aid in development and make use of [nose](https://nose.readthedocs.org/en/latest/).

## Web version through KBase

The [CheckM lineage workflow](https://narrative.kbase.us/#catalog/apps/kb_Msuite/run_checkM_lineage_wf) is available at [KBase](https://kbase.us/) for those looking for a web-based solution.
