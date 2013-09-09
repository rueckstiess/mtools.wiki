**mplotqueries**  is a tool to visualize operations in MongoDB logfiles. It has several different plot types and can group information in various ways.

### Usage

    mplotqueries [-h] [--version] logfile [logfile ...]
                 [--group GROUP]
                 [--logscale]
                 [--type {nscanned/n,rsstate,connchurn,histogram,range,scatter,event} ]
                 [--overlay [ {add,list,reset} ]]
                 [additional plot type parameters]

**mplotqueries** can also be used with shell pipe syntax:

    mlogfilter logfile [parameters] | mplotqueries --type histogram


### General Parameters

###### Help
`-h`, `--help` <br>
shows the help text and exits.

###### Version
`--version` <br>
shows the version number and exits.


### Groupings
`--group GROUP` <br>
The group parameter specifies, what the data should be grouped on. Grouping can have different meaning for the various plots below, but generally, groups are represented by color. A scatter plot would choose one color for each group. A histogram plot would also choose a color per group, but additionally stack the histogrammed groups on top of each other. Some plots don't support grouping at all. See the [plot types](./mplotqueries#plot-types) below for information about their grouping behavior.

The following values are possible for `GROUP` for most plots (some plots may not support all groups)
* `namespace` (default for single file)
* `filename` (default for multiple files)
* `operation` (queries, inserts, updates, ...)
* `thread`
* `log2code`  (not supported by every plot type)


> ###### Example
>     
>     mplotqueries logfile.log --group operation

> This command creates a scatter plot on duration (by default) and colors the operations (queries, inserts, updates, deletes, commands, getmores) 
> in individual colors.

<br>



### Plot Types


#### Scatter Plot

#### Histogram Plot

#### Connection Churn Plot

#### Replica Set State Plot

#### Scan Ratio Plot

#### Event Plot

#### Range Plot



### Overlays

`--overlay add` <br>

`--overlay list` <br>

`--overlay reset` <br>