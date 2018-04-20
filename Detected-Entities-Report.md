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
# Entities | Integer | Number of Entities in that sheet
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

## 4.Applications
This sheet provides information about all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
Description | String | Description of Application, if set
NumTiers | Integer | Number of Tiers in Application. Can be 0 if Application wasn’t in the list of Applications to query
NumNodes | Integer | Number of Nodes in Application. Can be 0 if Application wasn’t in the list of Applications to query
NumBackend | Integer | Number of Backends in Application. Can be 0 if Application wasn’t in the list of Applications to query
NumBTs | Integer | Number of Business Transactions in Application. Can be 0 if Application wasn’t in the list of Applications to query
NumSEPs | Integer | Number of Service Endpoints in Application. Can be 0 if Application wasn’t in the list of Applications to query
NumErrors | Integer | Number of Errors in Application. Can be 0 if Application wasn’t in the list of Applications to query
NumIPs | Integer | Number of Information Points in Application. Can be 0 if Application wasn’t in the list of Applications to query
ApplicationID | Integer | ID of Application in Controller
DetailLink | Hyperlink | Link to the Entity Details report
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
Works only if Entity Metric Graphs report was rendered
FlameGraphLink | Hyperlink | Link to the Flame Graph report
FlameChartLink | Hyperlink | Link to the Flame Chart report
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller

## 5.Tiers
This sheet provides information about all Tiers in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
TierType | String | Type of Tier
Description | String | Description of Tier, if set
AgentType | String | Type of Agent reporting to this Tier
NumNodes | Integer | Number of Nodes in Tier
NumBTs | Integer | Number of Business Transactions in Application
NumSEPs | Integer | Number of Service Endpoints in Application
NumErrors | Integer | Number of Errors in Application
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application
DetailLink | Hyperlink | Link to the Entity Details report
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
FlameGraphLink | Hyperlink | Link to the Flame Graph report
FlameChartLink | Hyperlink | Link to the Flame Chart report
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller
