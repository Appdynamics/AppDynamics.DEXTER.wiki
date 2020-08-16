# Overview
Registered APM Metrics report shows list of all metrics registereb by nodes and tiers and business transactions in APM Application, and also tells you whether they had any reported values in last hour of the reporting interval.

This makes it useful to see where Metric Registration limits might be getting hit.

Registered APM Metrics report is produced when:
* Job file included at least one APM application [Target.Type](Job-File#type-string)=`APM`
* List of Metrics is extracted via [Input.MetricsList](Job-File#metricslist-boolean)=`true`
* Report is requested via [Output.MetricsList](Job-File#metricslist-boolean-1)=`true`

# Report File Locations
Registered APM Metrics report has the following file name:

    Report\MetricsList.<Job File Name>.<Start Date and Time in yyyyMMddHHmm>.<Number Of Hours Spanned By Report>.xlsx

For example: 

    MetricsList.demodev.all.metr.202008042000.2.xlsx
    
That report links to the individual reports for each APM Application:

    Report\<Controller>\<Application>\MetricsList.<ControllerName>.<ApplicationName>.xlsx

For example:

    Report\dev.demo.appdynamics.com\ECommerce.6\METRLIST\MetricsList.dev.demo.appdynamics.com.ECommerce.6.xlsx

# Data File Locations
The data for the report is in the following files:

* Report\ENT\controllers.csv
* Report\METRLISTAPM\metricslist.csv
* Report\METRLISTAPM\metricssummary.csv (Full list)
* Report\<Controller>\<Application>\METRLIST\metricslist.csv (List for specific application)

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[4.Applications.All](#4applicationsall) | 
[5.Metrics.Summary](#TODO) | [5.Metrics.Summary.Type](#TODO)
[6.Metrics](#TODO) | [6.Metrics.Type](#TODO), [6.Metrics.BT](#TODO), [6.Metrics.Tier](#TODO), [6.Metrics.Node](#TODO)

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
NumApps | Integer | Number of All Applications registered in the Controller
NumAPMApps | Integer | Number of APM Applications registered in the Controller
NumWEBApps | Integer | Number of WEB Applications registered in the Controller
NumMOBILEApps | Integer | Number of MOBILE Applications registered in the Controller
NumIOTApps | Integer | Number of IoT Applications registered in the Controller
NumSIMApps | Integer | Number of SIM Applications registered in the Controller
NumBIQApps | Integer | Number of BIQ Applications registered in the Controller
NumDBApps | Integer | Number of DB Applications registered in the Controller
ControllerLink | URL | Link to Controller

# 4.Applications.All
This sheet lists all Applications of any Type in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
Description | String | Description of Application, if set
Type | String | Type of the Application
Types | Array | Types of Application in this application. Most commonly seen are APM and WEB grouped together
CreatedBy | String | Who created this Application
CreatedOn | DateTime | When the Application was created, local time
CreatedOnUtc | DateTime | When the Application was created, UTC time
UpdatedBy | String | Who updated this Application last
UpdatedOn | DateTime | When the Application was updated, local time
UpdatedOnUtc | DateTime | When the Application was updated, UTC time
ApplicationID | Integer | ID of Application in Controller
ParentApplicationID | Integer | ID of Parent Application. Used by MOBILE Applications

# 5.Metrics.Summary
This sheet lists numbers of metrics under top level part of hierarchy for all Applications.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
MetricPrefix | String | First segment of the metric path
NumAll | Integer | Number of metrics registered under this MetricPrefix, total
NumActivity | Integer | Number of metrics registered under this MetricPrefix with activity
NumNoActivity | Integer | Number of metrics registered under this MetricPrefix without activity
ApplicationID | Integer | ID of Application in Controller
MetricsListLink | Hyperlink | Link to the Metrics List report for this Application

# 5.Metrics.Summary.Type
This sheet uses data in 5.Metrics.Summary sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of APM Agents by AgentType in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | Controller | | 
 | | ApplicationName | | 
 | | MetricPrefix | | 
 | | | All (Sum) | 
 | | | Activity (Sum) | 
 | | | NoActivity (Sum) | 

Example report:

![](../blob/master/docs/reports/RegisteredMetricsAPM/5.Metrics.Summary.Type?raw=true)
[Full Size](../blob/master/docs/reports/RegisteredMetricsAPM/5.Metrics.Summary.Type?raw=true)

# 6.Metrics
TODO

# 6.Metrics.Type
TODO

# 6.Metrics.BT
TODO

# 6.Metrics.Tier
TODO

# 6.Metrics.Node
TODO