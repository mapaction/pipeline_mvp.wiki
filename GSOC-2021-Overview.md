# Introduction

This page contains a summary of the changes done through the Google Summer of Code 2021 program. Here the focus is on the technical details. To get a better understanding of the project as a whole, it might be worth checking the blog posts I wrote about my GSOC project at MapAction.

# Project Description

MapAction’s mission is to provide people dealing with humanitarian emergencies with supportive maps as quickly as possible. Currently most of such maps are produced manually by experts. The problem is this process might take hours while each spent minute costs people’s lives. Thus, automatization of map producing is mandatory. That’s why MapChef was created. MapChef works with recipes to create maps. In the wild, however, data is not represented in MapChef’s desired format. It must be prepared. And since manual data acquisition and preprocessing is time-consuming, creating a pipeline for automatization of this work is highly desired. Recently, a series of data pipelines has been implemented.

At the moment MapAction’s data pipeline framework can deal with two types of data: country boundaries from HDX and roads from OSM. This project aims to extend this pipeline to other types of data. Achieving this will increase the quality of the automatically generated maps. As a result, MapAction will be able to provide people responding to crises with significantly more vital information immediately after an emergency.

# Summary of the results
TBA
# Detailed track of work

## Stage 1: Adding 5 new osm datasets
### Objective
Start coding by adding 5 new osm datasets. 

### Achieved
Added new osm datasets: 
* rivers
* lakes 
* airports 
* seaports
* places

### Insights 

This stage revealed that the pipeline code was not optimal. The overall structure was relatively messy, and there were many local faults that could be improved. Thus, the need of refactoring became obvious. 

### Code availability:

Pull request [#42](https://github.com/mapaction/pipeline_mvp/pull/42) accumulates all the changes of this stage. They were, however, totally incorporated in [#47](https://github.com/mapaction/pipeline_mvp/pull/47). 

## Stage 2: Local Refactoring
### Objective
Get rid of the most harmful suboptimal pieces of code. 

### Achieved

* Separated output format validation schemas from the overpass request configs (they were both called schemas, which brought inconsistency to the code).
* Optimized config_parser.py  by generalizing most of the function there(reduced 523 strings of code to 250)
* Refactored operators: combined all (except for adm0 and adm1) transform operators into generic DefaultTransformOperator and all admin transform operators into generic admin transform operator.
* Refactored transforms (combined most of the transforms into generic default_transform)
* Refactored osm dags. Defined a united procedure to create osm dags (now there is only one file for osm dags).
* Allowed dag creation by countries rather than only data types.
* Fixed osm extract and made it robust. Previously, osm extracts often failed after reaching the quota of  osm overpass api requests. Now upon failing the extract tasks will be launched multiple times with an exponential delay. 
* Rewrote osm_query to support more sophisticated queries. Previously, only simple OR queries were supported. Now it is possible to create AND queries as well. 

Also, at this stage, a few new datasets were added:
* osm seas 
* admin2 and admin3 polygon boundaries. 

### Insights

Refactoring helped formidably to organize the code in a much more generalizable and expandable way. The total amount of code was reduced by 27%. Now adding new osm dataset requires filling configs instead of filling configs AND writing 150 strings of unnecessary code. 

### Code availability:

Pull request [#47](https://github.com/mapaction/pipeline_mvp/pull/47) accumulates all the changes of this stage. 