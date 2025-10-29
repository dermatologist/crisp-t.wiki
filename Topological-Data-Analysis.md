## About

WIP

## Demo

* [[Getting started]] page explains how to import your data.
* If you want to use sample data, follow steps 0-3 from [[Covid narratives]] to download and import data.
* Let us do a TDA analysis to see the shape of the data.
* parameters to --tdabm are specified as follows: *outcome:varables:radius*

```bash

crispt --inp crisp_input --tdabm relaxed:self_time,sleep_bal,time_dp,travel_time:0.6 --out crisp_input

```
* Let us visualize the TDA network.

```bash
crispviz --inp crisp_input --tdabm --out viz_out/
```

* The PNG file with the visualization will be created in the --out folder.

<p align="center">
  <img src="https://github.com/dermatologist/crisp-t/blob/develop/notes/tdabm.jpg" />
</p>