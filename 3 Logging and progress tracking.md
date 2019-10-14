Every [script](4.0-Scripts) emits logs on the standard output and standard error.

The log structure is as follows:

* The first line contains sums up the processing task - the script being run, parameters passed to it and a timestamp.
* The second line contains the total number of output products to be produced.
* Following lines report processing progress.
  The number of lines depends on `nCores` and `chunksPerCore` configuration properties.
  Basically output products list is divided into `nCores * chunksPerCore` chunks which are then assigned to `nCores` parallel jobs.
  Every time a job picks up a next chunk it prints a log line describing which output products are contained in the chunk.
* The last line contains a processing summary:
    * number of output products, 
    * number of valid ones,
    * number of actually processed output products (some could be ready before processing was started),
    * a timestamp
    * an average time spend per single output product.

The processing progress can be estimated as `({numberOfEmmitedLogLine} - 2) / (nCores * chunksPerCore)`.

If you want a more detailed progress tracking (e.g. for large processing tasks), increase the `chunksPerCore` configuration setting.
There is no noticable performance gain from splitting the processing in the lower number of chunks.

