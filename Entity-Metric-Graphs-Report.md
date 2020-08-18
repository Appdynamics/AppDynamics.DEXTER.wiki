# Overview
Entity Metrics report shows graphs for all Metrics for Application, Tiers, Nodes, Business Transactions, Backends, Service Endpoints, Errors and Information Points for APM Applications.

The report graphs are only produced for Entities that had some metric activity (HasActivity=True in EntityMetrics report).

The sets of metrics are driven by EntityMetricsExtractMapping.csv. See [Metric Sets](Metric-Sets) for more information.

You can also watch this training video:

[![AppDynamics DEXTER - Entity Metrics](../blob/master/docs/video/VideoThumbnail.png?raw=true)](https://youtu.be/HSRZM-sbZuU "AppDynamics DEXTER - Entity Metrics")

Entity Metric Graphs report is produced when:
* Job file included at least one APM application [Target.Type](Job-File#type-string)=`APM`
* Metadata is extracted via [Input.DetectedEntities](Job-File#detectedentities-boolean)=`true`
* Metrics are extracted via [Input.Metrics](Job-File#metrics-boolean)=`true`
* Metrics are specified via [Input.MetricsSelectionCriteria](Job-File#metricsselectioncriteria-array-of-strings)
* Report is requested via [Output.EntityMetricGraphs](Job-File#entitymetricgraphs-boolean)=`true`

# Report File Locations
Entity Metric Graphs report has the following file name:

    Report\<Controller>\<Application>\<APP|TIER|NODE|BT|BACK|ERR|SEP|IP>\MetricGraphs.<APP|TIER|NODE|BT|BACK|ERR|SEP|IP>.<ControllerName>.<ApplicationName>.<EntityName>.<Start Date and Time>-<End Date and Time>.xlsx

For example:

    APP\MetricGraphs.APP.demo1.appdynamics.com.ECommerce.66.2017111020-2017111022.xlsx

# Data File Locations
The data for the report is in the following files:

## APM
For APM Applications:

* Report\METRAPM\APP.\<Metric Folder Name\>.metricvalues.csv
* Report\METRAPM\TIER.\<Metric Folder Name\>.metricvalues.csv
* Report\METRAPM\NODE.\<Metric Folder Name\>.metricvalues.csv
* Report\METRAPM\BT.\<Metric Folder Name\>.metricvalues.csv
* Report\METRAPM\BACK.\<Metric Folder Name\>.metricvalues.csv
* Report\METRAPM\ERR.\<Metric Folder Name\>.metricvalues.csv
* Report\METRAPM\SEP.\<Metric Folder Name\>.metricvalues.csv
* Report\METRAPM\IP.\<Metric Folder Name\>.metricvalues.csv
* Report\METRAPM\IP.\<Metric Folder Name\>.metricvalues.csv

## SIM
For SIM Machines: 

* METRSIM\MACHINE.*.metricvalues.csv"
* METRSIM\NIC.*.metricvalues.csv"

## DB
For databases: 

* Report\METRDB\STAT.*.metricvalues.csv

## BIQ
For BIQ metrics and business journeys:

* METRBIQ\BIZJOURN.*.metricvalues.csv
* SAVEDSRCH.BIQMETRALL.metricvalues.csv


## WEB
For Web pages and ajax requests:

* METRWEB\PAGE.*.metricvalues.csv
* METRWEB\VIRTPAGE.*.metricvalues.csv
* METRWEB\WEBAPP.*.metricvalues.csv
* METRWEB\IFRAME.*.metricvalues.csv

## MOBILE
For Network Requests:

* Report\METRMOBILE\MOBILEAPP.*.metricvalues.csv
* Report\METRMOBILE\NR.*.metricvalues.csv

# Data Schema
![](../blob/master/docs/reports/Schema/APMMetricsAndFlowmaps.png?raw=true)
[Full Size](../blob/master/docs/reports/Schema/APMMetricsAndFlowmaps.png?raw=true)

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[\<Entity Type\> Graphs](#4app5tiers6nodes7backends8bts9seps10errors11ipsgraphname) | 
[\<Entity Type\>Calls Scatter](#4app5tiers6nodes7backends8bts9seps11ipscalls-scatter) | 
[Entity Metrics](#entitymetrics) | 

# 1.Parameters
This sheet describes the parameters of the extraction and reporting job that produced this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
UserName | String | User that was used to retrieve data from the Controller
Application | String | Name of Application that was queried
ApplicationID | Integer | ID of Application in Controller
ApplicationType | String | Type of the Application

# 2.Contents
This sheet provides quick access to the contents of this report and provides at-a-glance number of rows in each of the sheet's tables.

Column | Data Type | Purpose
-- | -- | -- 
Sheet Name | String | Name of the sheet in the report
Num Entities | Integer | Number of Entities in that sheet
Link | Hyperlink | Link to the sheet in the report

# 3.Controllers
This sheet provides information about Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
Version | String | Version of the Controller
VersionDetail | String | Full version string of the Controller
NumApps | Integer | Number of all APM Applications registered in the Controller
NumAPMApps | Integer | Number of APM Applications registered in the Controller
NumWEBApps | Integer | Number of WEB Applications registered in the Controller
NumMOBILEApps | Integer | Number of MOBILE Applications registered in the Controller
NumIOTApps | Integer | Number of IoT Applications registered in the Controller
NumSIMApps | Integer | Number of SIM Applications registered in the Controller
NumBIQApps | Integer | Number of BIQ Applications registered in the Controller
NumDBApps | Integer | Number of DB Applications registered in the Controller
ControllerLink | URL | Link to Controller

# 4.App\|5.Tiers\|6.Nodes\|7.Backends\|8.BTs\|9.SEPs\|10.Errors\|11.IPs.\<GraphName\>
This sheet provides consolidated view of all Metrics available for this Entity for this metric Graph. Each Graph defined in the EntityMetricsExtractMapping.csv is on a separate sheet

Each Entity that had activity has a series of rows.

Each hour range is represented with the graph with the relevant metrics.

![](../blob/master/docs/reports/EntityMetricGraphs/4.Applications.CallsAndResponse.png?raw=true)
[Full Size](../blob/master/docs/reports/EntityMetricGraphs/4.Applications.CallsAndResponse.png?raw=true)

It is possible to see other graphs, like on this JVM GC graph for Nodes:

![](../blob/master/docs/reports/EntityMetricGraphs/6.Nodes.JVMGCGCMemPool.png?raw=true)
[Full Size](../blob/master/docs/reports/EntityMetricGraphs/6.Nodes.JVMGCGCMemPool.png?raw=true)

# 4.App\|5.Tiers\|6.Nodes\|7.Backends\|8.BTs\|9.SEPs\|11.IPs.Calls Scatter
This sheet provides ART vs CPM and ART vs EPM scatter plots using Metrics available for this Entity

Each Entity that had activity has a series of rows.

Each hour range is represented with the graph with the relevant metrics.

![](../blob/master/docs/reports/EntityMetricGraphs/4.Applications.CallsScatter.png?raw=true)
[Full Size](../blob/master/docs/reports/EntityMetricGraphs/4.Applications.CallsScatter.png?raw=true)

# Entity.Metrics
All data for the metric graphs specified in the mapping file is stored in this sheet.
