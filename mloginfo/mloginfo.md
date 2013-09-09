**mloginfo** takes a log file and reports [default information](./mloginfo#default-information) about the logfile. The script also has some options for additional [information sections](./mloginfo#sections). 


### Usage

    mloginfo [-h] [--version] logfile
             [--verbose] 
             [--restarts] [--distinct] [--connections]


### General Parameters

###### Help
`-h`, `--help` <br>
shows the help text and exits.

###### Version
`--version` <br>
shows the version number and exits.

###### Verbosity 
`--verbose` <br>
shows extra information, depending on the different sections.


### Default Information

By default, **mloginfo** will output general information about the log file, including start and end of the file and the number of lines. If a restart was found in the file, it will also output the binary (`mongod` or `mongos`) and the version history. 

> ###### Example
> 
>     mloginfo logfile.log
>
>     start of logfile: Jul 16 23:59:01
>       end of logfile: Jul 19 18:36:54
>         line numbers: 2123476
>               binary: mongod
>              version: 2.2.2 -> 2.4.6



### Sections

In addition to the general information, **mloginfo** also supports different information sections, that can be invoked with an additional parameter. Depending on the section, gathering the information may take some time.
The sections are described below.

##### Restarts Section

`--restarts` <br>
The restarts section will go through the log file and find all server restarts. It will output a line per found restart, including the date and time and the version.

> ###### Example
>
>     mloginfo logfile.log --restarts
>     
> In addition to the default information, this command will also output the `RESTARTS` section:
>
>     RESTARTS
>
>        Jul 17 09:11:37 version 2.2.2
>        Jul 18 09:14:21 version 2.2.2
>        Jul 18 15:53:51 version 2.4.6
>        Jul 18 13:46:39 version 2.4.6
>        Jul 19 18:30:04 version 2.4.6

<br>
##### Distinct Section

`--distinct` <br>
The distinct section goes through the log file and group all the lines together by the type of message (it uses the "log2code" matcher). It will then output a line per group, sorted by the largest group descending. This will return a good overview of the log file of what kind of lines appear in the file. 

This operation can take some time if the log file is big.

> ###### Example
> 
>
>     mloginfo logfile.log --distinct
>     
> In addition to the default information, this command also outputs a list of distinct messages grouped by
> message type, sorted by the number of matching lines, as shown below.
> 
>     DISTINCT
>
>     776367    connection accepted from ... # ... ( ... now open)
>     776316    end connection ... ( ... now open)
>      25526    info DFM::findAll(): extent ... was empty, skipping ahead. ns:
>       9402    ERROR: key too large len: ... max:
>         93    Btree::insert: key too large to index, skipping
>          6    unindex failed (key too big?) ... key:
>          5    old journal file will be removed:
>          1    ClientCursor::yield can't unlock b/c of recursive lock ... ns: ... top:
>          1    key seems to have moved in the index, refinding.
>
>     distinct couldn't match 6 lines
>     to show non-matched lines, run with --verbose.

If some lines can't be matched with the "log2code" matcher, the number of unmatched lines is printed at the end. To show all the lines that couldn't be matched, run mloginfo with the additional `--verbose` command.

<br>
##### Connections Section

`--connections` <br>
The connections section returns general information about openend and closed connections in the log file, as well as statistics of opened and closed connections per unique IP address. 

> ###### Example
> 
>
>     mloginfo logfile.log --connections
>     
> In addition to the default information, this command also outputs connection information as shown below.
>
>     CONNECTIONS
>     
>          total opened: 156765
>          total closed: 155183
>         no unique IPs: 4
>     socket exceptions: 915
>     
>     192.168.0.15
>         opened: 39758
>         closed: 39356
>     
>     192.168.0.18
>         opened: 39606
>         closed: 39207
>     
>     192.168.0.21
>         opened: 39176
>         closed: 38779
>     
>     192.168.0.24
>         opened: 38225
>         closed: 37841


