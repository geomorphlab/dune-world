This is code for a manuscript in review at Nature Communications. A preprint can be found on [EarthArXiv](https://eartharxiv.org/repository/view/12034/).

This code requires Python and the packages listed at the start of the notebook, no non-standard hardware is required.

The code was run on Python 3.13.9 and the package versions are given in the package-list.txt produced with "conda list --export > package-list.txt".

Please clone this GitHub repository as normal to run the code.

Expected outputs are the figures embedded in the .ipynb files. These figures are the manuscript figures.

Running these files using Jupyter Lab (or similar) will produce variables that can be inspected.

Please use files with the latest revision number available. Files listed as '-rev1' are after the first round of reviews, whereas '-rev0' are the initial submission.

The file dune-mask-rev*.tif is a GeoTiff and can be imported into GIS software such as QGIS.

Note that the paths to files will need to be updated for the code to run on a different machine. Any files under the directory 'datadir' required to reproduce this study are available in compressed versions in a [Zenodo repository](https://doi.org/10.5281/zenodo.20046811). 

Script 'dune-world-era5land-rev0.ipynb' was run on NCI Gadi and takes significant time to run (10s of hours). I advise running this on a cluster where the ERA5-Land data is mirrored (and changing the referenced directories accordingly). This script produces two .zarr files. Instead of running the script you can download compressed .7z version of these .zarr files from the [Zenodo repository](https://doi.org/10.5281/zenodo.20046811) then uncompress them locally.

Script 'dune-world-figures-rev*.ipynb' was run on a local machine and does not take significant time to run (10s of minutes).