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


###### Group By
`--group GROUP` <br>
The group parameter specifies what the data should be grouped on. Grouping can have different meaning for the various plots below, but generally, groups are represented by color. A scatter plot would choose one color for each group. A histogram plot would also choose a color per group, but additionally stack the histogrammed groups on top of each other. Some plots don't support grouping at all. See the [plot types](./mplotqueries#plot-types) below for information about their grouping behavior.

The following values are possible for `GROUP` for most plots (some plots may not support all groups)
* `namespace` (default for single file)
* `filename` (default for multiple files)
* `operation` (queries, inserts, updates, ...)
* `thread`
* `log2code`  (not supported by every plot type)
* custom grouping with regular expressions (see [Python's regex syntax](http://docs.python.org/2/library/re.html#regular-expression-syntax))

> ###### Example
>     
>     mplotqueries logfile.log --group operation
>
> This command creates a scatter plot on duration (by default) and colors the operations 
> (queries, inserts, updates, deletes, commands, getmores) in individual colors.
> ![Example plot: operation groups](./mplotqueries/img/mplotqueries_group_operation.png)

<br>

> ###### Example
>     
>     mlogfilter logfile.log --operation update --namespace test.users
>       | mplotqueries --type histogram --group 'query: { _id: "([^"]*)" }'

> This command combination creates a histogram plot on duration of all the update operations on the 
> `test.users` collection and groups the updates based on the `_id` object id (extracted by the 
> regular expression). If parentheses are present in the regular expression, then only the first matched
> group is being used as the group string. If parentheses are not present, the full regex match is being
> used as group string.
> ![Example plot: regex groups](./mplotqueries/img/mplotqueries_group_regex.png)

<br>
###### Group Limits
`--group-limit N` <br>

This parameter will limit the number of groups to the top `N`, based on the number of matching lines per group (descending). The remaining groups are then grouped together in a single bucket called `other`. This option is useful if the number of groups is very large, as repetitions in color (there are only 14 distinct colors) could otherwise make it hard to distinguish all the groups for some plot types.

> ###### Example
>     
>     mplotqueries logfile.log --type range --group log2code --group-limit 10
>
> This command creates a range plot, grouped on `log2code`, but only displays the 10 most frequently 
> occurring log messages as separate groups. All others are plotted as one additional group `others`.
> ![Example plot: group limits](./mplotqueries/img/mplotqueries_group_limit.png)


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