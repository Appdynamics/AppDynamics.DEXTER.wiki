# Phases
AppDynamics DEXTER has 4 phases:

Phase | Purpose
-- | -- 
[Validation](#input-validation-phase) | Validate input, request and folder list of Applications
[Extract](#extract-phase) | Data is retrieved from Controller(s) and Application(s)
[Index](#index-phase) | Data is converted into data warehouse format (mostly CSV files)
[Report](#report-phase) | Excel, Flame Graph and other reports are generated

The phases run in this sequence Validate->Extract>Index->Report. 

The phases are broken out into multiple steps, also ran in certain sequence. 

Some steps run using multiple threads in parallel to speed things up. 

Only Extract phase requires access to the Controller. Index and Report phase work on downloaded data.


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
Extracts list of Applications in each Controller and Entities in each Application for APM Applications

Runs always on the applications of Type="APM"

Runs sequentially on 1 thread.

REST API used:

* controller/rest/serverstatus
* controller/rest/applications
* controller/rest/applications/{0}
* controller/rest/applications/{0}/tiers
* controller/rest/applications/{0}/nodes
* controller/rest/applications/{0}/business-transactions
* controller/rest/applications/{0}/backends
* controller/rest/applications/{0}/metric-data

RESTUI API used:

* controller/auth?action=login
* controller/restui/backendUiService/backendListViewData/{0}/false
* controller/restui/serviceEndpoint/list2/{0}/{0}/APPLICATION
* controller/restui/informationPointUiService/getAllInfoPointsListViewData
TODO!!!!!!!!!!!!!!!


## ExtractControllerSIMApplicationsAndEntities (2)
Extracts list of Applications in each Controller and Entities in each Application for Server Monitoring Applications

Runs always on the applications of Type="SIM"

Runs sequentially on 1 thread.

REST API used:

* controller/sim/v2/user/app
* controller/sim/v2/user/app/nodes
* controller/sim/v2/user/app/tiers
* controller/sim/v2/user/machines
* controller/sim/v2/user/groups
* controller/sim/v2/user/machines/{0}
* controller/sim/v2/user/machines/{0}/docker/containers
* controller/sim/v2/user/sam/targets/http
* controller/sim/v2/user/sam/targets/http/{0}
* controller/sim/v2/user/machines/{0}/processes
* controller/sim/v2/user/sam/target/{0}/events

## ExtractControllerDBApplicationsAndEntities (3)
Extracts list of Applications in each Controller and Entities in each Application for Database Monitoring Applications

Runs always on the applications of Type="DB"

Runs parallel on 4 threads.

RESTUI API used:

* controller/rest/databases/collectors
* controller/databasesui/databases/list
* controller/restui/databases/list
* controller/databasesui/waitStateFiltering/getAllWaitStatesForDBServer/{0}
* controller/restui/databases/reports/waitReportData?dbId={0}
* controller/restui/databases/queryListData
* controller/restui/databases/clientListData
* controller/restui/databases/getBlockingTreeData?dbId={0}
* controller/restui/databases/getBlockingTreeChildrenData?dbId={0}
* controller/databasesui/snapshot/getBTListViewData

## ExtractControllerAndApplicationConfiguration (4)
Extracts Controller settings, and configuration of each Application in each Controller

Runs only if Input\Configuration=true

Runs sequentially on 1 thread.

REST API used:

* controller/rest/configuration
* controller/ConfigObjectImportExportServlet?applicationId={0}
* api/accounts/{0}/applications/{1}/sep

## ExtractUsersGroupsRolesAndPermissions (5) 
Extracts users, groups, roles and permissions for each Controller

Runs only if Input\UsersGroupsRolesPermissions=true

Runs sequentially on 1 thread.

RESTUI API used:

* controller/restui/accountAdmin/getSecurityProviderType
* controller/restui/accountAdmin/getRequireStrongPasswords
* controller/restui/userAdministrationUiService/users
* controller/restui/groupAdministrationUiService/groupSummaries
* controller/restui/accountRoleAdministrationUiService/accountRoleSummaries
* controller/restui/userAdministrationUiService/users/{0}
* controller/restui/groupAdministrationUiService/group/{0}
* controller/restui/groupAdministrationUiService/groups/userids/{0}
* controller/restui/accountRoleAdministrationUiService/accountRoles/{0}

## ExtractApplicationAndEntityMetrics (6)
Extracts metrics for each Entity in each of the time ranges, with rollup true and false for each of the time ranges

Runs only if Input\Metrics=true

Runs parallel with 1 thread per entity type, 8 threads total.

REST API used:

* controller/rest/applications/{0}/metric-data

## ExtractApplicationAndEntityFlowmaps (7)
Extracts Flowmaps for each Entity in each of the time ranges

Runs only if Input\Flowmaps=true

Runs parallel with 1 thread per entity type, 5 threads total.

RESTUI API used:

* controller/restui/applicationFlowMapUiService/application/{0}
* controller/restui/componentFlowMapUiService/component/{0}
* controller/restui/nodeFlowMapUiService/node/{0}
* controller/restui/btFlowMapUiService/businessTransaction/{0}
* controller/restui/backendFlowMapUiService/backend/{0}

## ExtractEventsAndHealthRuleViolations (8)
Extracts all Events and Health Rule Violations in each Application in each of the time ranges

Runs only if Input\Events=true

Runs sequentially on 1 thread for Health Rules

Runs parallel for Events with 1 thread per event type, max 5 at a time.

These subsets of events are supported: [EVENT_TYPES](../blob/master/ProcessingSteps/JobStepBase.cs)

REST API used:

* controller/rest/applications/{0}/problems/healthrule-violations
* controller/rest/applications/{0}/events
* controller/ControllerAuditHistory

RESTUI API used:

* controller/restui/notificationUiService/notifications

## ExtractSnapshots (9)
Extracts all snapshots in each Application in each of the time ranges

Runs only if Input\Snapshot=true

Runs parallel with 8 threads extracting data. Can be overridden with --sequential command line switch

RESTUI API used:

* controller/restui/snapshot/snapshotListDataWithFilterHandle (list of snapshots)
* controller/restui/snapshot/getFilteredRSDListData (list of segments)
* controller/restui/snapshot/getRequestSegmentById (segment detail)
* controller/restui/snapshot/getErrorsForRsd (segment error detail
* controller/restui/snapshot/getCallGraphRoot (segment call graph)


# Index Phase
## IndexControllersApplicationsAndEntities (11)
Converts lists of Entities into data warehouse CSV format

Runs always for applications of Type="APM"

Runs sequentially on 1 thread.

## IndexControllerSIMApplicationsAndEntities (12)
Converts lists of Entities into data warehouse CSV format

Runs always for applications of Type="SIM"

Runs sequentially on 1 thread.

## IndexControllerDBApplicationsAndEntities (13)
Converts lists of Entities into data warehouse CSV format

Runs always for applications of Type="DB"

Runs sequentially on 1 thread.

## IndexControllerAndApplicationConfiguration (14)
Converts Controller and Application configuration into data warehouse CSV format

Runs only if Input\Configuration=true

Runs sequentially on 1 thread.

## IndexApplicationConfigurationComparison (15)
Compares all Application configuration against reference application 

Runs only if Input\Configuration=true

Runs sequentially on 1 thread.

## IndexUsersGroupsRolesAndPermissions (16) 
Converts lists of users and groups and permissions into data warehouse CSV format

Runs only if Input\UsersGroupsRolesPermissions=true

Runs sequentially on 1 thread.

## IndexApplicationAndEntityMetrics (17)
Converts Metric data for all Entities into data warehouse CSV format

Runs only if Input\Metrics=true

Runs parallel with 1 thread per entity type, 8 threads total.

## IndexApplicationAndEntityFlowmaps (18)
Converts flowmap data for all Entities into data warehouse CSV format

Runs only if Input\Flowmaps=true

Runs parallel with 1 thread per entity type, 5 threads total.

## IndexEventsAndHealthRuleViolations (19)
Converts Event data for all Entities into data warehouse CSV format

Runs only if Input\Events=true

Runs sequential.

## IndexSnapshots (20)
Converts Snapshot data (Segments, Exits, Backends, Business Data Collectors, Errors, Service Endpoints, Method Calls) for all Snapshots into data warehouse CSV format, enriching data along the way

Runs only if Input\Snapshot=true

Runs sequentially for each Business Transaction in Application.
Then either runs sequentially if number of Snapshots<100, or breaks list of Snapshots into chunks of 100 for parallel processing. 
Can be overridden with --sequential command line switch


# Report Phase
## ReportControlerApplicationsAndEntities (21)
Creates "Detected Entities" report for all Entities in each Application of Type="APM"

Runs only if Output\DetectedEntities=true

Runs sequential.

## ReportControlerSIMApplicationsAndEntities (22)
Creates "Detected Entities" report for all Entities in each Application of Type="SIM"

Runs only if Output\DetectedEntities=true

Runs sequential.

## ReportControlerDBApplicationsAndEntities (23)
Creates "Detected Entities" report for all Entities in each Application of Type="DB"

Runs only if Output\DetectedEntities=true

Runs sequential.

## ReportControllerAndApplicationConfiguration (24)
Creates "Detected Configuration" report for all Applications

Runs only if Input\Configuration=true and Output\Configuration=true

Runs sequential.

## ReportUsersGroupsRolesAndPermissions (25)
Creates "Users, Groups, Roles and Permissions" report for all Controllers

Runs only if Input\UsersGroupsRolesPermissions=true and Output\UsersGroupsRolesPermissions=true

Runs sequential.

## ReportApplicationAndEntityMetrics (26)
Creates "Entity Metrics" report with Calls Per Minute/Average Response Time/Errors Per Minute information for all time range and hourly breakdowns for all Entities in each Application

Runs only if Input\Metrics=true and Output\EntityMetrics=true

Runs sequential.

## ReportApplicationAndEntityMetricGraphs (27)
Created "Entity Metric Graphs" Report with Calls Per Minute/Average Response Time/Errors Per Minute information as well as all other metric information for all time ranges and hourly breakdowns for all Entities in each Application, including metric detail and visual graphs

Runs only if Input\Metrics=true and Output\EntityMetricGraphs=true

Runs parallel with 1 thread per entity type, 8 threads total.

## ReportEventsAndHealthRuleViolations (28)
Creates "Detected Events" report for all Applications 

Runs only if Input\Events=true and Output\Events=true

Runs sequential.

## ReportSnapshots (29)
Creates "Snapshots" report for all Applications, including Snapshot, Segment, Exit Call, Service Endpoint, Business Data and Error data

Runs only if Input\Snapshot=true and Output\Snapshot=true

Runs sequential.

## ReportSnapshotsMethodCallLines (30)
Creates "Snapshot Method Calls" report for all Applications, including including Method Call and Method Call Frequency sheets

Runs only if Input\Snapshot=true and Output\Snapshot=true

Runs sequential.

## ReportIndividualApplicationAndEntityDetails (31)
Creates "Entity Details" Report for each Entity in each Application

Runs only if (Input\Flowmaps=true, Input\Metrics=true, Input\Snapshots or Input\Events=true) and Output\EntityDetails=true

Runs parallel with 1 thread per entity type, 7 threads total.

## ReportFlameGraphs (32)
Creates "Flame Graphs" Report for Application, Tiers, Nodes, Business Transactions

Runs only if Input\Snapshots=true and Output\FlameGraphs=true

Runs parallel with 1 thread per entity type, 5 threads total.


# End
## Done (50)
This is the final status if no errors occur

## Error (100)
This is the final status if errors occur