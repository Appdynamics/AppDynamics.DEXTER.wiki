# Phases
AppDynamics DEXTER has 4 phases:

Phase | Purpose
-- | -- 
[Validation](#input-validation-phase) | Validate input, request and folder list of Applications
[Extract](#extract-phase) | Data is retrieved from Controller(s) and Application(s)
[Index](#index-phase) | Data is converted into data warehouse format (mostly CSV files)
[Report](#report-phase) | Excel, Flame Graph and other reports are generated

The phases run sequentially Validate->Extract>Index->Report. 

The phases are broken out into multiple steps, also ran in certain sequence. 

Some steps run multiple threads in parallel to speed things up.

# Validation Phase
Validates job file for validity
Prompts for Controller credentials
Connects to Controller(s) and retrieves list of Applications
Chooses Applications from the list based on what is asked for in Job File
Saves results in an expanded copy of job file in output folder called jobparameters.json

REST API used:

controller/rest/applications

# Extract Phase
## ExtractControllerApplicationsAndEntities (1)
Extracts list of Applications in each Controller and Entities in each Application

Runs always. 

Runs sequentially on 1 thread.

REST API used:

controller/rest/serverstatus
controller/rest/applications
controller/rest/applications/{0}
controller/rest/applications/{0}/tiers
controller/rest/applications/{0}/nodes
controller/rest/applications/{0}/business-transactions
controller/rest/applications/{0}/backends
controller/rest/applications/{0}/metric-data

RESTUI API used:

controller/auth?action=login
controller/restui/backendUiService/backendListViewData/{0}/false
controller/restui/serviceEndpoint/list2/{0}/{0}/APPLICATION
controller/restui/informationPointUiService/getAllInfoPointsListViewData

## ExtractControllerAndApplicationConfiguration (2)
Extracts Controller settings, and configuration of each Application in each Controller

Runs only if Input\Configuration=true

Runs sequentially on 1 thread.

REST API used:

controller/rest/configuration
controller/ConfigObjectImportExportServlet?applicationId={0}

## ExtractApplicationAndEntityMetrics (3)
Extracts metrics for each Entity in each of the time ranges, with rollup true and false for each of the time ranges

Runs only if Input\Metrics=true

Runs parallel with 1 thread per entity type, 8 threads total.

REST API used:

controller/rest/applications/{0}/metric-data

## ExtractApplicationAndEntityFlowmaps (4)
Extracts Flowmaps for each Entity in each of the time ranges

Runs only if Input\Flowmaps=true

Runs parallel with 1 thread per entity type, 5 threads total.

RESTUI API used:

controller/restui/applicationFlowMapUiService/application/{0}
controller/restui/componentFlowMapUiService/component/{0}
controller/restui/nodeFlowMapUiService/node/{0}
controller/restui/btFlowMapUiService/businessTransaction/{0}
controller/restui/backendFlowMapUiService/backend/{0}

## ExtractEventsAndHealthRuleViolations (5)
Extracts all Events and Health Rule Violations in each Application in each of the time ranges

Runs only if Input\Events=true

Runs sequentially on 1 thread for Health Rules

Runs parallel for Events with 1 thread per event type, max 5 at a time.

These subsets of events are supported: [EVENT_TYPES](../blob/master/ProcessingSteps/JobStepBase.cs)

REST API used:

controller/rest/applications/{0}/problems/healthrule-violations
controller/rest/applications/{0}/events

## ExtractSnapshots (6)
Extracts all snapshots in each Application in each of the time ranges

Runs only if Input\Snapshot=true

Runs parallel with 8 threads extracting data. Can be overridden with --sequential command line switch

RESTUI API used:

controller/restui/snapshot/snapshotListDataWithFilterHandle (list of snapshots)
controller/restui/snapshot/getFilteredRSDListData (list of segments)
controller/restui/snapshot/getRequestSegmentById (segment detail)
controller/restui/snapshot/getErrorsForRsd (segment error detail
controller/restui/snapshot/getCallGraphRoot (segment call graph)

# Index Phase
## IndexControllersApplicationsAndEntities (11)
Converts lists of Entities into data warehouse CSV format

Runs always

Runs sequentially on 1 thread.

## IndexControllerAndApplicationConfiguration (12)
Converts Controller and Application configuration into data warehouse CSV format

Runs only if Input\Configuration=true

Runs sequentially on 1 thread.

## IndexApplicationAndEntityMetrics (13)
Converts Metric data for all Entities into data warehouse CSV format

Runs only if Input\Metrics=true

Runs parallel with 1 thread per entity type, 8 threads total.

## IndexApplicationAndEntityFlowmaps (14)
Converts flowmap data for all Entities into data warehouse CSV format

Runs only if Input\Flowmaps=true

Runs parallel with 1 thread per entity type, 5 threads total.

## IndexEventsAndHealthRuleViolations (15)
Converts Event data for all Entities into data warehouse CSV format

Runs only if Input\Events=true

Runs sequential.

## IndexSnapshots (16)
Converts Snapshot data (Segments, Exits, Backends, Business Data Collectors, Errors, Service Endpoints, Method Calls) for all Snapshots into data warehouse CSV format, enriching data along the way

Runs only if Input\Snapshot=true

Runs parallel with each thread processing 100 snapshots at a time. Can be overridden with --sequential command line switch

# Report Phase
## ReportControlerApplicationsAndEntities (21)
Creates "Detected Entities" report for all Entities in each Application

Runs only if Output\DetectedEntities=true

Runs sequential.

## ReportControllerAndApplicationConfiguration (22)
Creates "Detected Configuration" report for all Applications

Runs only if Input\Configuration=true and Output\Configuration=true

Runs sequential.

## ReportApplicationAndEntityMetrics (23)
Creates "Entity Metrics" report with Calls Per Minute/Average Response Time/Errors Per Minute information for all time range and hourly breakdowns for all Entities in each Application

Runs only if Input\Metrics=true and Output\EntityMetrics=true

Runs sequential.

## ReportApplicationAndEntityMetricGraphs (24)
Created "Entity Metric Graphs" Report with Calls Per Minute/Average Response Time/Errors Per Minute information as well as all other metric information for all time ranges and hourly breakdowns for all Entities in each Application, including metric detail and visual graphs

Runs only if Input\Metrics=true and Output\EntityMetricGraphs=true

Runs parallel with 1 thread per entity type, 8 threads total.

## ReportEventsAndHealthRuleViolations (25)
Creates "Detected Events" report for all Applications 

Runs only if Input\Events=true and Output\Events=true

Runs sequential.

## ReportSnapshots (26)
Creates "Snapshots" report for all Applications, including Snapshot, Segment, Exit Call, Service Endpoint, Business Data and Error data

Runs only if Input\Snapshot=true and Output\Snapshot=true

Runs sequential.

## ReportSnapshotsMethodCallLines (27)
Creates "Snapshot Method Calls" report for all Applications, including including Method Call and Method Call Frequency sheets

Runs only if Input\Snapshot=true and Output\Snapshot=true

Runs sequential.

## ReportIndividualApplicationAndEntityDetails (28)
Creates "Entity Details" Report for each Entity in each Application

Runs only if (Input\Flowmaps=true, Input\Metrics=true, Input\Snapshots or Input\Events=true) and Output\EntityDetails=true

Runs parallel with 1 thread per entity type, 7 threads total.

## ReportFlameGraphs (29)
Creates "Flame Graphs" Report for Application, Tiers, Nodes, Business Transactions and all Snapsthos

Runs only if Input\Snapshots=true and Output\FlameGraphs =true

Runs parallel with 1 thread per entity type, 5 threads total.

# End
##Done (30)
This is the final status if no errors occur

## Error (100)
This is the final status if errors occur

# Step Durations
The timing report is output to Reports folder as StepTimings.csv.

## Duration of Extract
The duration of the Extract phase depends on:
* The number of Applications to query 
  * More Applications => More work to retrieve anything)
* The complexity of Applications being queried
  * More Tiers, Business Transactions, Configuration rules and so on => More time to retrieve Metrics and Flowmaps
* The busy-ness of Applications being queriedo	More Snapshots => More time to retrieve Snapshots
  * More Events => More time to retrieve Events
* Whether sequential or parallel mode is chosen
  * Sequential => Longer
* Ability of Controller to respond to queries in timely interval, especially for Snapshot retrieval
  * Slower Controller => Longer
* Your network connection
  * Slower => Longer

Phase | Duration
-- | --
ExtractControllerApplicationsAndEntities (1) | 1-4 seconds per Application
ExtractControllerAndApplicationConfiguration (2) | 10-40 seconds per Application
ExtractApplicationAndEntityMetrics (3) | 5-20 seconds per Entity Type (Tier, Node, Backend, etc.), depending on number of metric sets requested and number of time ranges
ExtractApplicationAndEntityFlowmaps (4)  | 1-2 minutes for each 200 Entities per Application
Or
~100 ms per entity (Tier, Node, Backend, etc.)
ExtractEventsAndHealthRuleViolations (5) | 10-30 seconds for each Application
ExtractSnapshots (6) | 0.5-5 seconds per Snapshot, depending on Snapshot size 


