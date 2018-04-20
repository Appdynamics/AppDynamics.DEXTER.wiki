# Overview
Snapshots Report provides information about Snapshots, Segments, Exit Calls, traversed Service Endpoints and Business Data for all Snapshots.

Because of the large volume of data, the report is split into two Excel files. All Call Graph data is in [Snapshot Method Calls](Snapshot-Method-Calls) report.

# Report File Locations
Snapshot report is produced when Input\Snapshots=True and Output.Snapshots=True. 

Snapshots report that includes Snapshots, Segments, Exit Calls, traversed Service Endpoints and Business Data has the following file format: `Report\Snapshots.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `Snapshots.demo1demo2.ECommerce.2017123001-2017123003.xlsx`

# Data File Locations
The data for the report is in the following files:

* Report\SNAP\application.snapshots.csv
* Report\SNAP\snapshots.businessdata.csv
* Report\SNAP\snapshots.csv
* Report\SNAP\snapshots.errors.csv
* Report\SNAP\snapshots.exits.csv
* Report\SNAP\snapshots.segments.csv
* Report\SNAP\snapshots.serviceendpoints.csv

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[4.Appplications](#4applications) | 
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
