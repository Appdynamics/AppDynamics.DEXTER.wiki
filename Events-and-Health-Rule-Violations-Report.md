# Overview
It provides information about Events and Health Rule Violations in the requested time range in all Applications.

# Report File Locations
Events and Health Rule Violations report is produced when Input\Events=True and Output.Events=True

Events and Health Rule Violations report has the following file format `Report\Events.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `demo2Ecommerce.2017091914-2017091916.Events.xlsx`

# Data File Locations
The data for the report is in the following files:

* Report\EVT\application.events.csv
* Report\EVT\events.csv
* Report\EVT\hrviolationevents.csv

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
