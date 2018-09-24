# Overview
Detected DB Entities report shows information about each and every detected Entity (Collector Definitions, Collectors, Queries, Users, Sessions, Blocking Sessions, Clients, Databases, Modules, Programs, Wait States and Related Business Transactions) in DB applications.

It is only generated if user requested DB application (ApplicationType=DB) in Target in Job File.

# Report File Locations
Detected DB Entities report is produced when Output.DetectedEntities=True and when the SIM application was queried.

Detected DB Entities report has the following file format `Report\DetectedEntities.DB.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `DetectedEntities.DB.demo1demo2.withSIM.201807202100-201807202110.xlsx`

# Data File Locations
The data for the report is in the following files:

* "Report\DBENT\applications.csv"
* "Report\DBENT\blockingsessions.csv"
* "Report\DBENT\businesstransactions.csv"
* "Report\DBENT\clients.csv"
* "Report\DBENT\collectordefinitions.csv"
* "Report\DBENT\collectors.csv"
* "Report\DBENT\databases.csv"
* "Report\DBENT\modules.csv"
* "Report\DBENT\programs.csv"
* "Report\DBENT\queries.csv"
* "Report\DBENT\sessions.csv"
* "Report\DBENT\users.csv"
* "Report\DBENT\waitstates.csv"

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[4.Appplications](#4applications) | 
[5.Collector Definitions](#5collector-definitions) |
[6.Collectors](#6collectors) | [6.Collectors.Type](#6collectorstype)
[7.Queries](#7queries) | [7.Queries.Type](#7queriestype)
[8.Users](#8users) | [8.Users.Type](#8userstype)
[9.Sessions](#9sessions) | [9.Sessions.Type](#9sessionstype)
[10.Blocking Sessions](#10blocking-sessions) | [10.Blocking Sessions.Type](#10blocking-sessionstype) 
[11.Clients](#11clients) | [11.Clients.Type](#11clientstype)
[12.Databases](#12databases) | [12.Databases.Type](#12databasestype)
[13.Modules](#13modules) | [13.Modules.Type](#13modulestype)
[14.Programs](#14programs) | [14.Programs.Type](#14programstype)
[15.BTs](#15bts) |
[16.Wait States](#16wait-states) | [16.Wait States.Type](#16wait-statestype)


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
This sheet provides information about all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
Description | String | Description of Application, if set
NumCollectorDefinitions | Integer | Number of Collector Definitions configured
NumCollectors | Integer | Number of Collectors that are detected
NumOracle | Integer | Number of Oracle Collectors 
NumMySQL | Integer | Number of MySQL Collectors 
NumSQLServer | Integer | Number of SQL Server Collectors 
NumDB2 | Integer | Number of DB2 Collectors 
NumPostgres | Integer | Number of Postres Collectors 
NumSybase | Integer | Number of Sybase Collectors 
NumOther | Integer | Number of Other Collectors 
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller

## 5.Collector Definitions
This sheet provides information about all Collector Definitions in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
IsEnabled | Boolean | Is this Collector enabled
IsLoggingEnabled | Boolean | Is logging enabled on this Collector
DatabaseName | String | Not sure what this is for
FailoverPartner | String | Not sure what this is for
SID | String | SID or Service Name to use to connect
CustomConnectionString | String | Custom database connection string specified for Collector
UseWindowsAuth | Boolean | Use Windows Authentication to connect to database. SQL Server only
ConnectAsSysDBA | Boolean | Connect as SysDBA user. Oracle only
UseServiceName | Boolean | Use Service Name to connect. Oracle only (?)
UseSSL | Boolean | Use SSL connectivity to OS (?)
IsEnterpriseDB | Boolean | Not sure what this means
IsOSMonitoringEnabled | Boolean | Is OS  Monitoring enabled
UseWindowsAuth | Boolean | Not sure what this is for
UseLocalWMI | Boolean | Use Local WMI to collect OS hardware information. Windows only
HostOS | String | Host Operating System
HostDomain | String | Host Domain
HostUserName | String | Username for Host OS monitoring
UseCertificateAuth | Boolean | Use certificate authentication for OS harware monitoring
SSHPort | Integer | Port for SSH login for OS monitoring
DBInstanceID | Integer | Not sure what this is for
Region | String | Not sure what this is
RemoveLiterals | Boolean | Not sure what this is
IsLDAPEnabled | Boolean | Not sure what this is
CreatedBy | String | Who created this Collector
CreatedOn | DateTime | When was this Collector created
ModifiedBy | String | Who last modified this Collector
ModifiedOn | DateTime | When was this Collector last modified
ConfigID | Integer | ID of Collector Definition
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller

## 6.Collectors
This sheet provides information about all Collectors in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
Role | String | Database role as reported by Database Monitoring agent
Calls | Number | Number of calls to this entity
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
CollectorLink | URL | Link to Collector in Controller

## 6.Collectors.Type
TODO

## 7.Queries
This sheet provides information about all Queries in all Collectors in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
QueryHash | String | Hash of query
Query | String | Query that was executed
SQLClauseType | String | Type of SQL clause DML: SELECT, INSERT, UPDATE, DELETE, TRUNCATE; DDL: CREATE, ALTER, DROP; Security: GRANT, REVOKE; Stored Procedures: PROCCALL
SQLJoinType | String | Join types: INNER, LEFT, RIGHT, FULL, SELF, CROSS
SQLGroupBy | Boolean | Whether GROUP BY clause is present
SQLHaving | Boolean | Whether HAVING clause is present
SQLOrderBy | Boolean | Whether ORDER BY clause is present
SQLUnion | Boolean | Whether UNION clause is present
SQLWhere | Boolean | Whether WHERE clause is present
Name | String | Name of the query. Mostly appears to be blank
Namespace | String | Namespace of the query. Mostly appears to be blank
Client | String | Not sure what that is
Calls | Number | Number of calls to this entity
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
AvgExecTime | Number | Average duration of execution for single call to this entity
AvgExecRange | String | String representing bucket into which Duration fits
Weight | Number | Percentage of these executions against all others
IsSnapCorrData | Boolean | Not sure what this is
IsSnapWindowData | Boolean | Not sure what this is
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
QueryID | Integer | ID of Query
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
CollectorLink | URL | Link to Collector in Controller
QueryLink | URL | Link to Query in Controller

## 7.Queries.Type
TODO

## 8.Users
This sheet provides information about all Users in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
DBUserName | String | Database user name that is executing queries
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
Weight | Number | Percentage of these executions against all others
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
UserID | Integer | ID of User

## 8.Users.Type
TODO

## 9.Sessions
This sheet provides information about all Sessions in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
SessionName | String | Session name of the session executing queries
ClientName | String | Client within the the session executing queries
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
Weight | Number | Percentage of these executions against all others
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
SessionID | Integer | ID of Session

## 9.Sessions.Type
TODO

## 10.Blocking Sessions
This sheet provides information about all Blocking Sessions in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
BlockingSessionName | String | Session name of the session that is blocking
BlockingClientName | String | Client within the the session executing queries that is blocking
BlockingDBUserName | String | Database user name of the Session that is blocking
OtherSessionName | String | Session name of the session that is blocked
OtherClientName | String | Client within the the session executing queries that is blocked
OtherDBUserName | String | Database user name of the Session that is blocked
QueryHash | String | Hash of query
Query | String | Query that was executed
BlockTime | Number | Duration of blocked time
ExecTimeSpan | TimeSpan | Duration of blocked time
Weight | Number | Percentage of these executions against all others
FirstOccurrence | DateTime | Beginning of first occurrence, local time
FirstOccurrenceUtc | DateTime | Beginning of first occurrence, UTC time
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
BlockingSessionID | Integer | ID of Blocking Session

## 11.Clients
This sheet provides information about all Clients in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
ClientName | String | Client executing queries
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
Weight | Number | Percentage of these executions against all others
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
ClientID | Integer | ID of Client

## 11.Clients.Type
TODO

## 12.Databases
This sheet provides information about all Databases in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
DatabaseName | String | Database being queried
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
Weight | Number | Percentage of these executions against all others
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
DatabaseID | Integer | ID of Database

## 12.Databases.Type
TODO

## 13.Modules
This sheet provides information about all Modules in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
ModuleName | String | Module being invoked
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
Weight | Number | Percentage of these executions against all others
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
ModuleID | Integer | ID of Module

## 13.Modules.Type
TODO

## 14.Programs
This sheet provides information about all Programs in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
ProgramName | String | Program being invoked
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
Weight | Number | Percentage of these executions against all others
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
ProgramID | Integer | ID of Program

## 14.Programs.Type
TODO

## 15.BTs
This sheet provides information about all Wait States in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
ApplicationName | String | APM Application that contains Business Transactions that call this Database
BTName | String | APM Business Transaction that call this Database
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
AvgExecTime | Number | Average duration of execution for single call to this entity
AvgExecRange | String | String representing bucket into which Duration fits
Weight | Number | Percentage of these executions against all others
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
ApplicationID | Integer | ID of Application in Controller
BTID | Integer | ID of Business Transaction in Application

## 16.Wait States
This sheet provides information about all Wait States in all DB Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
CollectorName | String | Name of Collector
CollectorType | String | Type of Collector
CollectorStatus | String | Status of Collector
AgentName | String | Name of Database Agent that is assigned to serve this Collector
Host | String | Hostname of the database server
Port | Integer | Port of the database server
UserName | String | User name of the user used to access the database server
State | String | Wait State name
ExecTime | Number | Duration of execution of all calls to this entity
ExecTimeSpan | TimeSpan | Duration of execution of all calls to this entity
Weight | Number | Percentage of these executions against all others
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ConfigID | Integer | ID of Collector Definition
CollectorID | Integer | ID of Collector
WaitStateID | Integer | ID of Wait State

## 16.Wait States.Type
TODO


>>>>>>>>>>>>>>>>>>>>>>>>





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

## 7.Machines.Type
This sheet uses data in 7.Machines sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Machines by Type in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 BackendType | | | 
 AgentVersion | | | 
 | | Controller | | 
 | | TierName | | 
 | | MachineName | | 
 | | | MachineID (Count) | 
 | | | | IsEnabled
 | | | | AgentVersion

Example report showing Controller-level summary of SIM Machines registered by type and version:

![](../blob/master/docs/reports/DetectedEntitiesSIM/7.Machines.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/7.Machines.Type.png?raw=true)

## 8.Machine Properties
This sheet provides information about Properties and Tags of Machines in all Tiers in all SIM Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NodeName | String | Name of Node
MachineName | String | Name of Machine
PropType | String | Type of property (Tag, Property)
PropName | String | Name of property 
PropValue | String | Value of property
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application that TierName refers to
NodeID | Integer | ID of APM Agent in Application that NodeName refers to
MachineID | Integer | ID of Machine in Application

## 8.Machine Properties.Type
This sheet uses data in 8.Machine Properties sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Machines Properties by Name/Value in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | PropName | | 
 | | PropValue | | 
 | | Controller | | 
 | | TierName | | 
 | | MachineName | | 
 | | | MachineID (Count) | 
 | | | | PropType

Example report all Tags in the 2 SIM Applications in 2 Controllers:

![](../blob/master/docs/reports/DetectedEntitiesSIM/8.MachineProperties.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/8.MachineProperties.Type.png?raw=true)

Same report filtered to show values of all Tags starting with AWS in the 2 SIM Applications in 2 Controllers:

![](../blob/master/docs/reports/DetectedEntitiesSIM/8.MachineProperties.Type.Filtered.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/8.MachineProperties.Type.Filtered.png?raw=true)

## 9.Machine Volumes
This sheet provides information about Volumes of Machines in all Tiers in all SIM Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NodeName | String | Name of Node
MachineName | String | Name of Machine
MountPoint | String | Mount point of the volume
Partition | String | Partition on the volume
PartitionMetricName | String | Metric name of the Partition
VolumeMetricName | String | Metric name of the Volume
SizeMB | Integer | Size of the Volume
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application that TierName refers to
NodeID | Integer | ID of APM Agent in Application that NodeName refers to
MachineID | Integer | ID of Machine in Application

## 9.Machine Volumes.Type
This sheet uses data in 9.Machine Volumes sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Machine Volumes by Partition/Mount/Size of Volume in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | Partition | | 
 | | MountPoint | | 
 | | SizeMB | | 
 | | Controller | | 
 | | TierName | | 
 | | MachineName | | 
 | | | MachineID (Count) | 

Example report all Partitions in the 2 SIM Applications in 2 Controllers:

![](../blob/master/docs/reports/DetectedEntitiesSIM/9.MachineVolumes.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/9.MachineVolumes.Type.png?raw=true)

Same report filtered to show values of specific Partition and it's Mount Points in the 2 SIM Applications in 2 Controllers:

![](../blob/master/docs/reports/DetectedEntitiesSIM/9.MachineVolumes.Type.Filtered.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/9.MachineVolumes.Type.Filtered.png?raw=true)

## 10.Machine Networks
This sheet provides information about Network Adapters of Machines in all Tiers in all SIM Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NodeName | String | Name of Node
MachineName | String | Name of Machine
NetworkName | String | Name of the network adapter
MacAddress | String | MAC Address of the network adapter
IP4Address | String | IPv4 address
IP4Gateway | String | IPv4 default gateway address
IP6Address | String | IPv6 address
IP6Gateway | String | IPv6 default gateway address
Speed | Integer | Network speed
Enabled | String | Enabled (yes/no/blank)
PluggedIn | String | Plugged into the wire (yes/no/blank)
State | String | Link state (up/down/unknown)
Duplex | String | Duplex state (full/unknown)
MTU | Integer | MTU size
NetworkMetricName | String | Metric name of the Network
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application that TierName refers to
NodeID | Integer | ID of APM Agent in Application that NodeName refers to
MachineID | Integer | ID of Machine in Application

## 10.Machine Networks.Type
This sheet uses data in 10.Machine Networks sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Machine Networks Speeds by State/Network Name in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 Speed | | | 
 | | State | | 
 | | NetworkName | | 
 | | Controller | | 
 | | TierName | | 
 | | MachineName | | 
 | | IP4Address | | 
 | | | MachineID (Count) | 
 | | | | Enabled
 | | | | PluggedIn
 | | | | Duplex
 | | | | MTU

Example report showing 12K Network Adapters in various stages of reporting and with different speeds

![](../blob/master/docs/reports/DetectedEntitiesSIM/10.MachineNetworks.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/10.MachineNetworks.Type.png?raw=true)

Here are all the Network Adapters that are Up filtered to only show those at 10Gbps speed ordered by frequency of showing:

![](../blob/master/docs/reports/DetectedEntitiesSIM/10.MachineNetworks.Type.Filtered.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/10.MachineNetworks.Type.Filtered.png?raw=true)

## 11.Machine CPUs
This sheet provides information about CPUs of Machines in all Tiers in all SIM Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NodeName | String | Name of Node
MachineName | String | Name of Machine
CPUID | String | ID of the CPU
NumCores | String | Number of physical cores in CPU
NumLogical | String | Number of logical cores in CPU
Vendor | String | CPU Vendor name
Flags | Integer | CPU feature flags (strings separated by spaces)
NumFlags | String | Number of CPU feature flags (how many of those strings are there)
Model | Integer | CPU Model
Speed | String | CPU Speed, Mhz
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application that TierName refers to
NodeID | Integer | ID of APM Agent in Application that NodeName refers to
MachineID | Integer | ID of Machine in Application

## 11.Machine CPUs.Type
This sheet uses data in 11.Machine CPUs sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Machine CPUs Physical and Logical cores by Model/Speed in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 NumCores | | | 
 NumLogical | | | 
 | | Model | | 
 | | Speed | | 
 | | Controller | | 
 | | TierName | | 
 | | MachineName | | 
 | | IP4Address | | 
 | | | MachineID (Count) | 
 | | | | Vendor

Here are 12K CPUs showing how this customer vastly prefers Intel CPUs over AMD, and how most of them are 6 or 4 physical cores:

![](../blob/master/docs/reports/DetectedEntitiesSIM/11.MachineCPUs.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/11.MachineCPUs.Type.png?raw=true)

## 12.Machine Containers
This sheet provides information about Docker Containers of Machines in all Tiers in all SIM Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NodeName | String | Name of Node
MachineName | String | Name of Machine
ContainerID | String | ID of the Container
ContainerName | String | Name of the container
ImageName | String | Name of the image used to make the container
ContainerMachineID | Integer | ID of the Machine on which Container is running. Unreliable.
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application that TierName refers to
NodeID | Integer | ID of APM Agent in Application that NodeName refers to
MachineID | Integer | ID of Machine in Application

## 13.Machine Processes
This sheet provides information about Processes running on Machines in all Tiers in all SIM Applications in all Controllers in the time range covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier
NodeName | String | Name of Node
MachineName | String | Name of Machine
Class | String | Class of the process
ClassID | String | Class ID of the process. Appears to be identical to Class
Name | String | Name of the process
CommandLine | String | Full command line of the process
RealUser | String | User running the process
RealGroup | String | Group of user running the process
EffectiveUser | String | Effective user running the process
EffectiveGroup | String | Effective group of user running the process
State | String | State of the process (RUNNING, SLEEPING, TERMINATING, ZOMBIE)
NiceLevel | String | NICE level of the process
StartTime | String | When process was started
EndTime | String | When process was terminated, if it was 
PID | Integer | Process ID
ParentPID | Integer | Parent Process ID
PGID | Integer | Don't know what this is
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application that TierName refers to
NodeID | Integer | ID of APM Agent in Application that NodeName refers to
MachineID | Integer | ID of Machine in Application

## 13.Machine Processes.Type
This sheet uses data in 13.Machine Processes sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Processes/CommandLine by State by Model/Speed in all Controllers, Applications and Tiers.

Columns | Rows | Values | Filters
-- | -- | -- | --
 State | | | 
 | | Name | | 
 | | CommandLine | | 
 | | Controller | | 
 | | TierName | | 
 | | MachineName | | 
 | | | MachineID (Count) | 
 | | | | EffectiveGroup
 | | | | EffectiveUser
 | | | | RealGroup
 | | | | RealUser
 | | | | NiceLevel

Here are the most frequently running processes:

![](../blob/master/docs/reports/DetectedEntitiesSIM/13.MachineProcesses.Type.MostFrequent.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/13.MachineProcesses.Type.MostFrequent.png?raw=true)

Here are only the processes running under "apache" user:

![](../blob/master/docs/reports/DetectedEntitiesSIM/13.MachineProcesses.Type.Apache.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/13.MachineProcesses.Type.Apache.png?raw=true)

Here are only the processes running under "root" user:

![](../blob/master/docs/reports/DetectedEntitiesSIM/13.MachineProcesses.Type.root.png?raw=true)
[Full Size](../blob/master/docs/reports/DetectedEntitiesSIM/13.MachineProcesses.Type.root.png?raw=true)