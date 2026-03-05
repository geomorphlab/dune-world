This is code for a manuscript in review at Nature Communications. A preprint can be found at https://eartharxiv.org/repository/view/12034/.

This code requires Python and the packages listed at the start of the notebook, no non-standard hardware is required.

The code was run on Python 3.13.9 and the package versions are given in the package-list.txt produced with "conda list --export > package-list.txt".

Please clone this GitHub repository as normal to run the code.

Expected outputs are the figures embedded in the .ipynb files. These figures are the manuscript figures.

Running these files using Jupyter Lab (or similar) will produce variables that can be inspected.

The file dune-mask-new.tif is a GeoTiff and can be imported into GIS software such as QGIS.

Note that the paths to files will need to be updated for the code to run on a different machine.

Script 'dune-world-era5land-rev0.ipynb' was run on NCI Gadi and takes significant time to run (10s of hours). I advise running this on a cluster where the ERA5-Land data is mirrored.

Script 'dune-world-figures-rev0.ipynb' was run on a local machine and does not take significant time to run (10s of minutes) but depends on outputs of the former script.
