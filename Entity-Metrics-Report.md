# Overview
Entity Metrics report shows summary and graphs for all Metrics for each and every detected Application, Tier, Node, Business Transaction, Backend, Service Endpoint, Errors and Information Point. 

This makes it very valuable in times when you want to rapidly assess hundreds of Applications, Tiers and Business Transactions and see which ones need your attention.

The scatter plot chart above each table provides description of Calls vs Response for each row. As the table is filtered, the data in the chart will change.

# Report File Locations
Entity Metrics report is produced when Input\Metrics=True and Output.EntityMetrics=True.

Entity Metrics report has the following file format `Report\EntityMetrics.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `demo2Ecommerce.2017091914-2017091916.EntityMetrics.xlsx`

# Data File Locations
The data for the report is in the following files:

* Report\METR\APP.entities.full.csv
* Report\METR\APP.entities.hour.csv
* Report\METR\BACK.entities.full.csv
* Report\METR\BACK.entities.hour.csv
* Report\METR\BT.entities.full.csv
* Report\METR\BT.entities.hour.csv
* Report\METR\ERR.entities.full.csv
* Report\METR\ERR.entities.hour.csv
* Report\METR\NODE.entities.full.csv
* Report\METR\NODE.entities.hour.csv
* Report\METR\SEP.entities.full.csv
* Report\METR\SEP.entities.hour.csv
* Report\METR\TIER.entities.full.csv
* Report\METR\TIER.entities.hour.csv

# Overview
Detected Entities report shows information about each and every detected Entity (Application, Tier, Node, Business Transaction, Backend, Service Endpoint, Errors and Information Point)

# Report File Locations
Detected Entities report is produced when Output.DetectedEntities=True. It uses detected metadata data that is always extracted. 

Detected 

Detected Entities report has the following file format `Report\DetectedEntities.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `demo2Ecommerce.2017091914-2017091916.DetectedEntities.xlsx`

# Data File Locations
The data for the report is in the following files:

* "Report\ENT\applications.csv"
* "Report\ENT\backends.csv"
* "Report\ENT\businesstransactions.csv"
* "Report\ENT\controllers.csv"
* "Report\ENT\errors.csv"
* "Report\ENT\nodes.csv"
* "Report\ENT\serviceendpoints.csv"
* "Report\ENT\tiers.csv"

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[5.Tiers](#5tiers) | [5.Tiers.Type](#5tierstype)
[6.Nodes](#6nodes) | [6.Nodes.Type.AppAgent](#6nodestypeappagent)<br/>[6.Nodes.Type.MachineAgent](#6nodestypemachineagent)
[7.Backends](#7backends) | [7.Backends.Type](#7backendstype)
[8.BTs](#8bts) | [8.BTs.Type](#8btstype)<br/>[8.BTs.Location](#8btslocation)
[9.SEPs](#9seps) | [9.SEPs.Type](#9sepstype)<br/>[9.SEPs.Location](#9sepslocation)
[10.Errors](#10errors) | [10.Errors.Type](#10errorstype)<br/>[10.Errors.Location](#10errorslocation)
[11.Information Points](#11-information-points) | [11.Information Points.Type](#11information-pointstype)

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