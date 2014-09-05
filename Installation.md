## How to install CheckM

We recommend installing CheckM through [pip](https://pypi.python.org/pypi):

`> sudo pip install numpy`<br>
`> sudo pip install checkm-genome`

This will install CheckM and all its dependencies. CheckM relies on a number of precalculated data files. To install these run:

`> sudo checkm data update`

This will prompt you for an installation directory for the required data files. You can update the data files in the future by re-running this command. CheckM is now ready to run. For a list of CheckM commands type:

`> checkm`

If desired, you can also download the [latest release of CheckM](https://github.com/Ecogenomics/CheckM/archive/0.9.0.tar.gz) and install it manually. CheckM has the following dependencies:

* python >= 2.7 and < 3.0
* numpy >= 1.8.0
* scipy >= 0.9.0
* matplotlib >= 1.3.1
* pysam >= 0.7.4
* dendropy >= 3.12.0
* ScreamingBackpack >= 0.2.1

## Unit tests

If you wish to test your installation, you can run CheckM's unit tests. This isn't strictly necessary and is primarily meant for development purposes. However, some system administrators may find this useful. You can run the unit tests as follows:

`> `