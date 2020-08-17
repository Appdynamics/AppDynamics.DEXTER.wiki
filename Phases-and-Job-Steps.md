# Execution Sequence
AppDynamics DEXTER runs the requested job in sequence Validate->Extract->Index->Report->Done.

The phases are broken out into multiple steps, also ran in certain sequence. These are listed in [Steps Router](../blob/master/ProcessingSteps/JobStepRouter.cs).

Some steps run using multiple threads in parallel to speed things up. 

Only Extract phase requires access to the Controller. Index and Report phase work on data downloaded during Extract phase.

# Phases
Phase | Step | Purpose
-- | -- | --
[Validation](#validation-phase) | | Validate input, request and folder list of Applications
[Extract](#extract-phase) | | Data is retrieved from Controller(s) and Application(s)
 | | [ExtractControllerVersionAndApplications (1)](#extractcontrollerversionandapplications-1) | 
 | | [ExtractControllerConfiguration (2)](#extractcontrollerconfiguration-2) | 
 | | [ExtractControllerUsersGroupsRolesAndPermissions (3)](#extractcontrollerusersgroupsrolesandpermissions-3) | 
 | | [ExtractDashboards (4)](#ExtractDashboards-4) | 
 | | [ExtractLicenses (5)](#ExtractLicenses-5) | 
 | | [ExtractControllerAuditEventsAndNotifications (6)](#ExtractControllerAuditEventsAndNotifications-6) | 
 | | [ExtractApplicationEventsAndHealthRuleViolations (7)](#ExtractApplicationEventsAndHealthRuleViolations-7) | 
 | | [ExtractApplicationHealthRulesAlertsPolicies (10)](#ExtractApplicationHealthRulesAlertsPolicies-10) | 
 | | [ExtractAPMConfiguration (11)](#extractapmconfiguration-11) | 
 | | [ExtractDBConfiguration (12)](#extractdbconfiguration-12) | 
 | | [ExtractWEBConfiguration (13)](#extractwebconfiguration-13) | 
 | | [ExtractMOBILEConfiguration (14)](#extractmobileconfiguration-14) | 
 | | [ExtractBIQConfiguration (15)](#extractbiqconfiguration-15) | 
 | | [ExtractAPMEntities (20)](#extractapmentities-20) | 
 | | [ExtractSIMEntities (21)](#extractsimentities-21) | 
 | | [ExtractDBEntities (22)](#extractdbentities-22) | 
 | | [ExtractWEBEntities (23)](#extractwebentities-23) | 
 | | [ExtractMOBILEEntities (24)](#extractmobileentities-24) | 
 | | [ExtractBIQEntities (25)](#extractbiqentities-25) | 
 | | [ExtractAPMMetrics (30)](#extractapmmetrics-30) | 
 | | [ExtractSIMMetrics (31)](#extractsimmetrics-31) | 
 | | [ExtractDBMetrics (32)](#extractdbmetrics-32) | 
 | | [ExtractWEBMetrics (33)](#extractwebmetrics-33) | 
 | | [ExtractMOBILEMetrics (34)](#extractmobilemetrics-34) | 
 | | [ExtractBIQMetrics (35)](#extractbiqmetrics-35) | 
 | | [ExtractAPMMetricsList (36)](#extractapmmetricslist-36) | 
 | | [ExtractAPMFlowmaps (40)](#extractapmflowmaps-40) | 
 | | [ExtractAPMEntityDashboardScreenshots (42)](#extractapmentitydashboardscreenshots-42) | 
 | | [ExtractAPMSnapshots (43)](#extractapmsnapshots-43) | 
[Index](#index-phase) | | Data is converted into data warehouse format (CSV files)
 | | [IndexControllerVersionAndApplications (50)](#indexcontrollerversionandapplications-50) | 
 | | [IndexControllerConfiguration (51)](#indexcontrollerconfiguration-51) | 
 | | [IndexControllerUsersGroupsRolesAndPermissions (52)](#indexcontrollerusersgroupsrolesandpermissions-52) | 
 | | [IndexDashboards (53)](#indexdashboards-53) | 
 | | [IndexLicenses (54)](#indexlicenses-54) | 
 | | [IndexControllerAuditEventsAndNotifications (55)](#indexcontrollerauditeventsandnotifications-55) | 
 | | [IndexApplicationEventsAndHealthRuleViolations (56)](#indexapplicationeventsandhealthruleviolations-56) | 
 | | [IndexAPMEntities (60)](#indexapmentities-60) | 
 | | [IndexSIMEntities (61)](#indexsimentities-61) | 
 | | [IndexDBEntities (62)](#indexdbentities-62) | 
 | | [IndexWEBEntities (63)](#indexwebentities-63) | 
 | | [IndexMOBILEEntities (64)](#indexmobileentities-64) | 
 | | [IndexBIQEntities (65)](#indexbiqentities-65) | 
 | | [IndexApplicationHealthRulesAlertsPolicies (70)](#indexapplicationhealthrulesalertspolicies-70) | 
 | | [IndexAPMConfiguration (71)](#indexapmconfiguration-71) | 
 | | [IndexDBConfiguration (72)](#indexdbconfiguration-72) | 
 | | [IndexWEBConfiguration (73)](#indexwebconfiguration-73) | 
 | | [IndexMOBILEConfiguration (74)](#indexmobileconfiguration-74) | 
 | | [IndexBIQConfiguration (75)](#indexbiqconfiguration-75) | 
 | | [IndexApplicationConfigurationDifferences (76)](#IndexApplicationConfigurationDifferences-76) | 
 | | [IndexAPMMetrics (80)](#indexapmmetrics-80) | 
 | | [IndexSIMMetrics (81)](#indexsimmetrics-81) | 
 | | [IndexDBMetrics (82)](#indexdbmetrics-82) | 
 | | [IndexWEBMetrics (83)](#indexwebmetrics-83) | 
 | | [IndexMOBILEMetrics (84)](#indexmobilemetrics-84) | 
 | | [IndexBIQMetrics (85)](#indexbiqmetrics-85) | 
 | | [IndexAPMFlowmaps (88)](#indexapmflowmaps-88) | 
 | | [IndexAPMSnapshots (89)](#indexapmsnapshots-89) | 
 | | [IndexControllerHealthCheck (90)](#indexcontrollerhealthcheck-90) | 
 | | [IndexAPMHealthCheck (91)](#indexapmhealthcheck-91) | 
[Report](#report-phase) | | Excel and Flame Graph are generated using CSV files
 | | [ReportControllerAndApplicationConfiguration (100)](#reportcontrollerandapplicationconfiguration-100) | 
 | | [ReportControllerUsersGroupsRolesAndPermissions (101)](#reportcontrollerusersgroupsrolesandpermissions-101) | 
 | | [ReportDashboards (102)](#reportdashboards-102) | 
 | | [ReportLicenses (103)](#reportlicenses-103) | 
 | | [ReportApplicationEventsAndHealthRuleViolations (104)](#reportapplicationeventsandhealthruleviolations-104) | 
 | | [ReportAPMEntities (110)](#reportapmentities-110) | 
 | | [ReportSIMEntities (111)](#reportsimentities-111) | 
 | | [ReportDBEntities (112)](#reportdbentities-112) | 
 | | [ReportWEBEntities (113)](#reportwebentities-113) | 
 | | [ReportMOBILEEntities (114)](#reportmobileentities-114) | 
 | | [ReportBIQEntities (115)](#reportbiqentities-115) | 
 | | [ReportAPMMetrics (120)](#reportapmmetrics-120) | 
 | | [ReportAPMMetricGraphs (121)](#reportapmmetricgraphs-121) | 
 | | [ReportAPMFlowmaps (122)](#reportapmflowmaps-122) | 
 | | [ReportAPMMetricsList (125)](#reportapmmetricslist-125) | 
 | | [ReportAPMSnapshots (130)](#reportapmsnapshots-130) | 
 | | [ReportAPMSnapshotsMethodCallLines (131)](#reportapmsnapshotsmethodcalllines-131) | 
 | | [ReportAPMFlameGraphs (132)](#reportapmflamegraphs-132) | 
 | | [ReportAPMEntityDetails (135)](#reportapmentitydetails-135) | 
 | | [ReportHealthCheck (140)](#reporthealthcheck-140) | 
 | | [ReportAPMApplicationSummary (141)](#reportapmapplicationsummary-141) | 
 | | [ReportAPMEntityDashboardScreenshots (150)](#reportapmentitydashboardscreenshots-150) |
 | | [ReportAPMIndividualSnapshots (160)](#reportapmindividualsnapshots-160) |
[End](#end-phase) | | End phase
 | | [Done](#done-500) | Successful completion
 | | [Error](#error--1) | Error completion

# Validation Phase
Validates job file for validity and prepares list of Applications to work on:

* Prompts for Controller credentials
* Connects to Controller(s) and retrieves list of all Applications of all types
* Chooses Applications from the list based on what is asked for in Job File
* Saves results in an expanded copy of job file in output folder called jobparameters.json

REST API used:

    controller/rest/applications
    controller/sim/v2/user/app

RESTUI API used:

    controller/restui/applicationManagerUiBean/getApplicationsAllTypes
    controller/restui/eumApplications/getAllMobileApplicationsData
    controller/databasesui/databases/list

# Extract Phase
## ExtractControllerVersionAndApplications (1)
Gets Controller version and list of all Applications of all types.

Runs always.

Runs sequentially on 1 thread.

REST API used:

    controller/rest/serverstatus
    controller/rest/applications

RESTUI API used:

    controller/restui/applicationManagerUiBean/getApplicationsAllTypes
    controller/restui/eumApplications/getAllMobileApplicationsData

## ExtractControllerConfiguration (2)
Gets Controller-wide configuration, including Controller Settings and HTTP and Email Alert Templates.

Runs only if Input\Configuration=true.

Runs sequentially on 1 thread.

REST API used:

    controller/rest/configuration
    controller/actiontemplate/httprequest
    controller/actiontemplate/email

RESTUI API used:

    controller/restui/httpaction/getHttpRequestActionPlanList
    controller/restui/emailaction/getCustomEmailActionPlanList

## ExtractControllerUsersGroupsRolesAndPermissions (3)
Extracts users, groups, roles and permissions.

Runs only if Input\UsersGroupsRolesPermissions=true.

Runs sequentially on 1 thread.

RESTUI API used:

    controller/restui/accountAdmin/getSecurityProviderType
    controller/restui/accountAdmin/getRequireStrongPasswords
    controller/restui/userAdministrationUiService/users
    controller/restui/groupAdministrationUiService/groupSummaries
    controller/restui/accountRoleAdministrationUiService/accountRoleSummaries
    controller/restui/userAdministrationUiService/users/{0}
    controller/restui/groupAdministrationUiService/group/{0}
    controller/restui/groupAdministrationUiService/groups/userids/{0}
    controller/restui/accountRoleAdministrationUiService/accountRoles/{0}

## ExtractDashboards (4)
Extracts Dashboards, including widgets and time series data.

Runs only if Input\Dashboards=true.

Runs parallel on 8 threads.

RESTUI API used:

    controller/restui/dashboards/getAllDashboardsByType/false
    controller/CustomDashboardImportExportServlet?dashboardId={0}

## ExtractLicenses (5)
Extracts Licenses, License Rules and their usage.

Runs only if Input\Licenses=true.

Runs sequential.

REST API used:

    api/accounts/myaccount
    api/accounts/{0}/licensemodules
    api/accounts/{0}/licensemodules/{1}/properties
    api/accounts/{0}/licensemodules/{1}/usages?startdate={2:yyyy-MM-ddTHH:mm:ssK}&enddate={3:yyyy-MM-ddTHH:mm:ssK}&showfiveminutesresolution=false
    mds/v1/license/rules
    mds/v1/license/rules/{0}

RESTUI API used:

    controller/restui/licenseRule/getApmLicenseRuleDetailViewData/{0}
    controller/restui/licenseRule/getAllApplications
    controller/restui/licenseRule/getAllMachines
    controller/restui/user/account

## ExtractControllerAuditEventsAndNotifications (6)
Extracts Controller Audit Events and Notifications for the Controller.

Runs only if Input\Events=true.

Runs sequentially on 1 thread.

REST API used:

    controller/ControllerAuditHistory

RESTUI API used:

    controller/restui/notificationUiService/notifications

## ExtractApplicationEventsAndHealthRuleViolations (7)
Extracts all Events and Health Rule Violations in each Application.

Runs only if Input\Events=true.

Runs sequentially on 1 thread for Health Rules.

Runs parallel for Events with 1 thread per event type, max 5 at a time.

These list of events types that are supported is in [EVENT_TYPES](../blob/master/ProcessingSteps/JobStepBase.cs).

REST API used:

    controller/rest/applications/{0}/problems/healthrule-violations
    controller/rest/applications/{0}/events

## ExtractApplicationHealthRulesAlertsPolicies (10)
Extracts all Health Rules, Policies and Actions for each Application.

Runs only if Input\Configuration=true.

Runs sequentially on 1 thread.

REST API used:

    controller/healthrules/{0}

RESTUI API used:

    controller/restui/policy2/policies/{0}
    controller/restui/policy/getPolicyListViewData/{0}
    controller/restui/policy/getActionsListViewData/{0}

## ExtractAPMConfiguration (11)
Extracts configuration for Application Performance Monitoring Applications.

Runs only if Input\Configuration=true.

Runs sequentially on 1 thread.

Runs only for applications of Type="APM".

REST API used:

    controller/rest/configuration
    controller/ConfigObjectImportExportServlet?applicationId={0}
    api/accounts/myaccount
    api/accounts/{0}/applications/{1}/sep

RESTUI API used:

    controller/restui/applicationManagerUiBean/getDevModeConfig/{0}
    controller/restui/applicationManagerUiBean/applicationConfiguration/{0}

## ExtractDBConfiguration (12)
Extracts configuration for Database Monitoring Applications.

Runs only if Input\Configuration=true.

Runs parallel on 4 threads.

Runs only for applications of Type="DB".

RESTUI API used:

    controller/databasesui/collectors
    controller/databasesui/dbCustomQueryMetrics/getAll

## ExtractWEBConfiguration (13)
Extracts configuration for Web End User Monitoring Applications.

Runs only if Input\Configuration=true.

Runs parallel on 4 threads.

Runs only for applications of Type="WEB".

RESTUI API used:

    controller/restui/eumConfigurationUiService/getAppKey/{0}
    controller/restui/browserRUMConfig/getInstrumentationConfig/{0}
    controller/restui/eumConfigurationUiService/isEUMWebEnabled/{0}
    controller/restui/browserRUMConfig/getPagesAndFramesConfig/{0}
    controller/restui/browserRUMConfig/getAJAXConfig/{0}
    controller/restui/browserRUMConfig/getVirtualPagesConfig/{0}
    controller/restui/browserRUMConfig/getErrorDetectionConfig/{0}
    controller/restui/browserRUMConfig/getSettingsConfig/{0}
    controller/restui/synthetic/schedule/getJobList

## ExtractMOBILEConfiguration (14)
Extracts configuration for Mobile End User Monitoring Applications.

Runs only if Input\Configuration=true.

Runs parallel on 4 threads.

Runs only for applications of Type="MOBILE".

RESTUI API used:

    controller/restui/eumConfigurationUiService/getAppKey/{0}
    controller/restui/eumConfigurationUiService/isEUMMobileEnabled/{0}
    controller/restui/mobileRUMConfig/settingsConfig/{0}
    controller/restui/mobileRUMConfig/networkRequestsConfig/{0}

## ExtractBIQConfiguration (15)
Not implemented yet.

## ExtractAPMEntities (20)
Extracts detected Entities and their properties for APM Applications.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="APM".

Runs sequentially on 1 thread for most tasks. 

Runs parallel on 5 threads for DB Monitoring to Backend mappings.

Runs parallel on 5 threads for Node Properties.

REST API used:

    controller/rest/applications/{0}
    controller/rest/applications/{0}/tiers
    controller/rest/applications/{0}/nodes
    controller/rest/applications/{0}/business-transactions
    controller/rest/applications/{0}/backends
    controller/rest/applications/{0}/metric-data

RESTUI API used:

    controller/restui/backendUiService/backendListViewData/{0}/false
    controller/databasesui/databases/backendMapping/getMappedDBServer?backendId={0}
    controller/restui/serviceEndpoint/list2/{0}/{0}/APPLICATION
    controller/restui/informationPointUiService/getAllInfoPointsListViewData
    controller/restui/nodeUiService/appAgentByNodeId/{0}
    controller/restui/components/getNodeViewData/{0}/{1}
    controller/restui/backendUiService/resolvedBackendsForTier/{0}
    controller/restui/overflowtraffic/event

## ExtractSIMEntities (21)
Extracts detected Entities and their properties for Server Infrastructure Monitoring Applications.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="SIM".

Runs sequentially on 1 thread for most items.

Runs parallel on 10 threads for Container Details, Disk, Network and and Processes details for each Machine.

REST API used:

    controller/sim/v2/user/app/nodes
    controller/sim/v2/user/app/tiers
    controller/sim/v2/user/machines
    controller/sim/v2/user/groups
    controller/sim/v2/user/machines/{0}
    controller/sim/v2/user/machines/{0}/docker/containers
    controller/sim/v2/user/machines/{0}/processes
    controller/sim/v2/user/sam/targets/http
    controller/sim/v2/user/sam/targets/http/{0}
    controller/sim/v2/user/sam/target/{0}/events

## ExtractDBEntities (22)
Extracts detected Entities and their properties for DB Collectors.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="DB".

Runs in parallel on 5 threads.

RESTUI API used:

    controller/databasesui/collectors
    controller/databasesui/databases/list
    controller/databasesui/waitStateFiltering/getAllWaitStatesForDBServer/{0}
    controller/restui/databases/reports/waitReportData?dbId={0}
    controller/restui/databases/queryListData
    controller/restui/databases/clientListData
    controller/restui/databases/getBlockingTreeData?dbId={0}
    controller/restui/databases/getBlockingTreeChildrenData?dbId={0}
    controller/databasesui/snapshot/getBTListViewData

## ExtractWEBEntities (23)
Extracts detected Entities and their properties for WEB Applications.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="WEB".

Runs sequentially for list of Pages and Geo Regions.

Runs in parallel on 10 threads for Page performance.

REST API used:

    controller/restui/web/pagelist
    controller/restui/pages/details
    controller/restui/geoDashboardUiService/getEUMWebGeoDashboardSubLocationsData

## ExtractMOBILEEntities (24)
Extracts detected Entities and their properties for MOBILE Applications.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="MOBILE".

Runs sequentially for list of Network Requests.

Runs in parallel on 10 threads for Network Request performance.

REST API used:

    controller/restui/mobile/networkrequestlist
    controller/restui/mobileRequests/requestData

## ExtractBIQEntities (25)
Extracts detected Entities and their properties for BIQ Applications.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="BIQ".

Runs sequentially on 1 thread. 

RESTUI API used:

    controller/restui/analyticsSavedSearches/getAllAnalyticsSavedSearches
    controller/restui/analyticsMetric/getAnalyticsScheduledQueryReports
    controller/restui/analytics/biz_outcome/definitions/summary
    controller/restui/analytics/slm/performance-configs
    controller/restui/analytics/schema
    controller/restui/analytics/v1/store/metadata/getFieldDefinitions

## ExtractAPMMetrics (30)
Extracts metrics for each APM Entity, with rollup true and false for each of the time ranges.

Runs only if Input\Metrics=true.

Runs only for applications of Type="APM".

Runs parallel with 1 thread per entity type, 8 threads total.

REST API used:

    controller/rest/applications/{0}/metric-data

## ExtractSIMMetrics (31)
Extracts metric values for SIM entities.

Runs only if Input\Metrics=true.

Runs only for applications of Type="SIM".

Runs parallel with 1 thread per entity type, 2 threads total.

REST API used:

    controller/rest/applications/{0}/metric-data

## ExtractDBMetrics (32)
Extracts metric values for DB entities.

Runs only if Input\Metrics=true.

Runs only for applications of Type="DB".

Runs sequential.

REST API used:

    controller/rest/applications/{0}/metric-data

## ExtractWEBMetrics (33)
Extracts metric values for WEB entities.

Runs only if Input\Metrics=true.

Runs only for applications of Type="WEB".

Runs parallel with 1 thread per entity type, 5 threads total.

REST API used:

    controller/rest/applications/{0}/metric-data

## ExtractMOBILEMetrics (34)
Extracts metric values for MOBILE entities.

Runs only if Input\Metrics=true.

Runs only for applications of Type="MOBILE".

Runs parallel with 1 thread per entity type, 2 threads total.

REST API used:

    controller/rest/applications/{0}/metric-data

## ExtractBIQMetrics (35)
Extracts metric values for BIQ entities.

Runs only if Input\Metrics=true.

Runs only for applications of Type="BIQ".

Runs parallel with 1 thread per entity type, 2 threads total.

REST API used:

    controller/rest/applications/{0}/metric-data

## ExtractAPMMetricsList (36) 
Extracts list of APM metrics.

Runs only if Input\MetricsList=true.

Runs parallel with 9 threads.

REST API used:

    controller/rest/applications/{0}/metric-data

## ExtractAPMFlowmaps (40)
Extracts Flowmaps for each APM Entity.

Runs only if Input\Flowmaps=true.

Runs only for applications of Type="APM".

Runs parallel with 1 thread per entity type, 5 threads total.

RESTUI API used:

    controller/restui/applicationFlowMapUiService/application/{0}
    controller/restui/componentFlowMapUiService/component/{0}
    controller/restui/nodeFlowMapUiService/node/{0}
    controller/restui/btFlowMapUiService/businessTransaction/{0}
    controller/restui/backendFlowMapUiService/backend/{0}

## ExtractAPMEntityDashboardScreenshots (42)
Extracts all screenshots of entities in APM Applications.

Runs only if Input\EntityDashboards=true.

## ExtractAPMSnapshots (43)
Extracts all Snapshots in each APM Application.

Runs only if Input\Snapshots=true.

Runs only for applications of Type="APM".

Runs sequential to extract list of snapshots.

Runs parallel with 8 threads extracting individual snapshots. 
This process can be overriden and turned into sequential with --sequential command line switch.

RESTUI API used:

    controller/restui/snapshot/snapshotListDataWithFilterHandle (list of snapshots)
    controller/restui/snapshot/getFilteredRSDListData (list of segments)
    controller/restui/snapshot/getRequestSegmentById (segment detail)
    controller/restui/snapshot/getErrorsForRsd (segment error detail
    controller/restui/snapshot/getCallGraphRoot (segment call graph)

# Index Phase
## IndexControllerVersionAndApplications (50)
Converts version of Controller and list of all Application of all types into CSV format.

Runs always.

Runs sequentially on 1 thread.

## IndexControllerConfiguration (51)
Converts Controller-wide configuration, including Controller Settings and HTTP and Email Alert Templates into CSV format.

Runs only if Input\Configuration=true.

Runs sequentially on 1 thread.

## IndexControllerUsersGroupsRolesAndPermissions (52)
Converts users, groups, roles and permissions into CSV format.

Runs only if Input\UsersGroupsRolesPermissions=true.

Runs sequentially on 1 thread.

## IndexDashboards (53)
Converts Dashboards, including widgets and time series data into CSV format.

Runs only if Input\Dashboards=true.

Runs sequentially on 1 thread.

## IndexLicenses (54)
Converts License and their usage for the Controller into CSV format.

Runs only if Input\Licenses=true.

Runs sequentially on 1 thread.

## IndexControllerAuditEventsAndNotifications (55)
Converts Controller Audit Events and Notifications for the Controller into CSV format.

Runs only if Input\Events=true.

Runs sequentially on 1 thread.

## IndexApplicationEventsAndHealthRuleViolations (56)
Converts all Events and Health Rule Violations in each Application into CSV format.

Runs only if Input\Events=true.

Runs sequentially on 1 thread.

## IndexAPMEntities (60)
Converts lists of Entities for APM applications into CSV format.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="APM".

Runs sequentially on 1 thread.

## IndexSIMEntities (61)
Converts lists of Entities for SIM applications into CSV format.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="SIM".

Runs sequentially on 1 thread.

## IndexDBEntities (62)
Converts lists of Entities for DB collectors into CSV format.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="DB".

Runs sequentially on 1 thread.

## IndexWEBEntities (63)
Converts lists of Entities for WEB applications into CSV format.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="WEB".

Runs sequentially on 1 thread.

## IndexMOBILEEntities (64)
Converts lists of Entities for MOBILE applications into CSV format.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="MOBILE".

Runs sequentially on 1 thread.

## IndexBIQEntities (65)
Converts lists of Entities for BIQ applications into CSV format.

Runs only if Input\DetectedEntities=true.

Runs only for applications of Type="BIQ".

Runs sequentially on 1 thread.

## IndexApplicationHealthRulesAlertsPolicies (70)
Converts all Health Rules, Policies and Actions for each Application into CSV format.

Runs only if Input\Configuration=true.

Runs sequentially on 1 thread.

## IndexAPMConfiguration (71)
Converts Application configuration into CSV format.

Runs only if Input\Configuration=true.

Runs only for applications of Type="APM".

Runs sequentially on 1 thread.

## IndexDBConfiguration (72)
Converts Application configuration into CSV format.

Runs only if Input\Configuration=true.

Runs only for applications of Type="DB".

Runs sequentially on 1 thread.

## IndexWEBConfiguration (73)
Converts Application configuration into CSV format.

Runs only if Input\Configuration=true.

Runs only for applications of Type="WEB".

Runs sequentially on 1 thread.

## IndexMOBILEConfiguration (74)
Converts Application configuration into CSV format.

Runs only if Input\Configuration=true.

Runs only for applications of Type="MOBILE".

Runs sequentially on 1 thread.

## IndexBIQConfiguration (75)
Not implemented yet.

## IndexApplicationConfigurationDifferences (76)
Compares all APM Application configuration against reference application.

Runs only if Input\Configuration=true.

Runs only for applications of Type="APM".

Runs sequentially on 1 thread.

## IndexAPMMetrics (80)
Converts Metric data for all APM Entities into CSV format.

Runs only if Input\Metrics=true.

Runs only for applications of Type="APM".

Runs parallel with 1 thread per entity type, 8 threads total.

## IndexSIMMetrics (81)
Converts Metric data for all SIM Machines into CSV format.

Runs only if Input\Metrics=true.

Runs only for applications of Type="SIM".

Runs parallel with 2 threads.

## IndexDBMetrics (82)
Converts Metric data for all DB Collectors into CSV format.

Runs only if Input\Metrics=true.

Runs only for applications of Type="DB".

Runs sequential.

## IndexWEBMetrics (83)
Converts Metric data for all WEB Entities into CSV format.

Runs only if Input\Metrics=true.

Runs only for applications of Type="WEB".

Runs parallel with 1 thread per entity type, 5 threads total.

## IndexMOBILEMetrics (84)
Converts Metric data for all MOBILE Entities into CSV format.

Runs only if Input\Metrics=true.

Runs only for applications of Type="MOBILE".

Runs parallel with 1 thread per entity type, 2 threads total.

## IndexBIQMetrics (85)
Converts Metric data for all BIQ Entities into CSV format.

Runs only if Input\Metrics=true.

Runs only for applications of Type="BIQ".

Runs parallel with 1 thread per entity type, 2 threads total.

## IndexAPMMetricsList (86)
Converts list of metrics in APM application into CSV format.

Runs only if Input\MetricsList=true.

Runs only for applications of Type="APM".

Runs sequential.

## IndexAPMFlowmaps (88)
Converts Flowmap data for all APM Entities into CSV format.

Runs only if Input\Flowmaps=true.

Runs only for applications of Type="APM".

Runs parallel with 1 thread per entity type, 5 threads total.

## IndexAPMSnapshots (89)
Converts Snapshot data (Segments, Exits, Backends, Business Data Collectors, Errors, Service Endpoints, Method Calls) for all Snapshots into CSV format, enriching data along the way.

Runs only if Input\Snapshot=true.

Runs sequentially for each Business Transaction in Application.

Then either runs sequentially if number of Snapshots<100, or breaks list of Snapshots into chunks of 100 for parallel processing. 
This can be overridden with --sequential command line switch.

## IndexControllerHealthCheck (90)
Runs Health Check rules for Controller platform.

Runs only if Input\DetectedEntities=true, Input\Configuration=true and and Output\HealthCheck=true.

Runs sequentially on 1 thread.

## IndexAPMHealthCheck (91)
Runs Health Check rules for Controller platform.

Runs only if Input\DetectedEntities=true, Input\Metrics=true, Input\Configuration=true and Output\HealthCheck=true.

Runs sequentially on 1 thread.

# Report Phase

## ReportControllerAndApplicationConfiguration (100)
Creates [Configuration](Configuration-Report) report for all Applications and all settings.

Runs only if Input\Configuration=true and Output\Configuration=true.

Runs sequentially on 1 thread.

## ReportControllerUsersGroupsRolesAndPermissions (101)
Creates [Users and Permissions](Users-and-Permissions-Report) report for all Controllers.

Runs only if Input\UsersGroupsRolesPermissions=true and Output\UsersGroupsRolesPermissions=true.

Runs sequentially on 1 thread.

## ReportDashboards (102)
Creates [Dashboards](Dashboards-Report) report for all Controllers.

Runs only if Input\Dashboards=true and Output\Dashboards=true.

Runs sequentially on 1 thread.

## ReportLicenses (103)
Creates [Licenses](Licenses-Report) report for all Controllers.

Runs only if Input\Licenses=true and Output\Licenses=true.

Runs sequentially on 1 thread.

## ReportApplicationEventsAndHealthRuleViolations (104)
Creates [Events and Health Rule Violations](Events-and-Health-Rule-Violations-Report) report for all Controllers.

Runs only if Input\Events=true and Output\Events=true.

Runs sequentially on 1 thread.

## ReportAPMEntities (110)
Creates [Detected APM Entities](Detected-APM-Entities-Report) report for all Entities in each Application of Type="APM".

Runs only if Input\DetectedEntities=true and Output\DetectedEntities=true.

Runs sequentially on 1 thread.

## ReportSIMEntities (111)
Creates [Detected SIM Entities](Detected-SIM-Entities-Report) report for all Entities in each Application of Type="SIM".

Runs only if Input\DetectedEntities=true and Output\DetectedEntities=true.

Runs sequentially on 1 thread.

## ReportDBEntities (112)
Creates [Detected DB Entities](Detected-DB-Entities-Report) report for all Entities in each Application of Type="DB".

Runs only if Input\DetectedEntities=true and Output\DetectedEntities=true.

Runs sequentially on 1 thread.

## ReportWEBEntities (113)
Creates [Detected WEB Entities](Detected-WEB-Entities-Report) report for all Entities in each Application of Type="WEB".

Runs only if Input\DetectedEntities=true and Output\DetectedEntities=true.

Runs sequentially on 1 thread.

## ReportMOBILEEntities (114)
Creates [Detected MOBILE Entities](Detected-MOBILE-Entities-Report) report for all Entities in each Application of Type="MOBILE".

Runs only if Input\DetectedEntities=true and Output\DetectedEntities=true.

Runs sequentially on 1 thread.

## ReportBIQEntities (115)
Creates [Detected BIQ Entities](Detected-BIQ-Entities-Report) report for all Entities in each Application of Type="BIQ".

Runs only if Input\DetectedEntities=true and Output\DetectedEntities=true.

Runs sequentially on 1 thread.

## ReportAPMMetrics (120)
Creates [Entity Metrics](Entity-Metrics-Report) report with Calls Per Minute/Average Response Time/Errors Per Minute information for all time range and hourly breakdowns for all Entities in each APM Application.

Runs only if (Input\Metrics=true or Input\Flowmaps=true) and Output\EntityMetrics=true.

Runs sequentially on 1 thread.

## ReportAPMMetricGraphs (121)
Created [Entity Metric Graphs](Entity-Metric-Graphs-Report) Report with Calls Per Minute/Average Response Time/Errors Per Minute information as well as all other metric information for all time ranges and hourly breakdowns for all Entities in each APM Application, including metric detail and visual graphs.

Runs only if Input\Metrics=true and Output\EntityMetricGraphs=true

Runs parallel with 1 thread per entity type, 8 threads total.

## ReportAPMFlowmaps (122)
Creates [Entity Flowmaps](Entity-Flowmaps-Report) report for all Flowmaps in each Application of Type="APM".

Runs only if Input\Flowmaps=true and Output\Flowmaps=true.

Runs sequentially on 1 thread.

## ReportAPMMetricsList (125)
Creates [Registered APM Metrics](Registered-APM-Metrics-Report) report in each Application of Type="APM".

Runs only if Input\MetricsList=true and Output\MetricsList=true.

Runs parallel for all APM applications to the max degree of parallelism supported by your system.

## ReportAPMSnapshots (130)
Creates [Snapshots](Snapshots-Report) report for all APM Applications, including Snapshot, Segment, Exit Call, Service Endpoint, Business Data and Error data.

Runs only if Input\Snapshot=true and Output\Snapshot=true.

Runs sequentially on 1 thread.

## ReportAPMSnapshotsMethodCallLines (131)
Creates [Snapshot Method Calls](Snapshot-Method-Calls-Report) report for all Applications, including including Method Call and Method Call Frequency sheets

Runs only if Input\Snapshot=true and Output\Snapshot=true.

Runs sequentially on 1 thread.

## ReportAPMFlameGraphs (132)
Creates [Flame Graph and Chart](Flame-Graph-Report) Report for all APM Application, Tiers, Nodes, Business Transactions.

Runs only if Input\Snapshots=true and Output\FlameGraphs=true

Runs parallel with 1 thread per entity type, 5 threads total.

## ReportAPMEntityDetails (135)
Creates [Entity Details](Entity-Details-Report) Report for each Entity in each APM Application.

Runs only if (Input\Flowmaps=true or Input\Metrics=true or Input\Snapshots or Input\Events=true) and Output\EntityDetails=true.

Runs parallel with 1 thread per entity type, 7 threads total.

## ReportHealthCheck (140)
Creates [Health Check](Health-Check-Report) Report.

Runs only if Output\HealthCheck=true.

Runs sequentially on 1 thread.

## ReportAPMApplicationSummary (141)
Creates [Application Summary](APM-Application-Summary-Report) Report.

Runs only if Output\ApplicationSummary=true.

Runs sequentially on 1 thread.

## ReportAPMEntityDashboardScreenshots (150)
Creates [Entity Dashboards](APM-Entity-Dashboards-Report) Report.

Runs only if Input\EntityDashboards=true and Output\EntityDashboards=true

Runs sequentially on 1 thread.

## ReportAPMIndividualSnapshots (160)
Creates [Individual Snapshot](Individual-Snapshot-Report) Report.

Runs sequentially on 1 thread.

# End Phase
## Done (500)
This is the final status if no errors occur.

## Error (-1)
This is the final status if errors occur.