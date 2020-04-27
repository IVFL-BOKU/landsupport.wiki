The data flow is as follows:

![](https://github.com/IVFL-BOKU/landsupport/wiki/data-flow.svg)

Each step is implemented by a corresponding script in the `script` directory:

* [init.R](4.1-init.R) obtains a list of source data files required to perform the computations.
* [dwnld.R](4.2-dwnld.R) downloads Sentinel 2 L2A data.
* [mask.R](4.3-mask.R) computes valid pixels masks.
* [indicator.R](4.4-indicator.R) computes masked vegetation indices like NDVI, etc.
* [which](4.5-which.R) per-pixel computes the date corresponding to a maximum value of a given band/indicator within a given period of time (e.g. date with maximum NDVI within a month).
* [composite](4.6-composite.R) computes band/indicator composites for a given period (e.g. monthly NDVI composites).
* [aggregate](4.7-aggregate.R) computes bands/indicators centile values for given time period (e.g. 5th centile of NDVI over a year).
* [cropmask](4.8-cropmask.R) computes crop masks.
* [tile](4.9-tile.R) reprojects and retiling data to the target grid.
* [landcover](4.10-landcover.R) performs land cover classification on the data in the target grid.
