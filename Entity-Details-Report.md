# Overview
"Entity Timeline View" is part of Entity Details report that is generated for Application and all of its Tiers, Nodes, Business Transactions, Backends, Service Endpoints and Errors. 

It provides a single-pane view into many things, including:
* 1-minute granularity Metrics in the 1 hour time frame for each hour in the exported range
* Filterable list of Events and Health Rule Violations, arranged in the timeline of that hour, with details of the Event
* Filterable list of Snapshots, broken by Business Transaction and User Experience, arranged in the timeline of that hour, and hotlinked to the specific Snapshot

The sets of metrics are driven by EntityMetricsExtractMapping.csv. See [Metric Sets](Metric-Sets) for more information.

# Report File Locations
Entity Details reports are produced when any of the Input\Snapshots|Flowmaps|Metrics|Events=True and Output.EntityDetails=True. 

Entity Metric Graphs report has the following file format `Report\<Controller>\<Application>\<APP|TIER|NODE|BT|BACK|ERR|SEP>\EntityDetails.<ControllerName>.<ApplicationName>.<EntityName>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `Report\demo2.appdynamics.com\ECommerce.41\APP\demo2Ecommerce.2017091914-2017091916.demo2.appdynamics.com.ECommerce.41.xlsx`

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[\<Entity Type\> Graphs](#4app5tiers6nodes7backends8bts9seps10errors11ipsgraphname) | 
[\<Entity Type\>Calls Scatter](#4app5tiers6nodes7backends8bts9seps11ipscalls-scatter) | 
[Entity Metrics](#entitymetrics) | 

## 1.Parameters

This sheet describes the parameters of the extraction and reporting job that produced this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
UserName | String | User that was used to retrieve data from the Controller
Application | String | Name of Application that was queried
ApplicationID | Integer | ID of Application in Controller
Status | String | Whether Application was successfully queried

## 2.Contents
This sheet provides quick access to the contents of this report and provides at-a-glance number of rows in each of the sheet’s tables.

Column | Data Type | Purpose
-- | -- | -- 
Sheet Name | String | Name of the sheet in the report
Num Entities | Integer | Number of Entities in that sheet
Link | Hyperlink | Link to the sheet in the report

## 3.Controllers
This sheet provides information about Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
UserName | String | User that was used to retrieve data from the Controller
Version | String | Version of the Controller
NumApps | Integer | Number of APM Applications registered in the Controller
ControllerLink | URL | Link to Controller

## 4.Calls and Response
This sheet provides full range and hourly breakdowns identical to those in [Entity Metrics] (Entity-Metrics-Report) report, only for this specific Entity.

## 5.Activity Flow
This sheet represents the Grid View of the Flow Map in the Controller identical to those in [Entity Metrics] (Entity-Metrics-Report) report, only for this specific Entity.

## 6.Timeline


## 7.Events
This sheet provides data identical to that in [Events and Health Rule Violations](Events-and-Health-Rule-Violations-Report) report, filtered to Events applicable to this Entity.

## 8.Snapshots
This sheet provides data identical to that in [Snapshots](Snapshots-Report) report, filtered to Snapshots applicable to this Entity.

