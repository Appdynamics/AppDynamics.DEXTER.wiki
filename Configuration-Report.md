# Overview
Configuration report provides information about Controller Settings and Application configuration for all Application types.

It also shows differences between various configuration entities as compared against either an empty APM, WEB, MOBILE or DB Application or one of the APM, WEB, MOBILE or DB Applications in the Controller.

You can also watch this training video:

[![AppDynamics DEXTER - Configuration](../blob/master/docs/video/VideoThumbnail.png?raw=true)](https://youtu.be/U4C0o2dFDXo "AppDynamics DEXTER - Configuration")

Configuration report is produced when:

* Configuration is extracted via [Input.Configuration](Job-File#configuration-boolean)=`true`
* Report is requested via [Output.Configuration](Job-File#configuration-boolean-1)=`true`

Additionally, if Metadata is extracted via [Input.DetectedEntities](Job-File#detectedentities-boolean)=`true`, report is enhanced in areas of detected Business Transactions, Backends and SEPs.

# Report File Locations
Configuration report has the following file name:

    Report\Configuration.<Job File Name>.<Start Date and Time in yyyyMMddHHmm>.<Number Of Hours Spanned By Report>.xlsx

For example:

    Configuration.demo2Ecommerce.2017091914.2.xlsx

# Data File Locations
The data for the report is in the following files:

Controller:
* Report\CFG\controller.settings.csv
* Report\CFG\templates.email.csv
* Report\CFG\templates.http.csv

All Application Types:
* Report\CFGAPP\actions.csv
* Report\CFGAPP\application.config.healthrules.csv
* Report\CFGAPP\healthrules.csv
* Report\CFGAPP\policies.csv
* Report\CFGAPP\policy.to.action.csv

APM:
* Report\CFGAPM\application.config.apm.csv
* Report\CFGAPM\agent.properties.csv
* Report\CFGAPM\backend.rules.csv
* Report\CFGAPM\btdiscovery.rules.2.0.csv
* Report\CFGAPM\btdiscovery.rules.csv
* Report\CFGAPM\btentry.rules.2.0.csv
* Report\CFGAPM\btentry.rules.csv
* Report\CFGAPM\btentry.scopes.csv
* Report\CFGAPM\bts.configuration.csv
* Report\CFGAPM\callgraphs.configuration.csv
* Report\CFGAPM\customexit.rules.csv
* Report\CFGAPM\datacollectors.http.csv
* Report\CFGAPM\datacollectors.midc.csv
* Report\CFGAPM\devmode.nodes.csv
* Report\CFGAPM\infopoints.csv
* Report\CFGAPM\sep.discovery.csv
* Report\CFGAPM\sep.entry.csv
* Report\CFGAPM\tiers.configuration.csv
* Report\CMPR\configuration.differences.csv

DB: 
* Report\CFGDB\application.config.db.csv
* Report\CFGDB\collectordefinitions.csv
* Report\CFGDB\custommetrics.csv

MOBILE: 
* Report\CFGMOBILE\application.config.mobile.csv
* Report\CFGMOBILE\networkrules.csv

WEB:
* Report\CFGWEB\application.config.web.csv
* Report\CFGWEB\pagerules.csv
* Report\CFGWEB\syntheticjobs.csv

# Report Contents
Data | Pivot
-- | -- 
General | ---
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[4.Applications.All](#4applicationsall) | 
Controller-Wide | ---
[5.Controller Settings](#5controller-settings) |
Alerting | ---
[6.Email Alert Templates](#6email-alert-templates) | 
[7.HTTP Alert Templates](#7http-alert-templates) | 
[8.Health Rules Summary](#8health-rules-summary) | 
[9.Health Rules](#9health-rules) | [9.Health Rules.Type](#9health-rulestype)
[10.Policies](#10policies) | [10.Policies.Type](#10policiestype)
[11.Actions](#11actions) | [11.Actions.Type](#11actionstype)
[12.Policy Actions](#12policy-actions) | 
APM Applications | ---
[20.APM Application Config](#20apm-application-configuration) | 
[21.APM BT Discovery Rules](#21apm-bt-discovery-rules) | 
[22.APM BT Entry Rules](#22apm-bt-entry-rules) | [22.APM BT Entry Rules.Type](#22apm-bt-entry-rulestype), [22.APM BT Entry Rules.Location](#22apm-bt-entry-ruleslocation)
[23.APM BT Scopes](#23apm-bt-scopes) | 
[24.APM BT Discovery Rules 2.0](#24apm-bt-discovery-rules-20) | 
[25.APM BT Entry Rules 2.0](#25apm-bt-entry-rules-20) | [25.APM BT Entry 2.0.Type](#25apm-bt-entry-rules-20type), [25.APM BT Entry 2.0.Location](#25apm-bt-entry-rules-20location)
[26.APM Backend Discovery Rules](#26apm-backend-discovery-rules) | [26.APM Backend Disc Rules.Type](#26apm-backend-disc-rulestype)
[27.APM Custom Exit Rules](#27apm-custom-exit-rules) | [27.APM Custom Exit Rules.Type](#27apm-custom-exit-rulestype)
[28.APM Tier Settings](#28apm-tier-settings) | 
[29.APM BT Settings](#29apm-bt-settings) | 
[30.APM Agent Properties](#30apm-agent-properties) | [30.APM Agent Properties.Type](#30apm-agent-propertiestype)
[31.APM Information Points](#31apm-information-points) | 
[32.APM MIDCs](#32apm-midcs) | 
[33.APM HTTP DCs](#33apm-http-dcs) | 
[34.APM Call Graph Settings](#34apm-call-graph-settings) | 
[35.APM SEP Discovery Rules](#35apm-sep-discovery-rules) | 
[36.APM SEP Entry Rules](#36apm-sep-entry-rules) | [36.APM SEP Entry Rules.Type](#36apm-sep-entry-rulestype)
[37.APM Developer Mode Nodes](#37apm-developer-mode-nodes) | 
[38.APM Error Detection Rules](#38apm-error-detection-rules) | 
[39.APM Error Ignore Messages](#39apm-error-ignore-messages) | 
[40.APM Error Ignore Loggers](#40apm-error-ignore-loggers) | 
[41.APM Error Loggers](#41apm-error-loggers) | 
[42.APM Error HTTP Codes](#42apm-error-http-codes) | 
[43.APM Error Redired Pages](#43apm-error-redired-pages) | 
DB Applications | ---
[50.DB Application Config](#50db-application-config) | 
[51.DB Collector Definitions](#51db-collector-definitions) | 
[52.DB Custom Metrics](#52db-custom-metrics) | 
WEB Applications | ---
[60.WEB Application Config](#60web-application-config) | 
[61.WEB Page Rules](#61web-page-rules) | 
[62.WEB Synthetic Jobs](#62web-synthetic-jobs) | 
MOBILE Applications | ---
[70.MOBILE Application Config](#70mobile-application-config) | 
[71.MOBILE Network Req Rules](#71mobile-network-req-rules) | 
Differences | ---
[100.Config Differences](#100config-differences) | [100.Config Differences.Type](#100config-differencestype)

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

# 5.Controller Settings
This sheet provides Controller settings information in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
Name | String | | Name of Controller Setting
Value | Various | Y | Value of Controller Setting
Description | String | Y | Description of Controller Setting
Scope | String | Y | Not sure what this is
Updateable | Boolean | Y | Not sure what this is
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller

# 6.Email Alert Templates
This sheet provides Email Alerts for All Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
Name | String | | Name of the template
OneEmailPerEvent | Boolean | | Whether event generates one email or many
EventLimit | Integer | | Limit of number of events generated
To | String | | Email To
CC | String | | Email CC
BCC | String | | Email BCC
TestTo | String | | Test Email TO
TestCC | String | | Test Email CC
TestBCC | String | | Test Email  BCC
TestLogLevel | String | | Test Log Level 
Headers | Array | | List of headers
Subject | String | | Email Subject
TextBody | String | | Email body in text
HTMLBody | String | | Email body in HTML
IncludeHTMLBody | Boolean | | Should email be in HTML
Properties | Array | | Name/value pairs of custom properties
TestProperties | Array | | Name/value pairs of custom properties for test
EventTypes | Array | | List of event types this is assigned to
TemplateID | Integer | | ID of Email Alert Template

# 7.HTTP Alert Templates
This sheet provides HTTP Alerts for All Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
Name | String | | Name of the template
Method | String | | HTTP Method (GET, POST, etc)
Scheme | String | | HTTP Scheme (HTTP or HTTPS)
Host | String | | HTTP host of target destination
Port | Number | | HTTP port of target destination
Path | String | | HTTP path of target destination
Query | String | | HTTP query of target destination
AuthType | String | | Type of HTTP authentication (NONE, BASIC)
AuthUsername | String | | Username to authenticate with
AuthPassword | String | | Password to authenticate with
Headers | Array | | List of HTTP headers to send
ContentType | String | | HTTP Content type to send
FormData | Array | | List of HTTP Form parameters to send
Payload | String | | Payload of the request
ConnectTimeout | Integer | | Timeout of request connection
SocketTimeout | Integer | | Timeout of request socket 
ResponseAny | Array | | List of accepted response content types and statuses
ResponseNone | Array | | List of accepted response content types and statuses
TemplateID | Integer | | ID of HTTP Alert Template

# 8.Health Rules Summary
Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
Type | String | | Type of the Application
NumHealthRules | Integer | Y | Number of Health rules in Application
NumPolicies | Integer | Y | Number of Policies in Application
NumActions | Integer | Y | Number of Actions in Application
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller 
ApplicationLink | Integer | | Link to Application in Controller

# 9.Health Rules
This sheet provides Health Rule information in all Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
RuleName | String | | Name of the rule
Description | String | Y | Description of the rule
IsEnabled | Boolean | Y | Is the rule enabled
IsDefault | Boolean | Y | Is the rule considered default
IsAlwaysEnabled | Boolean | Y | Is the rule always enabled
Schedule | String | Y | Schedule of the rule execution, if IsAlwaysEnabled is not true
DurationOfEvalPeriod | Integer | Y | Duration of evaluation period
WaitTimeAfterViolation | Integer | Y | How long to wait until reevaluation
HRRuleType | String | Y | Type of the entity this rule targets
AffectsEntityType | String | Y | Type of the entities this rule affects
AffectsEntityMatchCriteria | String | Y | Entity match criteria for entities this rule affects
AffectsEntityMatchType | String | Y | Entity match criteria evaluation operator
AffectsEntityMatchPattern | String | Y | Entity match criteria evaluation pattern
AffectsEntityMatchIsInverse | String | Y | Is Entity match criteria considered a NOT
CriticalEntityConditionType | String | Y | Type of condition evaluation. Either AND or OR
CriticalNumConditions | String | Y | Number of conditions 
CriticalAggregateType | String | Y | Type of aggregation for the Entities
WarningEntityConditionType | String | Y | Type of condition evaluation. Either AND or OR
WarningNumConditions | String | Y | Number of conditions
WarningAggregateType | String | Y | Type of aggregation for the Entities
Crit1Name | String | Y | Name of the condition
Crit1MetricFunction | String | Y | Type of the metric value (VALUE, COUNT, etc)
Crit1MetricName | String | Y | Metric being evaluated
Crit1Type | String | Y | Type of comparison
Crit1Operator | String | Y | Operator of comparison
Crit1Value | String | Y | Value of comparison
Crit1Expression | String | Y | Expression used to compare, if used
Crit1BaselineUsed | String | Y | Which baseline is used for comparison
Crit1TriggerOnNoData | String | Y | Should this condition trigger on no data
Crit1MetricExpressionConfig | String | Y | Raw value of this condition in XML
Crit Repeated 4 more times |  | Y | Repeated 4 more times
Warn1Name | String | Y | Name of the condition
Warn1MetricFunction | String | Y | Type of the metric value (VALUE, COUNT, etc)
Warn1MetricName | String | Y | Metric being evaluated
Warn1Type | String | Y | Type of comparison
Warn1Operator | String | Y | Operator of comparison
Warn1Value | String | Y | Value of comparison
Warn1Expression | String | Y | Expression used to compare, if used
Warn1BaselineUsed | String | Y | Which baseline is used for comparison
Warn1TriggerOnNoData | String | Y | Should this condition trigger on no data
Warn1MetricExpressionConfig | String | Y | Raw value of this condition in XML
Warn Repeated 4 more times |  | Y | Repeated 4 more times
AffectedEntitiesRawValue | String | Y | Raw value of the Affected entities of this health rule in XML
CriticalConditionRawValue | String | Y | Raw value of the Critical Condition entities of this health rule in XML
WarningConditionRawValue | String | Y | Raw value of the Warning Condition of this health rule in XML
ApplicationID | Integer | | ID of Application in Controller
HealthRuleID | Integer | | ID of Health Rule in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller
HealthRuleLink | URL | | Link to Health Rules in Application in Controller

The section for Crit1 is repeated 5 times for Critical and 5 times for Warning. 

If your health rule has more than 5 criteria, they are going to be in the CriticalConditionRawValue and WarningConditionRawValue

# 9.Health Rules.Type
This sheet uses data in 9.Health Rules sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides count of Health Rules, grouping them by their Rule Type and Rule Name.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | HRRuleType | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | RuleName | | 
 | | | RuleName (Count) | 
 | | | | IsDefault
 | | | | IsEnabled
 | | | | IsAlwaysEnabled

Here is an example showing non-default Health Rules in multiple Applications:

![](../blob/master/docs/reports/Configuration/9.HealthRules.Type1.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/9.HealthRules.Type1.png?raw=true)

Here is an example showing all non-default, enabled Health Rules in 3 Controllers:

![](../blob/master/docs/reports/Configuration/9.HealthRules.Type2.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/9.HealthRules.Type2.png?raw=true)

# 10.Policies
This sheet provides Alert and Respond Policies for all Applications of all types in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
PolicyName | String | | Name of the Policy
PolicyType | String | Y | Type of the Policy
NumActions | Integer | Y | Number of Actions that use this Policy
Actions | String | Y | List of Actions that use this policy, semicolon-delimited
Duration | Integer | Y | Duration of Policy in minutes. Not exactly sure what that is
IsEnabled | Boolean | Y | Is Policy enabled
IsBatchActionsPerMinute | Boolean | Y | Should Policy-triggered Actions be executed in single batch per minute
CreatedBy | String | Y | Who created this Policy
ModifiedBy | String | Y | Who modified this Policy last
RequestExperiences | Array | Y | List of User Experience levels this Policy applies to
CustomEventFilters | Array | Y | List of Custom Events this Policy applies to
MissingEntities | Array | Y | Not sure what this is
FilterProperties | String | Y | Custom filter on the properties. Not sure what this is
MaxRows | Integer | Y | Not sure what this is
ApplicationIDs | Array | | List of Applications that this Policy applies to
BTIDs | Array | | List of Business Transactions that this Policy applies to
TierIDs | Array | | List of Tiers that this Policy applies to 
NodeIDs | Array | | List of Nodes that this Policy applies to
ErrorIDs | Array | | List of Errors that this Policy applies to
NumHRs | Integer | | Number of Health Rules that this Policy applies to
HRIDs | Array | | List of Health Rules that this Policy applies to
HRNames | String | Y | List of Health Rules  that this Policy applies to, semicolon-delimited
HRVStartedWarning | Boolean | Y | Is Health Rule Violation Started Warning checked
HRVStartedCritical | Boolean | Y | Is Health Rule Violation Started Critical checked
HRVWarningToCritical | Boolean | Y | Is Health Rule Violation Warning to Critical checked
HRVCriticalToWarning | Boolean | Y | Is Health Rule Violation Critical to Warning checked
HRVContinuesCritical | Boolean | Y | Is Health Rule Violation Continues Critical checked
HRVContinuesWarning | Boolean | Y | Is Health Rule Violation Continues Warning checked
HRVEndedCritical | Boolean | Y | Is Health Rule Violation Ended Critical checked
HRVEndedWarning | Boolean | Y | Is Health Rule Violation Ended Warning checked
HRVCanceledCritical | Boolean | Y | Is Health Rule Violation Cancelled Critical checked
HRVCanceledWarning | Boolean | Y |  Is Health Rule Violation Cancelled Warning checked
RequestSlow | Boolean | Y | Is Slow Requests Slow checked
RequestVerySlow | Boolean | Y | Is Slow Requests Very Slow checked
RequestStall | Boolean | Y | Is Slow Requests Stall checked
AllError | Boolean | Y | Is Errors checked
AppCrash | Boolean | Y | Is Server Crashes JVM Crash checked
AppCrashCLR | Boolean | Y | Is Server Crashes CLR Crash checked
AppRestart | Boolean | Y | Is Application Changes App Server Restart checked
EventFilterRawValue | String | | Raw value of the Event Filter object
EntityFiltersRawValue | String | | Raw value of Entity Filter object
ApplicationID | Integer | | ID of Application in Controller
PolicyID | Integer | | ID of Policy in Controller
ControllerLink | URL | | Link to Controller 
ApplicationLink | Integer | | Link to Application in Controller

# 10.Policies.Type
This sheet uses data in 10.Policies sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides list of all Policies in Application and their associated Actions by type of the Policy.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | PolicyType | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | PolicyName | | 
 | | Actions | | 
 | | | PolicyID (Count) | 
 | | | | IsEnabled
 | | | | IsBatchActionsPerMinute
 | | | | NumActions
 | | | | NumHRs
 
Here is an example showing all Enabled Policies in two APM Applications:

![](../blob/master/docs/reports/Configuration/10.Policies.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/10.Policies.Type.png?raw=true)

# 11.Actions
This sheet provides Alert and Respond Actions for all Applications of all types in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
ActionName | String | | Name of the Action
ActionType | String | Y | Type of the Action (SCRIPT_ACTION, CUSTOM_ACTION, SMS_ACTION, EMAIL_ACTION, HTTP_REQUEST_ACTION, CUSTOM_EMAIL_ACTION, THREAD_DUMP_ACTION)
Description | String | Y | Description of the Action
Priority | Integer | Y | Priority of the Action
IsAdjudicate | Boolean | Y | Is approval of this action required
AdjudicatorEmail | String | Y | Email of the person who should approve this action
ScriptPath | String | Y | Path to script to execute if ActionType=SCRIPT_ACTION
LogPaths | String | Y | Path to log for script output if ActionType=SCRIPT_ACTION
ScriptOutputPaths | String | Y | Path to script output if ActionType=SCRIPT_ACTION
CollectScriptOutputs | Boolean | Y | Should script outputs be collected
TimeoutMinutes | Number | Y | Timeout for script running
To | String | Y | Email To
CC | String | Y | Email CC
BCC | String | Y | Email BCC
Subject | String | Y | Email Subject
CustomProperties | String | Y | Custom properties to pass into custom action
ActionTemplate | String | Y | Chosen HTTP or EMAIL action template 
TemplateID | Integer | | HTTP or Email Action Template ID 
CustomType | String | Y | Type of the Custom Action if ActionType=CUSTOM_ACTION
NumSamples | Integer | Y | Number of thread samples if ActionType=THREAD_DUMP_ACTION
SampleInterval | Integer | Y | Sample interval if ActionType=THREAD_DUMP_ACTION
ApplicationID | Integer | | ID of Application in Controller
ActionID | String | | ID of Action in Controller
ControllerLink | URL | | Link to Controller 
ApplicationLink | Integer | | Link to Application in Controller

# 11.Actions.Type
This sheet uses data in 11.Actions sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides list of all Actions in in Application and their associated destinations by Action Type.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | ActionType | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | ActionName | | 
 | | To | | 
 | | | ActionID (Count) | 
 | | | | Priority

Here is an example showing list of Actions in Application:

![](../blob/master/docs/reports/Configuration/11.Actions.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/11.Actions.Type.png?raw=true)

# 12.Policy Actions
This sheet provides mapping between Alert and Respond Policies and their assigned actions for all Applications of all types in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
PolicyName | String | | Name of the Policy
PolicyType | String | | Type of the Policy
ActionName | String | | Name of the Action
ActionType | String | | Type of the Action
PolicyID | String | | ID of Policy in Controller
ActionID | String | | ID of Action in Controller

# 20.APM Application Configuration
This sheet provides Application Configuration information about all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
ApplicationDescription | String | Y | Description of Application
NumBTDiscoveryRules | Integer | Y | Number of BT Discovery Rules (6. BT Discovery Rules)
NumBTEntryRules | Integer | Y | Number of BT Entry Rules (7. BT Entry Rules)
NumBTExcludeRules | Integer | Y | Number of BT Entry Exclude Rules (7. BT Entry Rules)
NumBT20Scopes | Integer | Y | Number of BT Scopes
NumBT20DiscoveryRules | Integer | Y | Number of BT Discovery Rules (2.0)
NumBT20EntryRules | Integer | Y | Number of BT Entry Rules (2.0)
NumBT20ExcludeRules | Integer | Y | Number of BT Entry Exclude Rules (2.0)
NumSEPRules | Integer | Y | Number of Service Endpoint Rules
NumBackendRules | Integer | Y | Number of Backend Discovery Rules (8.Backend Discovery Rules)
NumInfoPointRules | Integer | Y | Number of Information Point Rules (14.Information Points)
NumAgentProps | Integer | Y | Number of Agent Properties (13.Agent Properties)
NumHealthRules | Integer | Y | Number of Health Rules (10.Health Rules)
NumHTTPDCVariablesCollected | Integer | Y | Number of HTTP Data Collector variables collected (16.HTTP DCs)
NumHTTPDCs | Integer | Y | Number of HTTP Data Collector settings (16.HTTP DCs)
NumMIDCVariablesCollected | Integer | Y | Number of Method Invocation Data Collector variables collected (15.MIDCs)
NumMIDCs | Integer | Y | Number of Method Invocation Data Collector settings (15.MIDCs)
NumBaselines | Integer | Y | Number of Baselines
NumTiers | Integer | Y | Number of detected Tiers with configuration settings (11.Tier Settings)
NumBTs | Integer | Y | Number of detected Business Transactions with configuration settings (12.BT Settings)
IsMDSEnabled | Boolean | Y | Is MDS enabled at the application
IsHREngineEnabled | Boolean | Y | Are health rules enabled in this application
IsDeveloperModeEnabled | Boolean | Y | Is Developer mode on
IsBTLockdownEnabled | Boolean | Y | Is BT Lockdown mode on
IsBTCleanupEnabled | Boolean | Y | Is BT Cleanup mode on
BTCleanupInterval | Boolean | Y | BT Cleanup duration setting
BTCleanupCallCount | Boolean | Y | Number of Calls BT has to be less than to be BT Clean-ed up
IsAsyncSupported | Boolean | Y | Not sure what this is
SnapshotEvalInterval | Integer | Y | Not sure what this is
SnapshotQuietTime | Integer | Y | Not sure what this is
BTSLAConfig | String | Y | Not sure where those are defined in the UI
BTSnapshotCollectionConfig | String | Y | Diagnostic session settings for user BTs
BTRequestThresholdConfig | String | Y | Slow transaction thresholds for user BTs
BTBackgroundSnapshotCollectionConfig | String | Y | Diagnostic session settings for background BTs
BTBackgroundRequestThresholdConfig | String | Y | Slow transaction thresholds for background BTs
EUMConfigExclude | String | Y | EUM excludes
EUMConfigPage | String | Y | EUM pages
EUMConfigMobilePage | String | Y | EUM mobile page rules
EUMConfigMobileAgent | String | Y | EUM mobile agent rules
AnalyticsConfig | String | Y | Analytics configuration. Not sure where it is defined
WorkflowsConfig | String | Y | Workflows configuration. Not sure where it is defined
TasksConfig | String | Y | Tasks configuration. Not sure where it is defined
BTGroupsConfig | String | Y | Business Transaction groups configuration
MetricBaselinesConfig | String | Y | Metric baseline definitions
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 21.APM BT Discovery Rules
This sheet provides Business Transaction Discovery rules information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier, if overridden
AgentType | String | | Type of APM agent
EntryPointType | String | | Type of entry point
NamingConfigType | String | Y | Configuration naming strategy
IsMonitoringEnabled | Bool | Y | Is transaction monitoring enabled
DiscoveryType | String | Y | Type of discovery type
IsDiscoveryEnabled | Bool | Y | Is automatic transaction naming enabled
RuleRawValue | String | Y | Raw value of the rule in XML
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 22.APM BT Entry Rules
This sheet provides Business Transaction Discovery rules information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier, if overridden
AgentType | String | | Type of APM agent
EntryPointType | String | Y | Type of entry point
RuleName | String | Y | Name of the rule
Priority | Integer | Y | Priority of the rule
IsEnabled | Boolean | Y | Is the rule enabled
IsBackground | Boolean | Y | Is transaction considered background task
IsExcluded | Boolean | Y | Is the rule excluded. Not clear when this is ever set
IsExclusion | Boolean | Y | Is the rule considered an exclusion rule
IsBuiltIn | Boolean | Y | Is the rule part of default built-in rule set
MatchClass | String | Y | Class to match and rules to match it with
MatchMethod | String | Y | Method to match and rules to match it with
MatchURI | String | Y | URI to match and rules to match it with
Parameters | String | Y | Parameters to match and rules to match them with
SplitConfig | String | Y | Transaction splitting configuration
RuleRawValue | String| | Raw value of rule in XML
NumDetectedBTs | Integer | | Number of Business Transactions detected by this rule
DetectedBTs | String | | List of Business Transactions detected by this rule
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 22.APM BT Entry Rules.Type
This sheet uses data in 7.BT Entry Rules sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of BT Entry Rules by Entry Point Type, groups them by their Agent Type and Tier Name.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | EntryPointType | | | 
 | | Controller | |
 | | ApplicationName | |
 | | AgentType | |
 | | TierName | |
 | | RuleName | |
 | | | RuleName (Count) | 
 | | | | IsExclusion
 | | | | IsEnabled

Here is an example showing variety of rules for various APM agent types:
 
![](../blob/master/docs/reports/Configuration/22.APM.BTEntryRules.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/22.APM.BTEntryRules.Type.png?raw=true)

# 22.APM BT Entry Rules.Location
This sheet uses data in 7.BT Entry Rules sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides shows which rule is registered in which Application(s) an in which Controller(s), and provides count of rules in each and number of detected Business Transactions

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | AgentType | |
 | | EntryPointType | |
 | | TierName | |
 | | RuleName | |
 | | Controller | |
 | | ApplicationName | |
 | | | RuleName (Count) | 
 | | | NumDetectedBTs (Count) | 
 | | | | IsExclusion
 | | | | IsEnabled

Here is an example of report showing single rule registered in 3 controllers, 116 Applications, and various detected Business Transactions:

![](../blob/master/docs/reports/Configuration/22.APM.BTEntryRules.Location1.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/22.APM.BTEntryRules.Location1.png?raw=true)

Here is an example of detail showing the rule registered in multiple Applications:

![](../blob/master/docs/reports/Configuration/22.APM.BTEntryRules.Location2.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/22.APM.BTEntryRules.Location2.png?raw=true)

# 23.APM BT Scopes
This sheet provides Business Transaction Scopes information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
ScopeName | String | | Name of Scope
ScopeType | String | | Type of Scope (All or some Tiers)
Description | String | Y | Description of Scope
Version | Integer | Y | Version of Scope
AffectedTiers | Integer | Y | List of Tiers that this Scope targets or excludes
NumTiers | Integer | Y | Number of Tiers that this Scope targets
IncludedRules | String | Y | List of BT Rules that this Scope is assigned to
NumRules | Integer | Y | Number of BT Rules that this Scope is assigned to
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 24.APM BT Discovery Rules 2.0
This sheet provides Business Transaction Discovery 2.0 rules information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of APM agent
EntryPointType | String | | Type of entry point
RuleName | String | | Name of BT Rule
Description | String | Y | Description of BT Rule
Version | Integer | Y | Version of BT Rule
ScopeName | String | | Name of Scope this BT Rule is assigned to
Priority | Integer | Y | Priority of this BT Rule. Seems to be always 0 for default settings
IsEnabled | Boolean | Y | Is this BT Rule enabled
NamingConfigType | String | Y | Configuration naming strategy
IsMonitoringEnabled | Bool | Y | Is transaction monitoring enabled
IsDiscoveryEnabled | Bool | Y | Is automatic transaction naming enabled
HTTPAutoDiscovery | String | Y | Raw value of the rule in JSON
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 25.APM BT Entry Rules 2.0
This sheet provides Business Transaction Entry 2.0 rules information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of APM agent
EntryPointType | String | | Type of entry point
RuleName | String | | Name of BT Rule
Description | String | Y | Description of BT Rule
Version | Integer | Y | Version of BT Rule
ScopeName | String | Y | Name of Scope this BT Rule is assigned to
Priority | Integer | Y | Priority of this BT Rule
IsEnabled | Boolean | Y | Is the rule enabled
IsBackground | Boolean | Y | Is transaction considered background task
IsExclusion | Boolean | Y | Is the rule considered an exclusion rule
IsBuiltIn | Boolean | Y | Is the rule part of default built-in rule set
MatchConditions | String | Y | Match conditions in JSON format
Actions | String | Y | Actions in JSON format
Properties | String | Y | Properties in JSON format
NumDetectedBTs | Integer | | Number of Business Transactions detected by this rule
DetectedBTs | String | | List of Business Transactions detected by this rule
RuleRawValue | String | | Raw value of rule in XML
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 25.APM BT Entry Rules 2.0.Type
This sheet uses data in 10.BT Entry Rules 2.0 sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of BT Entry by Entry Point Type, groups them by their Agent Type and Tier Name.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | EntryPointType | | |
 | | Controller | |
 | | ApplicationName | |
 | | AgentType | |
 | | ScopeName | |
 | | RuleName | |
 | | | RuleName (Count) | 
 | | | | IsExclusion
 | | | | IsEnabled

Here is an example showing variety of rules for various APM agent types:

![](../blob/master/docs/reports/Configuration/25.APM.BTEntryRules2.0.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/25.APM.BTEntryRules2.0.Type.png?raw=true)

# 25.APM BT Entry Rules 2.0.Location
This sheet uses data in 10.BT Entry Rules 2.0 sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides shows which rule is registered in which Application(s) an in which Controller(s), and provides count of rules in each and number of detected Business Transactions

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | AgentType | |
 | | EntryPointType | |
 | | ScopeName | |
 | | RuleName | |
 | | Controller | |
 | | ApplicationName | |
 | | | RuleName (Count) | 
 | | | NumDetectedBTs (Count) | 
 | | | | IsExclusion
 | | | | IsEnabled

Here is an example of report showing some rule under the Default Scope registered in  2 controllers and 2 Applications, and various detected Business Transactions:

![](../blob/master/docs/reports/Configuration/25.APM.BTEntryRules2.0.Location1.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/25.APM.BTEntryRules2.0.Location1.png?raw=true)

Here is an example of detail showing the rule that is unassigned to a Scope:

![](../blob/master/docs/reports/Configuration/25.APM.BTEntryRules2.0.Location2.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/25.APM.BTEntryRules2.0.Location2.png?raw=true)

# 26.APM Backend Discovery Rules
This sheet provides Backend Discovery rules information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier, if overridden
AgentType | String | | Type of APM agent
ExitType | String | | Type of exit point
RuleName | String | | Name of the rule
Priority | Integer | Y | Priority of the rule
IsCorrelationSupported | Boolean | Y | Is correlation supported for this exit
IsCorrelationEnabled | Boolean | Y | Is correlation enabled for this exit
IsEnabled | Boolean | Y | Is the rule enabled
IsBuiltIsBuiltIn | Boolean | Y | Is the rule part of default built-in rule set
IdentityOptions | String | Y | Identity options for finding backends
DiscoveryConditions | String | Y | Discovery conditions for matching backends
RuleRawValue | String | | Raw value of rule in XML
NumDetectedBackends | String | | Number of Backends detected by this rule
DetectedBackends | String | | List of Backends detected by this rule
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 26.APM Backend Disc Rules.Type
This sheet uses data in 11.Backend Discovery Rules sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Backend Discovery by Exit Type, groups them by their Agent Type and Tier Name.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | ExitType | | | 
 | | Controller | |
 | | ApplicationName | |
 | | AgentType | |
 | | TierName | |
 | | RuleName | |
 | | | RuleName (Count) | 
 | | | | IsEnabled

Here is an example showing variety of non-default rules set by the agent types:

![](../blob/master/docs/reports/Configuration/26.APM.BackendDiscoveryRules.Type1.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/26.APM.BackendDiscoveryRules.Type1.png?raw=true)

Here is an example showing variety of non-default rules set by the agent types for 3 Controllers:

![](../blob/master/docs/reports/Configuration/26.APM.BackendDiscoveryRules.Type2.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/26.APM.BackendDiscoveryRules.Type2.png?raw=true)

# 27.APM Custom Exit Rules
This sheet provides Custom Exit rules information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier, if overridden
AgentType | String | | Type of APM agent
ExitType | String | | Type of exit point
RuleName | String | | Name of the rule
MatchClass | String | Y | Class to match
MatchMethod | String | Y | Method to match
MatchType | String | Y | Type of the match
MatchParameterTypes | String | Y | Parameters for the overloaded methods
IsApplyToAllBTs | Bool | Y | Not exactly sure where this is set
DataCollectorsConfig | String | Y | Configuration of data collectors for the exit point
InfoPointsConfig | String | Y | Configuration of custom metrics for the exit point
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 27.APM Custom Exit Rules.Type
This sheet uses data in 12.Custom Exit Rules sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Custom Exit rules by Exit Type, groups them by their Agent Type and Tier Name.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | ExitType | | |
 | | Controller | |
 | | ApplicationName | |
 | | AgentType | |
 | | TierName | |
 | | RuleName | |
 | | | RuleName (Count) | 

Here is an example showing couple of custom POCO rules set in an Application:

![](../blob/master/docs/reports/Configuration/27.APM.CustomExitRules.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/27.APM.CustomExitRules.Type.png?raw=true)

# 28.APM Tier Settings
This sheet provides Tier Settings information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier
TierType | String | | Type of Tier
NumBTs | Integer | | Number of Business Transactions in Tier
NumBTTypes | Integer | | Number of types of Business Transactions in Tier
IsDynamicScalingEnabled | Boolean | Y | Is dynamic scaling enabled. No idea where this is set
MemoryConfig | String | Y | Raw value of memory configuration for this Tier. No idea where this is set
CacheConfig | String | Y | Raw value of cache configuration for this Tier. No idea where this is set
CustomCacheConfig | String | Y | Raw value of custom cache configuration for this Tier. No idea where this is set
TierID | Integer | ID | of Tier in Controller
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 29.APM BT Settings
This sheet provides Business Transaction Settings information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier
BTName | StringBusiness Transaction name
BTType | StringBusiness Transaction type
IsExcluded | Boolean | Y | Is this Business Transaction excluded
IsBackground | Boolean | Y | Is this Business Transaction background
IsEUMEnabled | Boolean | Y | Is EUM injection enabled for this Business Transaction
IsEUMPossible | Boolean | Y | Is EUM injection possible for this Business Transaction
IsAnalyticsEnabled | Boolean | Y | Is this Business Transaction enabled for Analytics
NumAssignedMIDCs | StringNumber of assigned Data Collectors
AssignedMIDCs | String | | List of assigned Data Collectors
BTSLAConfig | String | Y | Not sure where those are defined in the UI
BTSnapshotCollectionConfig | String | Y | Diagnostic session settings for this user BTs
BTRequestThresholdConfig | String | Y | Slow transaction thresholds for this user BTs
BTBackgroundSnapshotCollectionConfig | String | Y | Diagnostic session settings for this background BTs
BTBackgroundRequestThresholdConfig | String | Y | Slow transaction thresholds for this background BTs
TierID | Integer | | ID of Tier in Controller
BTID | Integer | | ID of Business Transaction in Controller
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 30.APM Agent Properties
This sheet provides Agent Property information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier, if overridden
AgentType | String | | Type of APM Agent
PropertyName | String | Y | Name of Agent Property
PropertyType | String | Y | Data type of Agent Property (INTEGER, FLOATING_POINT, STRING, BOOLEAN)
Description | String | Y | Description of Agent Property
IsDefault | Boolean | Y | Is the current value default
StringValue | String | Y | Value of the Agent Property, when PropertyType=STRING and PropertyType=FLOATING_POINT
IntegerValue | Integer | Y | Value of the Agent Property, when PropertyType=INTEGER
BooleanValue | Boolean | Y | Value of the Agent Property, when PropertyType=BOOLEAN
StringDefaultValue | String | Y | Default value of the Agent Property, when PropertyType=STRING
StringMaxLength | String | Y | Maximum string length of the Agent Property, when PropertyType=STRING
StringAllowedValues | String | Y | Not sure where it is set
IntegerDefaultValue | Integer | Y | Default value of the Agent Property, when PropertyType=INTEGER
IntegerMinValue | Integer | Y | Minimum integer value of the Agent Property, when PropertyType=INTEGER
IntegerMaxValue | Integer | Y | Maximum integer value of the Agent Property, when PropertyType=INTEGER
BooleanDefaultValue | Boolean | Y | Default value of the Agent Property, when PropertyType=BOOLEAN
IsRequired | Boolean | Y | Is this property required. Not sure where it is set
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 30.APM Agent Properties.Type
This sheet uses data in 16.Agent Properties sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides view into Agent Properties, grouping them by their Tier Name and Agent Type.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | PropertyType | | |
 | | Controller | |
 | | ApplicationName | |
 | | AgentType | |
 | | TierName | |
 | | PropertyName | |
 | | | PropertyName (Count) | 
 | | | | IsDefault

Here is an example showing non-default Agent Properties in multiple Applications and/or Tiers:

![](../blob/master/docs/reports/Configuration/30.AgentProperties.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/30.AgentProperties.Type.png?raw=true)
 
# 31.APM Information Points
This sheet provides Information Point rules information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of Agent
RuleName | String | | Name of Rule
MatchClass | String | Y | Class to match
MatchMethod | String | Y | Method to Match
MatchType | String | Y | Type of the match
MatchParameterTypes | String | Y | Parameters for the overloaded methods
MatchCondition | String | Y | Match conditions
InfoPointsConfig | String | Y | Information Point metric definition
RuleRawValue | String | | Raw rule configuration in XML
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 32.APM MIDCs
This sheet provides Method Invocation Data Collector rules information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
CollectorName | String | | Name of the rule
MatchClass | String | Y | Class to match
MatchMethod | String | Y | Method to match
MatchType | String | Y | Type of the match
MatchParameterTypes | String | Y | Parameters for the overloaded methods
DataGathererName | String | Y | Display name of the Data Collector to capture
DataGathererType | String | Y | Type of the Data Collector (POSITION_GATHERER_TYPE, RETURN_VALUE_GATHERER_TYPE, INVOKED_OBJECT_GATHERER_TYPE)
DataGathererPosition | String | Y | Position of the variable if DataGathererType=POSITION_GATHERER_TYPE
DataGathererTransform | String | Y | Type of getter chain to run on the variable
DataGathererGetter | String | Y | Getter chain to run on the variable
IsAssignedToNewBTs | Boolean | Y | Is this Data Collector assigned to newly registered Business Transactions
IsAPM | Boolean | Y | Is this Data Collector used by APM Agents
IsAnalytics | Boolean | Y | Is this Data Collector used by Analytics Agents
IsAssignedToBTs | Boolean | | Is this Data Collector actually assigned to the Business Transactions
NumAssignedBTs | Integer | | Number of assigned Business Transactions
AssignedBTs | String | | List of of assigned Business Transactions
RuleRawValue | String | | Raw rule configuration in XML
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 33.APM HTTP DCs
This sheet provides HTTP Data Collector rules information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
CollectorName | String | | Name of the rule
DataGathererName | String | Y | Display name of the HTTP Data Collector to capture
DataGathererValue | String | Y | Name of the HTTP Data Collector to capture
IsURLEnabled | Boolean | Y | Is URL gathered
IsSessionIDEnabled | Boolean | Y | Is Session ID gathered
IsUserPrincipalEnabled | Boolean | Y | Is user info gathered
IsAssignedToNewBTs | Boolean | Y | Is this Data Collector assigned to newly registered Business Transactions
IsAPM | Boolean | Y | Is this Data Collector used by APM Agents
IsAnalytics | Boolean | Y | Is this Data Collector used by Analytics Agents
IsAssignedToBTs | Boolean | | Is this Data Collector actually assigned to the Business Transactions
NumAssignedBTs | Integer | | Number of assigned Business Transactions
AssignedBTs | String | | List of of assigned Business Transactions
RuleRawValue | String | | Raw rule configuration in XML
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 34.APM Call Graph Settings
This sheet provides Call Graph Settings information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of APM Agent
SamplingRate | Integer | Y | Call stack sampling rate in milliseconds
IncludePackages | String | Y | List of packages included from call stack sampling
NumIncludePackages | Integer | Y | Number of packages included from call stack sampling
ExcludePackages | String | Y | List of packages excluded from call stack sampling
NumExcludePackages | Integer | Y | Number of packages excluded from call stack sampling
MinSQLDuration | Integer | Y | Minimum duration of SQL statements in milliseconds
IsRawSQLEnabled | Boolean | Y | Is Raw SQL capture enabled
IsHotSpotEnabled | Boolean | Y | Is Hot Spot collection enabled
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 35.APM SEP Discovery Rules
This sheet provides Service Endpoint information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier, if overridden
AgentType | String | | Type of APM agent
RuleName | String | Y | Name of the rule
EntryPointType | String | Y | Type of entry point
NamingConfigType | String | Y | Configuration naming strategy
Version | Integer | Y | Version of the rule
IsEnabled | Bool | Y | Is transaction monitoring enabled
DiscoveryType | String | Y | Type of discovery type
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 36.APM SEP Entry Rules
This sheet provides Service Endpoint information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier, if overridden
AgentType | String | | Type of APM agent
RuleName | String | Y | Name of the rule
EntryPointType | String | Y | Type of entry point
Version | Integer | Y | Version of the rule
IsEnabled | Bool | Y | Is rule enabled
IsExclusion | Bool | Y | Is rule disable
Priority | Integer | Y | Priority of the rule
MatchConditions | String | Y | Match conditions in JSON format
Actions | String | Y | Actions in JSON format
NumDetectedSEPs | Integer | | Number of Service Endpoints detected by this rule
DetectedSEPs | String | | List of Service Endpoints detected by this rule
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 36.APM SEP Entry Rules.Type
This sheet uses data in 36.APM SEP Entry Rules sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides view into SEP Rules, grouped rule names and categorized by rule type.

Columns | Rows | Values | Filters
-- | -- | -- | --
 | EntryPointType | | |
 | | Controller | |
 | | ApplicationName | |
 | | AgentType | |
 | | TierName | |
 | | RuleName | |
 | | | RuleName (Count) | 
 | | | | IsExclusion
 | | | | IsEnabled

# 37.APM Developer Mode Nodes
This sheet provides list of Nodes that are in Developer Mode in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | --
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
TierName | String | | Name of Tier
TierID | String | | ID of Tier
NodeName | String | | Name of Node
NodeID | String | | ID of Node
BTName | String | | Name of Business Transaction
BTID | String | | ID of Business Transaction

# 38.APM Error Detection Rules
This sheet provides Error Detection Rule information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of APM agent
RuleName | String | Y | Name of the rule
RuleValue | String or Boolean | Y | Value of the rule setting
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 39.APM Error Ignore Messages
This sheet provides Error Detection Messages or Exceptions to ignore information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of APM agent
ExceptionClass | String | Y | Class of the exception or the <Message #> with # in the list of the rules
MatchType | String | Y | Type of match for the MessagePattern
MessagePattern | String | Y | Pattern of the exception or error message to match
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 40.APM Error Ignore Loggers
This sheet provides Error Detection Loggers to ignore information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of APM agent
LoggerName | String | Y | Name of the logger to ignore
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 41.APM Error Loggers
This sheet provides Error Detection Rule information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of APM agent
LoggerName | String | Y | Name of the logger configuration
IsEnabled | Boolean| Y | Is this configuration enabled
MatchClass | String | Y | Class to instrument
MatchMethod | String | Y | Method to instrument
MatchType | String | Y | Type of the instrumentation match. Appears to always be MATCHES_CLASS
MatchParameters | String | Y | Parameters of the function signature to instrument
ExceptionParam | Number | Y | Index of the function parameter that carries Exception
MessageParam | Number | Y | Index of the function parameter that carries error message
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 42.APM Error HTTP Codes
This sheet provides Error Detection Rule information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of APM agent
RangeName | String | Y | Name of the HTTP code range
IsEnabled | Boolean| Y | Is this configuration enabled
CaptureURL | Boolean| Y | Should URL be captured. Appears to always be true
CodeFrom | Number | Y | Lower bound of the HTTP error code to treat as error
CodeTo | Number | Y | Upper bound of the HTTP error code to treat as error
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 43.APM Error Redired Pages
This sheet provides Error Detection Rule information in all APM Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | -- 
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
AgentType | String | | Type of APM agent
PageName | String | Y | Name of the redirect page
IsEnabled | Boolean| Y | Is this configuration enabled
MatchType | String | Y | Type of the page name match
MatchPattern | String | Y | Value or pattern to match
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 50.DB Application Config
This sheet provides Application Configuration information about all DB Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | --
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
NumCollectorDefinitions | Integer | Y | Number of DB Collector Definitions in Controller
NumCustomMetrics | String | Y | Number of DB Custom Metrics in Controller
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 51.DB Collector Definitions
This sheet provides information about all Collector Definitions in all DB Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | --
Controller | URL | | Controller that was queried
CollectorName | String | | Name of Collector
CollectorType | String | | Type of Collector
CollectorStatus | String | | Status of Collector
AgentName | String | Y | Name of Database Agent that is assigned to serve this Collector
Host | String | Y | Hostname of the database server
Port | Integer | Y | Port of the database server
UserName | String | Y | User name of the user used to access the database server
IsEnabled | Boolean | Y | Is this Collector enabled
IsLoggingEnabled | Boolean | Y | Is logging enabled on this Collector
DatabaseName | String | Y | Not sure what this is for
FailoverPartner | String | Y | Not sure what this is for
SID | String | Y | SID or Service Name to use to connect
CustomConnectionString | String | Y | Custom database connection string specified for Collector
UseWindowsAuth | Boolean | Y | Use Windows Authentication to connect to database. SQL Server only
ConnectAsSysDBA | Boolean | Y | Connect as SysDBA user. Oracle only
UseServiceName | Boolean | Y | Use Service Name to connect. Oracle only (?)
UseSSL | Boolean | Y | Use SSL connectivity to OS (?)
IsEnterpriseDB | Boolean | Y | Not sure what this means
IsOSMonitoringEnabled | Boolean | Y | Is OS  Monitoring enabled
UseLocalWMI | Boolean | | Use Local WMI to collect OS hardware information. Windows only
HostOS | String | Y | Host Operating System
HostDomain | String | Y | Host Domain
HostUserName | String | Y | Username for Host OS monitoring
UseCertificateAuth | Boolean | Y | Use certificate authentication for OS harware monitoring
SSHPort | Integer | Y | Port for SSH login for OS monitoring
DBInstanceID | Integer | Y | Not sure what this is for
Region | String | Y | Not sure what this is
RemoveLiterals | Boolean | Y | Not sure what this is
IsLDAPEnabled | Boolean | Y | Not sure what this is
CreatedBy | String | | Who created this Collector
CreatedOn | DateTime | | When was this Collector created
ModifiedBy | String | | Who last modified this Collector
ModifiedOn | DateTime | | When was this Collector last modified
ConfigID | Integer | | ID of Collector Definition
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 52.DB Custom Metrics
This sheet provides information about all Database Custom Metrics in all DB Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | --
Controller | URL | | Controller that was queried
CollectorName | String | | Name of Collector
CollectorType | String | Y | Type of Collector
MetricName | String | | Name of Custom Metric
Frequency | Integer | Y | Frequency of execution of the query for this Custom Metric
Query | String | Y | SQL query to execute to produce this Custom Metric
SQLClauseType | String | Y | Type of SQL clause DML: SELECT, INSERT, UPDATE, DELETE, TRUNCATE; DDL: CREATE, ALTER, DROP; Security: GRANT, REVOKE; Stored Procedures: PROCCALL
SQLJoinType | String | Y | Join types: INNER, LEFT, RIGHT, FULL, SELF, CROSS
SQLGroupBy | Boolean | Y | Whether GROUP BY clause is present
SQLHaving | Boolean | Y | Whether HAVING clause is present
SQLOrderBy | Boolean | Y | Whether ORDER BY clause is present
SQLUnion | Boolean | Y | Whether UNION clause is present
SQLWhere | Boolean | Y | Whether WHERE clause is present
IsEvent | Boolean | Y | Not sure what this is
ConfigID | Integer | | ID of Collector Definition
MetricID | String | | ID of this Custom Metric
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 60.WEB Application Config
This sheet provides Application Configuration information about all WEB Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | --
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
ApplicationDescription | String | Y | Description of Application
ApplicationKey | String | | Application Key
NumPageRulesInclude | Integer | Y | Number of Include Page Rules
NumPageRulesExclude | Integer | Y | Number of Exclude Page Rules
NumVirtPageRulesInclude | Integer | Y | Number of Include Virtual Page Rules
NumVirtPageRulesExclude | Integer | Y | Number of Exclude Virtual Page Rules
NumAJAXRulesInclude | Integer | Y | Number of Include AJAX Rules
NumAJAXRulesExclude | Integer | Y | Number of Exclude AJAX Rules
NumSyntheticJobs | Integer | Y | Number of Synthetic Jobs
AgentHTTP | String | Y | Where to load agent from, HTTP
AgentHTTPS | String | Y | Where to load agent from, HTTPS
GeoHTTP | String | Y | Custom geo server, HTTP
GeoHTTPS | String | Y | Custom geo server, HTTPS
BeaconHTTP | String | Y | Where to send EUM beacons, HTTP
BeaconHTTPS | String | Y | Where to send EUM beacons, HTTPS
IsEnabled | Boolean | Y | Is this EUM Application enabled
IsXsccEnabled | Boolean | Y | Is Cross-site scripting enabled
HostOption | String | Y | Is the agent hosted by AppDynamics or elsewhere
AgentCode | String | Y | Code for adding agent to the web pages
IsJSErrorEnabled | Boolean | Y | Is JavaScript error reporting enabled
IsAJAXErrorEnabled | Boolean | Y | Is AJAX call error reporting enabled
IgnoreJSErrors | Array | Y | List of JavaScript errors to be ignored
IgnorePageNames | Array | Y | List of Page Names to be ignored
IgnoreURLs | Array | Y | List of URLs to be ignored
SlowThresholdType | String | Y | Type of Slow Page Threshold
SlowThreshold | Integer | Y | What is considered Slow
VerySlowThresholdType | String | Y | Type of Very Slow Page Threshold
VerySlowThreshold | String | Y | What is considered Very Slow
StallThresholdType | String | Y | Type of Stall Page Threshold
StallThreshold | String | Y | What is considered Stall
Percentiles | String | Y | List of enabled percentiles for page performance
SessionTimeout | Integer | Y | Session timeout setting
IsIPDisplayed | Boolean | Y | Is IP Address captured and displayed
EnableSlowSnapshots | Boolean | Y | Should Slow Snapshots be enabled
EnablePeriodicSnapshots | Boolean | Y | Should Periodic Snapshots be enabled
EnableErrorSnapshots | Boolean | Y | Should Error Snapshots be enabled
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 61.WEB Page Rules
This sheet provides information about all Web and Virtual, AJAX Request and IFrame Rules in all WEB Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | --
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
RuleName | String | | Name of the Rule
DetectionType | String | | Type of the rule (INCLUDE, EXCLUDE)
EntityCategory | String | | Type of entity targeted by rule (Ajax, AjaxEventsSvc, Pages&IFrames, VirtualPage)
IsEnabled | Boolean | Y | Is rule enabled
IsDefault | Boolean | Y | Is rule default
Priority | Integer | Y | Rule priority
MatchURL | String | Y | URL match
MatchIPAddress | String | Y | IP address match
MatchMobileApp | String | Y | Mobile Application name match. Not sure how it works
MatchUserAgent | String | Y | User Agent string match
MatchUserAgentType | String | Y | User Agent Type match
NamingType | String | Y | Type of naming option chosen
AnchorType | String | Y | Type of anchor naming option chosen
UrlSegments | Object | Y | URL segments to use in naming
AnchorSegments | Object | Y | Anchor segments to use in naming
RegexGroups | String | Y | Regex groups to use in naming
QueryStrings | String | Y | Querystrings to use in naming
DomainNameType | String | Y | Type of the Domain name to use in naming
UseProtocol | Boolean | Y | Use Protocol in naming
UseDomain | Boolean | Y | Use Domain in naming
UseURL | Boolean | Y | Use URL in naming
UseHTTP | Boolean | Y | Use scheme in naming
UseRegex | Boolean | Y | Use Regular Expression in naming
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 62.WEB Synthetic Jobs
This sheet provides information about all Web Synthetic Jobs in all WEB Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | --
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
JobName | String | | Name of the Synthetic Job
JobType | String | | Type of the Synthetic Job
IsUserEnabled | Boolean | Y | Is User mode enabled
IsSystemEnabled | Boolean | Y | Is System mode enabled. Not sure what this is
FailOnError | Boolean | Y | Should this job fail on error
IsPrivateAgent | Boolean | Y | Is Privately hosted agent used
Rate | Integer | Y | Frequency of execution
RateUnit | String | Y | Unit of frequency of execution
Days | Array | Y | List of days to execute Synthetic Job
Browsers | Array | Y | List of browsers to use to execute Synthetic Job
Locations | Array | Y | List of locations to use to execute Synthetic Job
NumLocations | Integer | Y | Number of Locations to execute Synthetic Job
ScheduleMode | String | Y | Type of schedule (NONE, ROUND_ROBIN_LOCATIONS)
URL | String | Y | URL to call, if job type is NONE
Script | String | Y | Script to execute, if job type is not NONE
Network | Object | Y | Settings for network speed for Synthetic Job
Config | Object | Y | Additional settings for Synthetic Job
PerfCriteria | Object | Y | Performance criteria evaluation for Synthetic Job
CreatedOn | String | | When was Synthetic Job Created, Local
CreatedOnUtc | String | | When was Synthetic Job Updated, Local
UpdatedOn | String | | When was Synthetic Job Updated, Local
UpdatedOnUtc | String | | When was Synthetic Job Updated, UTC
ApplicationID | Integer | | ID of Application in Controller
JobID | String | | ID of the Synthetic Job in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 70.MOBILE Application Config
This sheet provides Application Configuration information about all MOBILE Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | --
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
ApplicationDescription | String | Y | Description of Application
ApplicationKey | String | Y | Application Key
NumNetworkRulesInclude | Integer | Y | Number of Network Request Include rules
NumNetworkRulesExclude | Integer | Y | Number of Network Request Exclude rules
IsEnabled | Boolean | Y | Is this EUM Application enabled
SlowThresholdType | String | Y | Type of Slow Page Threshold
SlowThreshold | Integer | Y | What is considered Slow
VerySlowThresholdType | String | Y | Type of Very Slow Page Threshold
VerySlowThreshold | String | Y | What is considered Very Slow
StallThresholdType | String | Y | Type of Stall Page Threshold
StallThreshold | String | Y | What is considered Stall
Percentiles | String | Y | List of enabled percentiles for page performance
SessionTimeout | Integer | Y | Session timeout setting
CrashThreshold | Integer | Y | Number of crashes to serve as some sort of thresholds
IsIPDisplayed | Boolean | Y | Is IP Address captured and displayed
EnableScreenshot | Boolean | Y | Enable taking of screenshots
AutoScreenshot | Boolean | Y | Enable taking of screenshots. Not sure what this means
UseCellular | Boolean | Y | Should cellular data be used for reporting
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 71.MOBILE Network Req Rules
This sheet provides information about all Mobile Network Request Rules in all MOBILE Applications in all Controllers covered by this report.

Column | Data Type | Compared | Purpose
-- | -- | -- | --
Controller | URL | | Controller that was queried
ApplicationName | String | | Name of Application
RuleName | String | | Name of the Rule
DetectionType | String | | Type of the rule (INCLUDE, EXCLUDE)
IsEnabled | Boolean | Y | Is rule enabled
IsDefault | Boolean | Y | Is rule default
Priority | Integer | Y | Rule priority
MatchURL | String | Y | URL match
MatchIPAddress | String | Y | IP address match
MatchMobileApp | String | Y | Mobile Application name match. Not sure how it works
MatchUserAgent | String | Y | User Agent string match
MatchUserAgentType | String | Y | User Agent Type match
NamingType | String | Y | Type of naming option chosen
AnchorType | String | Y | Type of anchor naming option chosen
UrlSegments | Object | Y | URL segments to use in naming
AnchorSegments | Object | Y | Anchor segments to use in naming
RegexGroups | String | Y | Regex groups to use in naming
QueryStrings | String | Y | Querystrings to use in naming
DomainNameType | String | Y | Type of the Domain name to use in naming
UseProtocol | Boolean | Y | Use Protocol in naming
UseDomain | Boolean | Y | Use Domain in naming
UseURL | Boolean | Y | Use URL in naming
UseHTTP | Boolean | Y | Use scheme in naming
UseRegex | Boolean | Y | Use Regular Expression in naming
ApplicationID | Integer | | ID of Application in Controller
ControllerLink | URL | | Link to Controller
ApplicationLink | URL | | Link to Application in Controller

# 100.Config Differences
This sheet shows differences between all configuration rules, including missing and extra values.

Record with Difference=`DIFFERENT` means that the rule was present in both Applications being compared, and its value in Property is different.
Both values are shown in ReferenceValue and DifferenceValue.

Record with Difference=`MISSING` means that the rule was present in Application being compared to (ReferenceApp) but not in Application being compared (DifferenceApp).
Short rule representation in Application being compared to (ReferenceApp) is shown in ReferenceValue.

Record with Difference=`EXTRA` means that the rule was not present in Application being compared to (ReferenceApp) but was present in Application being compared (DifferenceApp).
Short rule representation in Application being compared to (DifferenceApp) is shown in DifferenceValue.

Following types of entities to compare are supported:

APM:
* APMApplicationConfiguration
* APMBTDiscoveryRule
* APMBTEntryRule
* APMBTScope
* APMBTEntryRule20
* APMBTDiscoveryRule20
* APMBackendRule
* APMAgentProperty
* APMBTConfiguration
* APMTierConfiguration
* APMMIDC
* APMHTTPDC
* APMCallGraphSetting
* APMCustomExitRule
* APMInformationPointRule
* APMServiceEndpointDiscoveryRule
* APMServiceEndpointEntryRule
* APMErrorDetectionRule
* APMErrorDetectionIgnoreMessage
* APMErrorDetectionIgnoreLogger
* APMErrorDetectionLogger
* APMErrorDetectionHTTPCode
* APMErrorDetectionRedirectPage

WEB EUM:
* WEBApplicationConfiguration
* WEBSyntheticJobDefinition
* WEBPageDetectionRule

MOBILE EUM:
* MOBILEApplicationConfiguration

DB:
* DBCollectorDefinition

Controller:
* ControllerSetting

APM, WEB, MOBILE and DB Applications:
* AlertAndRespondConfiguration
* HealthRule
* Action
* Policy

Column | Data Type | Purpose
-- | -- | -- 
EntityName | String | Name of configuration rule being compared
RuleType | String | Type of configuration rule
RuleSubType | String | Subtype of configuration rule
TierName | String | Name of Tier that this rule applies to, if present
EntityIdentifier | String | Unique Entity Identifier
ReferenceConroller | URL | Name of Controller in which the reference Application is in
ReferenceApp | String | Name of reference Application that is being compared to
DifferenceController | Integer | Name of Controller in which the Application that is being compared is in
DifferenceApp | String | Name of Application that is being compared
Difference | String | Type of difference, either DIFFERENT, MISSING or EXTRA
Property | String | Name of the property that is different, missing or extra
ReferenceValue | String | Value of property in reference Application that is being compared to
DifferenceValue | String | Value of property in Application that is being compared

# 100.Config Differences.Type
This sheet uses data in 100.Config Differences sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Rules by Type summarized by difference type in all Controllers and Applications

Columns | Rows | Values | Filters
-- | -- | -- | --
 | DifferenceController | | |
 | DifferenceApp | | |
 | Difference | | |
 | | RuleType | | 
 | | RuleSubType | | 
 | | TierName | | 
 | | EntityName | | 
 | | Property | | 
 | | | EntityName (Count) | 

Here is an example of all differences between two Applications shown in Pivot form:

![](../blob/master/docs/reports/Configuration/100.ConfigDifferences.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/100.ConfigDifferences.Type.png?raw=true)

Here is an example of all DIFFERENT differences between two Applications in tabular form:

![](../blob/master/docs/reports/Configuration/100.ConfigDifferences.png?raw=true)
[Full Size](../blob/master/docs/reports/Configuration/100.ConfigDifferences.png?raw=true)