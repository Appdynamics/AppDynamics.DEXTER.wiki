# Overview
Configuration report provides information about Controller Settings and Application configuration.
Entity Metrics report shows summary for all Metrics for each transactional metrics for every detected Application, Tier, Node, Business Transaction, Backend, Service Endpoint, Errors and Information Point. 

This makes it very valuable in times when you want to rapidly assess hundreds of Applications, Tiers and Business Transactions and see which ones need your attention.

The scatter plot chart above each table provides description of Calls vs Response for each row. As the table is filtered, the data in the chart will change.

# Report File Locations
Configuration report is produced when Input\Configuration=True and Output.Configuration=True. 

Configuration report has the following file format `Report\Configuration.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `demo2Ecommerce.2017091914-2017091916.Configuration.xlsx`

# Data File Locations
The data for the report is in the following files:

* Report\CFG\agent.properties.csv
* Report\CFG\application.configuration.csv
* Report\CFG\backend.rules.csv
* Report\CFG\btdiscovery.rules.csv
* Report\CFG\btentry.rules.csv
* Report\CFG\bts.configuration.csv
* Report\CFG\callgraphs.configuration.csv
* Report\CFG\controller.settings.csv
* Report\CFG\customexit.rules.csv
* Report\CFG\datacollectors.http.csv
* Report\CFG\datacollectors.midc.csv
* Report\CFG\healthrules.csv
* Report\CFG\infopoints.csv
* Report\CFG\tiers.configuration.csv

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[4.Applications](#4applications), [4.Applications.Hourly](#4applicationshourly) | [4.Applications.Pivot](#4applicationspivot)
[4.Applications.Activity Flow](#4applicationsactivity-flow) | 
[5.Tiers](#5tiers) [5.Tiers.Hourly](#5tiershourly) | [5.Tiers.Pivot](#5tierspivot)
[5.Tiers.Activity Flow](#5tiersactivity-flow) | 
[6.Nodes](#6nodes), [6.Nodes.Hourly](#6nodeshourly) | [6.Nodes.Pivot](#6nodespivot)
[6.Nodes.Activity Flow](#6nodesactivity-flow) | 
[7.Backends](#7backends), [7.Backends.Hourly](#7backendshourly) | [7.Backends.Pivot](#7backendspivot)
[7.Backends.Activity Flow](#7backendsactivity-flow) | 
[8.BTs](#8bts), [8.BTs.Hourly](#8btshourly) | [8.BTs.Pivot](#8btspivot)
[8.BTs.Activity Flow](#8btsactivity-flow) | 
[9.SEPs](#9seps), [9.SEPs.Hourly](#9sepshourly) | [9.SEPs.Pivot](#9sepspivot)
[10.Errors](#10errors), [10.Errors.Hourly](#10errorshourly) | [10.Errors.Pivot](#10errorspivot)
[11.Information Points](#11information-points), [11.Information Points.Hourly](#11information-pointshourly) | [11.Information Points.Pivot](#11information-pointspivot)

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

# 4.Controller Settings
This sheet provides Controller settings information in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
Name | String | Name of Controller Setting
Value | Various | Value of Controller Setting
Description | String | Description of Controller Setting
Scope | String | Not sure what this is
Updateable | Boolean | Not sure what this is
ApplicationID | Integer | ID of Application in Controller
ControllerLink | URL | Link to Controller for this time range
ApplicationLink | URL | Link to Application in Controller for this time range

# 5.Application Configuration
This sheet provides Application Configuration information about all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
ApplicationDescription | String | Description of Application
NumBTDiscoveryRules | Integer | Number of BT Discovery Rules (6. BT Discovery Rules)
NumBTEntryRules | Integer | Number of BT Entry Rules (7. BT Entry Rules)
NumBTExcludeRules | Integer | Number of BT Entry Exclude Rules (7. BT Entry Rules)
NumBackendRules | Integer | Number of Backend Discovery Rules (8.Backend Discovery Rules)
NumInfoPointRules | Integer | Number of Information Point Rules (14.Information Points)
NumAgentProps | Integer | Number of Agent Properties (13.Agent Properties)
NumHealthRules | Integer | Number of Health Rules (10.Health Rules)
NumErrorRules | Integer | Number of Error Rules
NumHTTPDCVariablesCollected | Integer | Number of HTTP Data Collector variables collected (16.HTTP DCs)
NumMIDCVariablesCollected | Integer | Number of Method Invocation Data Collector variables collected (15.MIDCs)
NumHTTPDCs | Integer | Number of HTTP Data Collector settings (16.HTTP DCs)
NumMIDCs | Integer | Number of Method Invocation Data Collector settings (15.MIDCs)
NumBaselines | Integer | Number of Baselines
NumMDSScopes | Integer | Number of MDS scopes (not implemented yet)
NumMDSRules | Integer | Number of MDS rules (not implemented yet)
NumTiers | Integer | Number of detected Tiers with configuration settings (11.Tier Settings)
NumBTs | Integer | Number of detected Business Transactions with configuration settings (12.BT Settings)
IsMDSEnabled | Boolean | Is MDS enabled at the application
IsHREngineEnabled | Boolean | Are health rules enabled in this application
IsDeveloperModeEnabled | Boolean | Is Developer mode on
IsBTLockdownEnabled | Boolean | Is BT Lockdown mode on
IsAsyncSupported | Boolean | Not sure what this is
SnapshotEvalInterval | Integer | Not sure what this is
SnapshotQuietTime | Integer | Not sure what this is
BTSLAConfig | String | Not sure where those are defined in the UI
BTSnapshotCollectionConfig | String | Diagnostic session settings for user BTs
BTRequestThresholdConfig | String | Slow transaction thresholds for user BTs
BTBackgroundSnapshotCollectionConfig | String | Diagnostic session settings for background BTs
BTBackgroundRequestThresholdConfig | String | Slow transaction thresholds for background BTs
EUMConfigExclude | String | EUM excludes
EUMConfigMobilePage | String | EUM mobile page rules
EUMConfigMobileAgent | String | EUM mobile agent rules
AnalyticsConfig | String | Analytics configuration. Not sure where it is defined
WorkflowsConfig | String | Workflows configuration. Not sure where it is defined
TasksConfig | String | Tasks configuration. Not sure where it is defined
BTGroupsConfig | String | Business Transaction groups configuration
MetricBaselinesConfig | String | Metric baseline definitions
ErrorAgentConfig | String | Error configuration rules
ApplicationID | Integer | ID of Application in Controller
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller


# 6.BT Discovery Rules
This sheet provides Business Transaction Discovery rules information in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier, if overridden
AgentType | String | Type of APM agent
EntryPointType | String | Type of entry point
NamingConfigType | String | Configuration naming strategy
IsMonitoringEnabled | Bool | Is transaction monitoring enabled
DiscoveryType | String | Type of discovery type
IsDiscoveryEnabled | Bool | Is automatic transaction naming enabled
RuleRawValue | String | Raw value of the rule in XML
ApplicationID | Integer | ID of Application in Controller
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller

# 7.BT Entry Rules
This sheet provides Business Transaction Discovery rules information in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
TierName | String | Name of Tier, if overridden
AgentType | String | Type of APM agent
EntryPointType | String | Type of entry point
RuleName | String | Name of the rule
Priority | Integer | Priority of the rule
IsEnabled | Boolean | Is the rule enabled
IsBackground | Boolean | Is transaction considered background task
IsExcluded | Boolean | Is the rule excluded. Not clear when this is ever set
IsExclusion | Boolean | Is the rule considered an exclusion rule
MatchClass | String | Class to match and rules to match it with
MatchMethod | String | Method to match and rules to match it with
MatchURI | String | URI to match and rules to match it with
Parameters | String | Parameters to match and rules to match them with
SplitConfig | String | Transaction splitting configuration
RuleRawValue | String | Raw value of rule in XML
NumDetectedBTs | Integer | Number of Business Transactions detected by this rule
DetectedBTs | String | List of Business Transactions detected by this rule
ApplicationID | Integer | ID of Application in Controller
ControllerLink | URL | Link to Controller
ApplicationLink | URL | Link to Application in Controller
