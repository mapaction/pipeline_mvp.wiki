# Introduction

This page contains a summary of the changes brought through the Google Summer of Code 2021 program. Here the focus is on the technical details. To get a holistic understanding of the project as a whole, it might be worth checking the [blog posts](https://mapaction.org/using-data-engineering-to-save-lives/) I wrote about my GSOC project at MapAction.

# Table of Contents
- [Introduction](#introduction)
- [Table of Contents](#table-of-contents)
- [Project Description](#project-description)
- [Summary of the results](#summary-of-the-results)
- [Detailed track of work](#detailed-track-of-work)
  * [Stage 1: Adding 5 new osm datasets](#stage-1-adding-5-new-osm-datasets)
    + [Objective](#objective)
    + [Achieved](#achieved)
    + [Insights](#insights)
    + [Code availability](#code-availability)
  * [Stage 2: Local Refactoring](#stage-2-local-refactoring)
    + [Objective](#objective-1)
    + [Achieved](#achieved-1)
    + [Insights](#insights-1)
    + [Code availability](#code-availability-1)
  * [Stage 3: Designing New Architecture](#stage-3-designing-new-architecture)
    + [Objective](#objective-2)
    + [Achieved](#achieved-2)
    + [Insights](#insights-2)
    + [Proposed architecture availability](#proposed-architecture-availability)
  * [Stage 4: Implementing New Architecture](#stage-4-implementing-new-architecture)
    + [Objective](#objective-3)
    + [Achieved](#achieved-3)
    + [Insights](#insights-3)
    + [Code availability](#code-availability-2)
  * [Stage 5: Adding unit tests](#stage-5-adding-unit-tests)
    + [Objective:](#objective-)
    + [Achieved](#achieved-4)
    + [Insights](#insights-4)
    + [Code availability](#code-availability-3)
- [Future improvements and challenges](#future-improvements-and-challenges)
  * [Adding new countries and new datasets.](#adding-new-countries-and-new-datasets)
  * [Optimizing GCP services](#optimizing-gcp-services)
  * [Refactoring, refactoring, refactoring](#refactoring--refactoring--refactoring)
  * [Polishing the pipeline](#polishing-the-pipeline)



# Project Description

MapAction’s mission is to provide people dealing with humanitarian emergencies with supportive maps as quickly as possible. Currently, most of such maps are produced manually by experts. The problem is this process might take hours, while each spent minute costs people’s lives. Thus, automatization of map producing is mandatory. That’s why MapChef was created. MapChef works with recipes to create maps. In the wild, however, data is not represented in MapChef’s desired format. It must be prepared. And since manual data acquisition and preprocessing is time-consuming, creating a pipeline for automatization of this work is highly desired. Recently, a series of data pipelines has been implemented.

At the moment, MapAction’s data pipeline framework can deal with two types of data: country boundaries from HDX and roads from OSM. This project aims to extend this pipeline to other types of data. Achieving this will increase the quality of the automatically generated maps. As a result, MapAction will be able to provide people responding to crises with significantly more vital information immediately after an emergency.

# Summary of the results

I added nine valuable datasets to the pipeline that will allow MapAction volunteers to easily understand the locations of rivers, airports, railways, etc. Furthermore, I identified some crucial and fundamental problems in the pipeline architecture, proposed a new design and implemented it, reshaping the pipeline entirely. Besides, I optimized many local faults in the pipeline code and generalized a lot of the code. Now adding new osm datasets, for instance, requires writing ~ 20 new strings to configs instead of writing ~20 new strings to configs AND 150 strings of code.  And finally, I added 114 unit tests to verify that the behavior of various pipeline components is correct. Some of the tests revealed errors in fundamental pipeline modules.
Therefore, not only I extended the pipeline to cover more countries, but also reorganized it completely in a way that will make it significantly easier for new contributors to expand and develop it.

# Detailed track of work

## Stage 1: Adding 5 new osm datasets
### Objective
Start coding by adding 5 new osm datasets.

### Achieved

Added new osm datasets:
* rivers;
* lakes;
* airports;
* seaports;
* places.

### Insights

This stage revealed that the pipeline code was not optimal. The overall structure was relatively messy, and there were many local faults that could be improved. Thus, the need for refactoring became obvious.

### Code availability

Pull request [#42](https://github.com/mapaction/pipeline_mvp/pull/42) accumulates all the changes of this stage. They were, however, totally incorporated in [#47](https://github.com/mapaction/pipeline_mvp/pull/47).

## Stage 2: Local Refactoring
### Objective
Get rid of the most harmful, suboptimal pieces of code.

### Achieved

* Separated output format validation schemas from the overpass request configs (they were both called schemas, which brought inconsistency to the code).
* Optimized config_parser.py  by generalizing most of the function there(reduced 523 strings of code to 250).
* Refactored operators: combined all (except for adm0 and adm1) transform operators into generic DefaultTransformOperator and all admin transform operators into generic admin transform operator.
* Refactored transforms (combined most of the transforms into generic default_transform).
* Refactored osm dags. Defined a united procedure to create osm dags (now there is only one file for osm dags).
* Allowed dag creation by countries rather than only data types.
* Fixed osm extract and made it robust. Previously, osm extracts often failed after reaching the quota of  osm overpass api requests. Now upon failing the extract tasks will be launched multiple times with an exponential delay.
* Rewrote osm_query to support more sophisticated queries. Previously, only simple OR queries were supported. Now it is possible to create AND queries as well.

Also, at this stage, a few new datasets were added:
* osm seas;
* admin2 and admin3 polygon boundaries.

### Insights

Refactoring helped to organize the code in a much more generalizable and expandable way. The total amount of code was reduced by 27%. Now adding a new osm dataset requires filling configs instead of filling configs AND writing 150 strings of unnecessary code. This step also revealed the need of changing the overall structure of the pipeline.

### Code availability

Pull request [#47](https://github.com/mapaction/pipeline_mvp/pull/47) accumulates all the changes of this stage.

## Stage 3: Designing New Architecture
### Objective
Come up with a new logical, understandable and easily expandable architecture of the pipeline.

### Achieved
Created a proposal of new architecture.

### Insights
I realized that changing the overall architecture is more than possible, and besides, it shall make the lives of future pipeline developers much easier.

### Proposed architecture availability

Pull request [#43](https://github.com/mapaction/pipeline_mvp/pull/43) accumulates all the changes of this stage. To download the diagram of the new architecture, proceed to [/master/docs/pipeline_architecture_v0_3.jpg](https://raw.githubusercontent.com/mapaction/pipeline_mvp/master/docs/pipeline_architecture_v0_3.jpg).

## Stage 4: Implementing New Architecture
### Objective
Completely reorganize the whole pipeline to satisfy the requirements defined on the previous step.

### Achieved

* Created new folder structure that includes airflow_logic, map_action_logic, auxiliary_modules, configs.
* Rewrote docker-compose and Dockerfile to make the new structure accessible to the airflow server.
* Refactored dags and operators and moved them, as well as the files associated with them, to airflow_logic.
* Moved files related to MapAction specific logic, such as transform and extract logic implementation, to map_action_logic.
* Edited flake8 scripts as well as github CI to cover new entities.
* Refactored requests api module and moved it to the auxiliary_modules folder.
* Refactored requests storage access and moved it to the auxiliary_modules folder.
* Refactored requests gcp access and moved it to the auxiliary_modules folder.
* Refactored requests config access module and moved it to the auxiliary_modules folder.

### Insights

Now the pipeline is organized in a very logical and optimal way. Therefore, it is now easier for new contributors to understand the pipeline intrinsic details and to expand the existing code.

### Code availability

Pull request [#51](https://github.com/mapaction/pipeline_mvp/pull/51) accumulates all the changes of this stage.

## Stage 5: Adding unit tests
### Objective:

Add unit tests to cover the most fundamental pipeline modules.

### Achieved

Tests details:
* Implemented 9 tests for request API. No problems found.
* Implemented 21 tests for Fallback Dictionary class. An important error that leads to incorrect behavior of the config parser was revealed by one of the tests.
* Implemented a test for yaml api. No problems found.
* Implemented 87 tests for config parser. 10 of them fail, revealing various bugs that exist in config parser code.

### Insights

Testing showed that some of our backbone methods do not work in the way they shall. That jeopardizes the performance of the whole pipeline. Since we know about these faults now, it shall be easy to fix them.

### Code availability

Pull request [#51](https://github.com/mapaction/pipeline_mvp/pull/51) accumulates all the changes of this stage.



# Future improvements and challenges

There are many elements of the pipeline that could be improved or developed further. Here we briefly mention the most important of them.

## Adding new countries and new datasets.

Right now, pipeline deals with 13 countries and 12 datasets. It is highly desirable to expand it further than that.

## Optimizing GCP services

At the moment, GCP services are not organized in the most optimal way.

## Refactoring, refactoring, refactoring

While I fixed the most important problems that would slow down the whole project development otherwise, there are still some local things that might be improved. For instance, schema mapping parsing is still kind of hardcoded in the code.

## Polishing the pipeline

Despite the fact that the pipeline works well, some dags still fail. That is related to country-specific problems. In some places, certain configs are missing, etc. Such things must be fixed before utilizing the pipeline in the emergency context.









