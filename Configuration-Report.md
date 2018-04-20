# Overview
Configuration report provides information about Controller Settings and Application configuration.
Entity Metrics report shows summary for all Metrics for each transactional metrics for every detected Application, Tier, Node, Business Transaction, Backend, Service Endpoint, Errors and Information Point. 

This makes it very valuable in times when you want to rapidly assess hundreds of Applications, Tiers and Business Transactions and see which ones need your attention.

The scatter plot chart above each table provides description of Calls vs Response for each row. As the table is filtered, the data in the chart will change.

# Report File Locations
Configuration report is produced when Input\Configuration=True and Output.Configuration=True. 

Configuration report has the following file format `Report\Configuration.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `demo2Ecommerce.2017091914-2017091916.Configuration.xlsx`

# Data File Locations
The data for the report is in the following files:

* Report\CFG\agent.properties.csv
* Report\CFG\application.configuration.csv
* Report\CFG\backend.rules.csv
* Report\CFG\btdiscovery.rules.csv
* Report\CFG\btentry.rules.csv
* Report\CFG\bts.configuration.csv
* Report\CFG\callgraphs.configuration.csv
* Report\CFG\controller.settings.csv
* Report\CFG\customexit.rules.csv
* Report\CFG\datacollectors.http.csv
* Report\CFG\datacollectors.midc.csv
* Report\CFG\healthrules.csv
* Report\CFG\infopoints.csv
* Report\CFG\tiers.configuration.csv

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[4.Applications](#4applications), [4.Applications.Hourly](#4applicationshourly) | [4.Applications.Pivot](#4applicationspivot)
[4.Applications.Activity Flow](#4applicationsactivity-flow) | 
[5.Tiers](#5tiers) [5.Tiers.Hourly](#5tiershourly) | [5.Tiers.Pivot](#5tierspivot)
[5.Tiers.Activity Flow](#5tiersactivity-flow) | 
[6.Nodes](#6nodes), [6.Nodes.Hourly](#6nodeshourly) | [6.Nodes.Pivot](#6nodespivot)
[6.Nodes.Activity Flow](#6nodesactivity-flow) | 
[7.Backends](#7backends), [7.Backends.Hourly](#7backendshourly) | [7.Backends.Pivot](#7backendspivot)
[7.Backends.Activity Flow](#7backendsactivity-flow) | 
[8.BTs](#8bts), [8.BTs.Hourly](#8btshourly) | [8.BTs.Pivot](#8btspivot)
[8.BTs.Activity Flow](#8btsactivity-flow) | 
[9.SEPs](#9seps), [9.SEPs.Hourly](#9sepshourly) | [9.SEPs.Pivot](#9sepspivot)
[10.Errors](#10errors), [10.Errors.Hourly](#10errorshourly) | [10.Errors.Pivot](#10errorspivot)
[11.Information Points](#11information-points), [11.Information Points.Hourly](#11information-pointshourly) | [11.Information Points.Pivot](#11information-pointspivot)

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
