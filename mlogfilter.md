# mlogfilter

## Description

A script to reduce the amount of information from MongoDB log files. `mlogfilter` takes one or several MongoDB log files as input, together with some filter parameters, parses the contained log lines and outputs the lines that match according to the filter parameters.  

If several log files are provided, `mlogfilter` will merge them by each timestamp and insert a marker at the beginning of the line, before applying any of the other filters.

## Parameters

`mlogfilter` has a number of parameters, some of them define filters for individual lines, while others change the behavior or output in general. All the parameters are described below.

### General Parameters

`-h`, `--help` <br> 
shows the help text and exits.

`--version` <br>
shows the version number and exits.

`--verbose` <br>
shows extra information about the parser and arguments. This is usually only needed for debugging purposes.

`--shorten [LENGTH]` <br>
Will shorten long lines to at most `LENGTH` characters, only showing the beginning and end of a line. If `LENGTH` is not provided, the default is 200. This is useful to ensure that each log line fits into a shell / editor window to compare certain re-occuring values. The line is split in the middle and the excess characters are replaced with `...`.

`--exclude` <br>
This flag will invert the filter, excluding all the lines that match all filters, and only returning the non-matching lines.

`--json` <br>
If this flag is used, the output will be in JSON format instead of the regular log line string. Use this in conjunction with MongoDB's `mongoimport` to store the log file data in a MongoDB database.

Example:
    
    mlogfilter <logfile> [<filters>] --json | mongoimport -d test -c mycoll

This command would apply the `<filters>` to the <logfile>, output the information as JSON, which can then be read my `mongoimport`. The data is stored in the database `test`, collection `mycoll`. Each log line will be stored as a separate document.

### Filter Parameters
