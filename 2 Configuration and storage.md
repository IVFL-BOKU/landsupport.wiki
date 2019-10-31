## Command line arguments

The most frequently changing runtime parameters are passed to processing scripts as command line arguments.

First four of them are taken by all the scritps:

* `configFilepath` a path to the configuration file which stores a detailed processing parameters (see below).
* `regionName` the name of the processing chain. See the [init.R](4.1-init.R) script documentation for details.
* `dateFrom` the beginning of the processing period.
* `dateTo` the ending of the processing period.

Some scripts take additional command line parameters. They are described in particular scripts documentation.

## Configuration files

Advanced processing parameters are stored in configuration files.

Parameters stored in configuration files belong two categories:

* Parameters used by more then one script:
    * `nCores` controls number of parallel processes - see [parallelization](5-Parallelization).
    * `chunksPerCore` controls progress logging - see [progress tracking](3-Logging-and-progress-tracking).
    * `cubeRpath` location of this package on disk.
    * `gridFile` location of the target grid file.
      The target grid file can be in any format supported by the `sf::read_sf` R function.
      Every feature in this file must have an unique `TILE` property value.
    * `tmpDir`, `rawDir`, `periodsDir`, `tilesDir` - data directories location (see below).
    * `cacheTmpl` location and file name template for the source raster data index file - see the [init.R](4.1-init.R) script documentation.
    * `bands` vector of Sentinel 2 L2A band names to be used in processing.
    * `cloudCov` see the [init.R](4.1-init.R) script documentation.
* Parameters valid for particular script.
  Such parameter names are prefixed with the script name, e.g. a `whichBands` parameters affects the `which.R` script.
  These parameters are described in particular scripts documentation.

The configuration file must provide all the parameters required by a script you are running but there is nothing wrong about keeping settings for many scripts in one configuration file (e.g. keep one configuration file per particular data workflow).

## Directory structure

### Main directories

* `rawDir` stores data following Sentinel 2 grid and acquisition dates. It includes Sentinel 2 L2A data (acquired during the [download](4.2-download.R) step) as well as masks and indicators computed during *mask* and *indicator* steps.
* `periodsDir` stores data on the Sentinel 2 grid aggregated to broader time periods (e.g. monthly and yearly aggregates). These data come from [aggregate](4.7-aggregate.R), [which](4.5-which.R), [composite](4.6-composite.R) and [wintersummer](4.8-wintersummer.R) steps.
* `tilesDir` stores data reprojected and retiled to the target grid - results of the [tile](4.9-tile.R) step.
* `modelsDir` stores computed models data - results of the [wintersummer](4.8-wintersummer.R) step.

Within each directory data are organized according to the tiling grid with every tile having corresponding cubdirectory.

### File names

Data are stored as raster files (JPEG2000 for Sentinel L2A data, TIFF for data computed by the package) using a `{date/period}_{band}_{tile}.tif` naming scheme. The `{date/period}` is:

* either an acquisition date in the `YYYY-MM-DD` format 
* or a period in the `{date}{length}` format, e.g.
  `2018y1` - 1 year period for year 2018
  `2017-04m1` - monthly period for April 2017

Sample file names: `2018-04-12_SCL_33UXP.tif`, `2018-04m1_NDVI_33UXP.tif`, `2018y1_NDVIq05_33UXP.tif`.

### Suplementary directories

* *TmpDir* stores temporary data. For performance reasons (all the output data firstly computed in it and then moved to a target location) it is good to keep it on the same drive/partition than the main data storage directories.
* *CacheDir* stores data available for a given processing chain (see the *init* step description).

