**mloginfo** takes a log file and reports [default information](./mloginfo#default-information) about the logfile. The script also has some options for additional [information sections](./mloginfo#sections). 

### Default Information

By default, **mloginfo** will output general information about the log file, including start and end of the file and the number of lines. If a restart was found in the file, it will also output the binary (`mongod` or `mongos`) and the version history. 

> ###### Example
> 
>     $ mloginfo logfile.log
>
>     start of logfile: Jul 16 23:59:01
>       end of logfile: Jul 17 18:36:54
>         line numbers: 2123476
>               binary: mongod
>              version: 2.2.2 -> 2.4.6


### General Parameters

###### Help




### Sections

In addition to the general information, mloginfo also supports different information sections, that can be invoked with an additional parameter. Depending on the section, gathering the information may take some time.
The sections are described below.

#### Restart Section

`--restarts`

#### Distinct Section

#### Connection Section