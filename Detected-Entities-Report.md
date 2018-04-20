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
NumTiers | Integer | Number of Tiers in Application
Can be 0 if Application wasn’t in the list of Applications to query
NumNodes | Integer | Number of Nodes in Application
Can be 0 if Application wasn’t in the list of Applications to query
NumBackend | Integer | Number of Backends in Application
Can be 0 if Application wasn’t in the list of Applications to query
NumBTs | Integer | Number of Business Transactions in Application
Can be 0 if Application wasn’t in the list of Applications to query
NumSEPs | Integer | Number of Service Endpoints in Application
Can be 0 if Application wasn’t in the list of Applications to query
NumErrors | Integer | Number of Errors in Application
Can be 0 if Application wasn’t in the list of Applications to query
NumIPs | Integer | Number of Information Points in Application
Can be 0 if Application wasn’t in the list of Applications to query
ApplicationID | Integer | ID of Application in Controller
DetailLink | Hyperlink | Link to the Entity Details report
Works only if Entity Details was rendered (see 2.3 Specifying What to Do)
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
Works only if Entity Metric Graphs report was rendered
FlameGraphLink | Hyperlink | Link to the Flame Graph report
Works only if Flame Graph was rendered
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
Works only if Entity Details was rendered (see 2.3 Specifying What to Do)
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
Works only if Entity Metric Graphs report was rendered
FlameGraphLink | Hyperlink | Link to the Flame Graph report
Works only if Flame Graph was rendered
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller
Figure 44 Report table structure

## 5.Tiers.Pivot
This sheet uses data in 5.Tiers sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of APM Agents by AgentType in all Controllers, Applications and Tiers.

Column | Location | Purpose
-- | -- | -- 
Controller | Row | 
ApplicationName | Row | 
TierName | Row | 
AgentType | Column | 
TierName | Values | 

Example report showing Application with Node.js, Java and .NET APM agents:

## 6.Nodes

This sheet provides information about all Nodes in all Tiers in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NodeName | String | Name of Node
AgentType | String | Type of APM Agent
AgentVersion | String | Version of APM Agent, parsed to #.#.#.#
AgentVersionRaw | String | Version of APM Agent as reported to Controller
AgentPresent | Boolean | Whether APM Agent is present
MachineName | String | Machine Name as reported by Machine Agent
MachineAgentVersion | String | Version of Machine Agent, parsed to #.#.#.#
MachineAgentVersionRaw | String | Version of Machine Agent as reported to Controller
MachineAgentPresent | Boolean | Whether Machine Agent is present
MachineOSType | String | Type of the OS where Machine Agent is running
MachineType | String | Type of the Machine where Machine Agent is running
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application
NodeID | Integer | ID of APM Agent in Application
MachineID | Integer | ID of Machine Agent in Application
DetailLink | Hyperlink | Link to the Entity Details report
Works only if Entity Details was rendered (see 2.3 Specifying What to Do)
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
Works only if Entity Metric Graphs report was rendered
FlameGraphLink | Hyperlink | Link to the Flame Graph report
Works only if Flame Graph was rendered
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller
NodeLink | URL | Link to Node in Controller

## 6.Nodes.Type.AppAgent
This sheet uses data in 5.Nodes sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of APM Agents by AgentType and AgentVersion in all Controllers, Applications and Tiers.
Column | Location | Purpose
-- | -- | -- 
Controller | Row | 
ApplicationName | Row | 
TierName | Row | 
NodeName | Row | 
AgentPresent | Filter | Set filter to only show APM-enabled Nodes AgentPresent=True
AgentType | Column | First level of grouping
AgentVersion | Column | Second level of grouping
TierName | Values | Count

Example report showing Application with Java and .NET APM agents and their versions. This customer needs to upgrade those old agents:


## 6.Nodes.Type.MachineAgent
This sheet uses data in 5.Nodes sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Machine Agents by AgentVersion in all Controllers, Applications and Tiers.

Column | Location | Purpose
-- | -- | -- 
Controller | Row | 
ApplicationName | Row | 
TierName | Row | 
MachineName | Row | 
MachineAgentPresent | Filter | Set filter to only show Machine Agent-enabled Nodes MachineAgentPresent=True
MachineAgentVersion | Column | 
TierName | Values | Count

Example report showing Application with Machine Agents of various ages:
 
## 7.Backends
This sheet provides information about all Backends in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
BackendName | String | Name of Backend
BackendType | String | Type of Backend
NumProps | Integer | Number of properties in Backend
Prop#Name (1-7) | String | Name of the N’th property
Prop#Value (1-7) | String | Value of the N’th property
TierName | String | Name of Tier that this Backend may be resolved to
NodeName | String | Have no idea when this is set, but it is in the schema of the REST API call
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application that TierName refers to
NodeID | Integer | ID of APM Agent in Application that NodeName refers to
BackendID | Integer | ID of Backend in Application
DetailLink | Hyperlink | Link to the Entity Details report
Works only if Entity Details was rendered (see 2.3 Specifying What to Do)
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
Works only if Entity Metric Graphs report was rendered
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
BackendLink | URL | Link to Backend in Controller


## 7.Backends.Type
This sheet uses data in 7.Backends sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Backends by Type in all Controllers, Applications and Tiers.

Column | Location | Purpose
-- | -- | -- 
Controller | Row | 
ApplicationName | Row | 
BackendName | Row | 
BackendType | Column | 
BackendName | Values | Count

Example report showing fairly complex application with a lot of various Backends registered:


Further drill-down shows Custom backends. Notice how one of the exits is defined by Custom Correlation setting, great place to start investigating:


## 7.Backends.Location
This sheet uses data in 7.Backends sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Backends by location in all Controllers, Applications and Tiers. This is useful when finding Backends with same name registered in multiple places.

Column | Location | Purpose
-- | -- | -- 
BackendType | Row | 
BackendName | Row | 
Controller | Row | 
ApplicationName | Row | 
BackendName | Values | Count

An example of Backend registered in multiple Applications:
 

## 8.BTs
This sheet provides information about all Business Transactions in all Tiers in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
BTName | String | Name of Business Transaction
BTType | String | Type of Business Transaction
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application
BTID | Integer | ID of Business Transaction in Application
DetailLink | Hyperlink | Link to the Entity Details report
Works only if Entity Details was rendered (see 2.3 Specifying What to Do)
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
Works only if Entity Metric Graphs report was rendered
FlameGraphLink | Hyperlink | Link to the Flame Graph report
Works only if Flame Graph was rendered
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller
BTLink | URL | Link to Business Transaction in Controller


## 8.BTs.Type
This sheet uses data in 8.BTs sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Business Transactions by Type in all Controllers, Applications and Tiers.

Column | Location | Purpose
-- | -- | -- 
Controller | Row | 
ApplicationName | Row | 
TierName | Row | 
BTName | Row | 
BTType | Column | 
BTName | Values | Count
Figure 59 Report pivot structure
Example report of fairly complex Application with lots of Business Transactions of various types, including BT Overflow:
 

Drilling down deeper into POJO Business Transactions, we can see what they are:

## 8.BTs.Location
This sheet uses data in 8.BTs sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Business Transactions by location in all Controllers, Applications and Tiers. This is useful when finding Business Transactions with same name registered in multiple places.

Column | Location | Purpose
-- | -- | -- 
BTType | Row | 
BTName | Row | 
Controller | Row | 
ApplicationName | Row | 
TierName | Row | 
BTName | Values | Count

Example report showing custom POJO registered in multiple Application in two Controllers:


## 9.SEPs
This sheet provides information about all Service Endpoints in all Tiers in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
SEPName | String | Name of Service Endpoint
SEPType | String | Type of Service Endpoint
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application
SEPID | Integer | ID of Service Endpoint in Application
DetailLink | Hyperlink | Link to the Entity Details report
Works only if Entity Details was rendered (see 2.3 Specifying What to Do)
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
Works only if Entity Metric Graphs report was rendered
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller
SEPLink | URL | Link to Service Endpoint in Controller


## 9.SEPs.Type
This sheet uses data in 9.SEPs sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.
Default configuration provides breakdown of Service Endpoints by Type in all Controllers, Applications and Tiers.
Column | Location | Purpose
-- | -- | -- 
Controller | Row | 
ApplicationName | Row | 
TierName | Row | 
SEPName | Row | 
SEPType | Column | 
SEPName | Values | Count

Example report of Application with a LOT of Service Endpoints:
 

## 9.SEPs.Location
This sheet uses data in 9.SEPs sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.
Default configuration provides breakdown of Business Transactions by location in all Controllers, Applications and Tiers. This is useful when finding Service Endpoints with same name registered in multiple places.
Column | Location | Purpose
-- | -- | -- 
SEPType | Row | 
SEPName | Row | 
Controller | Row | 
ApplicationName | Row | 
TierName | Row | 
SEPName | Values | Count

Here is an example of Servlet Service Endpoint that should probably be ignored, shown in multiple Applications in multiple Controllers:
 

## 10.Errors
This sheet provides information about all Errors in all Tiers in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
ErrorName | String | Name of Error, raw
Can be quite long, such as “CannotCreateTransactionException : DatabaseException : SQLNestedException : NoSuchElementException”
ErrorType | String | Type of error (Error, Exception, HTTP)
HttpCode | Integer | HTTP Error Code, if ErrorType=HTTP
ErrorDepth | Integer | Depth of wrapped Exception, if ErrorType=Exception
ErrorLevel# (1-5) | String | N’th portion of the Exception, if it was nested
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application
ErrorID | Integer | ID of Error in Application
DetailLink | Hyperlink | Link to the Entity Details report
Works only if Entity Details was rendered (see 2.3 Specifying What to Do)
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
Works only if Entity Metric Graphs report was rendered
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller
ErrorLink | URL | Link to Error in Controller
Figure 69 Report table structure

## 10.Errors.Type
This sheet uses data in 10.Errors sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Errors by Type in all Controllers, Applications and Tiers.

Column | Location | Purpose
-- | -- | -- 
Controller | Row | 
ApplicationName | Row | 
TierName | Row | 
ErrorName | Row | 
ErrorType | Column | 
ErrorName | Values | Count

Example report showing Application with many types of Errors:
 


## 10.Errors.Location
This sheet uses data in 10.Errors sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Business Transactions by location in all Controllers, Applications and Tiers. This is useful when finding Errors with same name registered in multiple places.

Column | Location | Purpose
-- | -- | -- 
ErrorType | Row | 
ErrorName | Row | 
Controller | Row | 
ApplicationName | Row | 
TierName | Row | 
ErrorName | Values | Count

Example report showing interestingly unique Exception showing up across multiple Applications in multiple Controllers:
 


## 10. Information Points
This sheet provides information about all Information Points all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
IPName | String | Name of Information Point
IPType | String | Type of Information Point (Java, .NET)
ApplicationID | Integer | ID of Application in Controller
IPID | Integer | ID of Information Point in Application
DetailLink | Hyperlink | Link to the Entity Details report
Works only if Entity Details was rendered (see 2.3 Specifying What to Do)
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
Works only if Entity Metric Graphs report was rendered
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
IPLink | URL | Link to Information Point in Controller

## 11.Information Points.Type
This sheet uses data in 10. Information Points sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Errors by Type in all Controllers, Applications and Tiers.

Column | Location | Purpose
-- | -- | -- 
Controller | Row | 
ApplicationName | Row | 
IPName | Row | 
IPType | Column | 
IPName | Values | Count

Example report showing Application with some Information Points:
 

