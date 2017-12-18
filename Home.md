# mtools

**mtools** is a collection of helper scripts to parse, filter, and visualize MongoDB log files and quickly launch complex MongoDB test environments on a local machine.

### What's in the box?

The following scripts are included in the mtools collection:

* [`mlogfilter`](./mlogfilter) <br>
Slices log files by time, merges log files, filters slow queries, finds collection scans, shortens log lines, filters by other attributes, converts log lines to JSON.

* [`mloginfo`](./mloginfo) <br>
Extracts summary information about MongoDB log files such as start time, end time, date format, MongoDB version(s), and storage engine. Optional sections include summaries of restarts, connections, distinct queries, and replica set state changes.

* [`mplotqueries`](./mplotqueries) <br>
Visualize logfiles with different types of plots (requires `matplotlib`).

* [`mlogvis`](./mlogvis) <br>
Creates a self-contained HTML file that shows an interactive visualization in a web browser (as an alternative to `mplotqueries`).

* [`mlaunch`](./mlaunch) <br>
A script to quickly spin up local test environments, including replica sets and sharded systems (requires `pymongo`).