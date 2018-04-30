# Overview
"Entity Timeline View" is part of Entity Details report that is generated for Application and all of its Tiers, Nodes, Business Transactions, Backends, Service Endpoints and Errors. 

Entity Timeline provides a chronological visualization of Events and Snapshots, enabling identification of re-occurring or persistent issues.

It provides a single-pane view into many things, including:
* 1-minute granularity Metrics in the 1 hour time frame for each hour in the exported range
* Filterable list of Events and Health Rule Violations, arranged in the timeline of that hour, with details of the Event
* Filterable list of Snapshots, broken by Business Transaction and User Experience, arranged in the timeline of that hour, and hotlinked to the specific Snapshot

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
[4.Calls and Response](#4calls-and-response) | 
[5.Activity Flow](#5activity-flow) | 
[6.Timeline](#6timeline) | 
[7.Events](#7events) | 
[8.Snapshots](#8snapshots) | 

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
This sheet provides full range and hourly breakdowns identical to those in [Entity Metrics](Entity-Metrics-Report) report, only for this specific Entity.

## 5.Activity Flow
This sheet represents the Grid View of the Flow Map in the Controller identical to those in [Entity Metrics](Entity-Metrics-Report) report, only for this specific Entity.

## 6.Timeline
This sheet provides consolidated view of Metrics, Events and Snapshots for this Entity.

Each hour range is represented with 60 columns, one per minute, with Metric graph above it. 

Each hourly range can be collapsed with outline feature:

![](../blob/master/docs/reports/EntityDetails/6.Timeline.TransactionMetricGraphs.png?raw=true)
[Full Size](../blob/master/docs/reports/EntityDetails/6.Timeline.TransactionMetricGraphs.png?raw=true)

The Events table selector allows filtering of events with following columns:

Column | Data Type | Purpose
-- | -- | -- 
Type | String | Type of the Event
SubType | String | Subtype of the Event as reported by Controller
Tier | String | Name of Tier to which this Event applies, if applicable
BT | String | Name of Business Transaction to which this Event applies, if applicable
TriggeredEntityType | String | Type of Entity that triggered this Event

The Events are listed in the minute ranges. Multiple Events in single minute result in multiple vertical entries stacked up on top of each other. 

Each Event can be Error (E), Warning (W) or Info (I)

If there are multiple Events in the row, there is a grouping collapse area on the left. The first row also contains UNDERLINE under the letter.

Clicking on Event takes you to the 7.Events sheet.

In this example, the multiple rows of the APPLICATION_ERROR for ECommerce-Services are collapsed. Note the single Warning (W) event for diagnostic session for Fetch Data at minute 0 and another one for Login at minute 4, without any underlines. Compare with Application Error having multiple Events per minute, and Custom Service Availability events, 2 Error and 2 Info per minute:
 
![](../blob/master/docs/reports/EntityDetails/6.Timeline.EventsTable.png?raw=true)
[Full Size](../blob/master/docs/reports/EntityDetails/6.Timeline.EventsTable.png?raw=true)

The Snapshots table selector allows filtering of events with following columns:

Column | Data Type | Purpose
-- | -- | -- 
Tier | String | Name of Tier for Snapshot
BT | String | Name of Business Transaction for Snapshot
Experience | String | User Experience of Snapshot

The Snapshots are listed in the minute ranges. Multiple Snapshots in single minute result in multiple vertical entries stacked up on top of each other. 

Each Snapshot can be Normal (N), Slow (S) or Very Slow (V), Stall (X) or Error (E).

If there are multiple Snapshots in the row, there is a grouping collapse area on the left. The first row also contains UNDERLINE under the letter.

Each Snapshot has a Flyout comment that can be seen when hovering over it with more details.

Clicking on Snapshot takes you to the 8.Snapshots sheet.

In this example the table is filtered to Checkout and to remove Normal snapshots, and Very Slow transaction is shown with the Call Graphs (Flow Map):

![](../blob/master/docs/reports/EntityDetails/6.Timeline.SnapshotsTable.png?raw=true)
[Full Size](../blob/master/docs/reports/EntityDetails/6.Timeline.SnapshotsTable.png?raw=true)

## 7.Events
This sheet provides data identical to that in [Events and Health Rule Violations](Events-and-Health-Rule-Violations-Report) report, filtered to Events applicable to this Entity.

## 8.Snapshots
This sheet provides data identical to that in [Snapshots](Snapshots-Report) report, filtered to Snapshots applicable to this Entity.

