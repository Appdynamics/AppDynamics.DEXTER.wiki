# Overview
Detected SIM Entities report shows information about each and every detected Entity (Tier, Node, Machine, Network Adapter, CPU, Disk, Container and Process ) in SIM applications.

It is only generated if user requested SIM application (ApplicationType=SIM) in Target in Job File.

# Report File Locations
Detected SIM Entities report is produced when Output.DetectedEntities=True and when the SIM application was queried.

Detected SIM Entities report has the following file format `Report\DetectedEntities.SIM.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `DetectedEntities.SIM.demo1demo2.withSIM.201807202100-201807202110.xlsx`

# Data File Locations
The data for the report is in the following files:

* "Report\SIMENT\applications.csv"
* "Report\SIMENT\machinecontainers.csv"
* "Report\SIMENT\machinecpus.csv"
* "Report\SIMENT\machinenetworks.csv"
* "Report\SIMENT\machineprocesses.csv"
* "Report\SIMENT\machineproperties.csv"
* "Report\SIMENT\machines.csv"
* "Report\SIMENT\machinevolumes.csv"
* "Report\SIMENT\nodes.csv"
* "Report\SIMENT\tiers.csv"

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[4.Appplications](#4applications) | 
[5.Tiers](#5tiers) | [5.Tiers.Type](#5tierstype)
[6.Nodes](#6nodes) | [6.Nodes.Type.AppAgent](#6nodestypeappagent)<br/>[6.Nodes.Type.MachineAgent](#6nodestypemachineagent)
[6.Node Startup Options](#6node-startup-options) | [6.Node Startup Options.Type](#6node-startup-optionstype)<br/>[6.Node Startup Options.Location](#6node-startup-optionslocation)
[6.Node VM Properties](#6node-vm-properties) | [6.Node VM Properties.Type](#6node-vm-propertiestype)<br/>[6.Node VM Properties.Location](#6node-vm-propertieslocation)
[6.Node Env Variables](#6node-env-variables) | [6.Node Env Variables.Type](#6node-env-variablestype)<br/>[6.Node Env Variables.Location](#6node-env-variableslocation)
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

## 4.Applications
This sheet provides information about all SIM Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
Description | String | Description of Application, if set
NumTiers | Integer | Number of Tiers in Application
NumNodes | Integer | Number of Nodes in Application
NumMachines | Integer | Number of Machines in Application
NumSAs | Integer | Number of Service Availability configurations. Not currently implemented
NumSAEvents | Integer | Number of Service Availability events. Not currently implemented
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller

## 5.Tiers
This sheet provides information about all Tiers in all SIM Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NumSegments | Integer | Number of segments in the TierName (Separated by `|`)
NumNodes | Integer | Number of Nodes in this Tier
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller

## 6.Nodes
This sheet provides information about all Nodes in all Tiers in all SIM Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NodeName | String | Name of Node
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application
NodeID | Integer | ID of APM Agent in Application
MachineID | Integer | ID of Machine Agent in Application
ApplicationLink | URL | Link to Application in Controller

## 7.Machines
This sheet provides information about all Machines in all Tiers in all SIM Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NodeName | String | Name of Node
MachineName | String | Name of Machine
MachineType | String | Type of Machine (PHYSICAL, CONTAINER_AWARE, CONTAINER)
IsHistorical | Boolean | Not sure what this is
IsEnabled | Boolean | Is SIM enabled
DynamicMonitoringMode | String | Type of dynamic monitoring (KPI, UNKNOWN)
HostMachineID | String | ID of the host machine (if MachineType=CONTAINER)
DotnetCompatibilityMode | Boolean | Is .NET Compatibility mode set
ForceMachineInstanceRegistration | Boolean | Not sure what this is
AgentConfigFeatures | String | List of SIM features enabled
ControllerConfigFeatures | String | List of SIM features enabled
MemPhysical | Integer | Amount of Physical Memory
MemSwap | Integer | Amount of Swap Memory
MachineInfo | String | OS Information
JVMInfo | String | JVM Information (I think of Machine Agent)
InstallDirectory | String | Machine Agent Installation folder
AgentVersion | String | Version of Machine Agent, parsed to #.#.#.#
AgentVersionRaw | String | Version of Machine Agent as reported to Controller
AutoRegisterAgent | Boolean | Not sure what this is
AgentType | String | Type of Agent
APMApplicationName | String | Name of APM Application this Machine Agent is registered to
APMTierName | String | Name of APM Tier this Machine Agent is registered to
APMNodeName | String | Name of APM Node this Machine Agent is registered to
NumProps | Integer | Number of properties in Machine
NumTags | Integer | Number of tags in Machine
NumCPUs | Integer | Number of CPUs in Machine
NumVolumes | Integer | Number of Volumes in Machine
NumNetworks | Integer | Number of Network Adapters in Machine
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application that TierName refers to
NodeID | Integer | ID of APM Agent in Application that NodeName refers to
MachineID | Integer | ID of Machine in Application
ApplicationLink | URL | Link to Application in Controller

## 7.Backends.Type
This sheet uses data in 7.Backends sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Backends by Type in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 BackendType | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | BackendName | | 
 | | | BackendName (Count) | 

Example report showing fairly complex application with a lot of various Backends registered:

![](../blob/master/docs/reports/DetectedEntities/7.Backends.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/7.Backends.Type.png?raw=true)

Further drill-down shows Custom backends. Notice how one of the exits is defined by Custom Correlation setting, great place to start investigating:

![](../blob/master/docs/reports/DetectedEntities/7.Backends.Type.Drilldown.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/7.Backends.Type.Drilldown.png?raw=true)

## 7.Backends.Location
This sheet uses data in 7.Backends sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Backends by location in all Controllers, Applications and Tiers. This is useful when finding Backends with same name registered in multiple places.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | BackendType | | | 
 | | BackendName | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | | BackendName (Count) | 

An example of Backend registered in multiple Applications:

![](../blob/master/docs/reports/DetectedEntities/7.Backends.Location.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/7.Backends.Location.png?raw=true)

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
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
FlameGraphLink | Hyperlink | Link to the Flame Graph report
FlameChartLink | Hyperlink | Link to the Flame Chart report
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller
BTLink | URL | Link to Business Transaction in Controller

## 8.BTs.Type
This sheet uses data in 8.BTs sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Business Transactions by Type in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 BTType | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | TierName | | 
 | | BTName | | 
 | | | BTName (Count) | 

Example report of fairly complex Application with lots of Business Transactions of various types, including BT Overflow:

![](../blob/master/docs/reports/DetectedEntities/8.BTs.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/8.BTs.Type.png?raw=true)

Drilling down deeper into POJO Business Transactions, we can see what they are:

![](../blob/master/docs/reports/DetectedEntities/8.BTs.Type.Drilldown.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/8.BTs.Type.Drilldown.png?raw=true)

## 8.BTs.Location
This sheet uses data in 8.BTs sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Business Transactions by location in all Controllers, Applications and Tiers. This is useful when finding Business Transactions with same name registered in multiple places.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | BTType | | 
 | | BTName | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | TierName | | 
 | | | BTName (Count) | 

Example report showing custom POJO registered in multiple Application in two Controllers:

![](../blob/master/docs/reports/DetectedEntities/8.BTs.Location.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/8.BTs.Location.png?raw=true)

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
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller
SEPLink | URL | Link to Service Endpoint in Controller

## 9.SEPs.Type
This sheet uses data in 9.SEPs sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Service Endpoints by Type in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 SEPType | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | TierName | | 
 | | SEPName | | 
 | | | SEPName (Count) | 

Example report of Application with a LOT of Service Endpoints:

![](../blob/master/docs/reports/DetectedEntities/9.SEPs.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/9.SEPs.Type.png?raw=true)

## 9.SEPs.Location
This sheet uses data in 9.SEPs sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Business Transactions by location in all Controllers, Applications and Tiers. This is useful when finding Service Endpoints with same name registered in multiple places.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | SEPType | | 
 | | SEPName | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | TierName | | 
 | | | SEPName (Count) | 

Here is an example of Servlet Service Endpoint that should probably be ignored, shown in multiple Applications in multiple Controllers:

![](../blob/master/docs/reports/DetectedEntities/9.SEPs.Location.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/9.SEPs.Location.png?raw=true)

## 10.Errors
This sheet provides information about all Errors in all Tiers in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
ErrorName | String | Name of Error, raw
ErrorType | String | Type of error (Error, Exception, HTTP)
HttpCode | Integer | HTTP Error Code, if ErrorType=HTTP
ErrorDepth | Integer | Depth of wrapped Exception, if ErrorType=Exception
ErrorLevel# (1-5) | String | N’th portion of the Exception, if it was nested
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application
ErrorID | Integer | ID of Error in Application
DetailLink | Hyperlink | Link to the Entity Details report
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
TierLink | URL | Link to Tier in Controller
ErrorLink | URL | Link to Error in Controller

## 10.Errors.Type
This sheet uses data in 10.Errors sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Errors by Type in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 ErrorType | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | TierName | | 
 | | ErrorName | | 
 | | | ErrorName (Count) | 

Example report showing Application with many types of Errors:

![](../blob/master/docs/reports/DetectedEntities/10.Errors.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/10.Errors.Type.png?raw=true)

## 10.Errors.Location
This sheet uses data in 10.Errors sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Business Transactions by location in all Controllers, Applications and Tiers. This is useful when finding Errors with same name registered in multiple places.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | ErrorType | | 
 | | ErrorName | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | TierName | | 
 | | | ErrorName (Count) | 

Example report showing interestingly unique Exception showing up across multiple Applications in multiple Controllers:

![](../blob/master/docs/reports/DetectedEntities/10.Errors.Location.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/10.Errors.Location.png?raw=true)

## 11. Information Points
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
MetricGraphLink | HyperLink | Link to the Entity Metric Graphs report
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
IPLink | URL | Link to Information Point in Controller

## 11.Information Points.Type
This sheet uses data in 10. Information Points sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Errors by Type in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 IPType | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | IPName | | 
 | | | IPName (Count) | 

Example report showing Application with some Information Points:
![](../blob/master/docs/reports/DetectedEntities/11.IPs.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntities/11.IPs.Type.png?raw=true)
