# Phases
AppDynamics DEXTER has 4 phases:

Phase | Purpose
-- | -- 
[Validation](#input-validation-phase) | Validate input, request and folder list of Applications
[Extraction](#extraction-phase) | Data is retrieved from Controller(s) and Application(s)
[Index](#index-phase) | Data is converted into data warehouse format (mostly CSV files)
[Report](#report-phase) | Excel, Flame Graph and other reports are generated

The phases run sequentially. The phases are broken out into multiple steps, also ran in certain sequence. Some steps run multiple threads in parallel to speed things up.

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

Runs always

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

REST API used:

controller/rest/configuration
controller/ConfigObjectImportExportServlet?applicationId={0}

## ExtractApplicationAndEntityMetrics (3)
Extracts metrics for each Entity in each of the time ranges, with rollup true and false for each of the time ranges

Runs only if Input\Metrics=true

REST API used:

controller/rest/applications/{0}/metric-data

## ExtractApplicationAndEntityFlowmaps (4)
Extracts Flowmaps for each Entity in each of the time ranges

Runs only if Input\Flowmaps=true

RESTUI API used:

controller/restui/applicationFlowMapUiService/application/{0}
controller/restui/componentFlowMapUiService/component/{0}
controller/restui/nodeFlowMapUiService/node/{0}
controller/restui/btFlowMapUiService/businessTransaction/{0}
controller/restui/backendFlowMapUiService/backend/{0}

## ExtractEventsAndHealthRuleViolations (5)
Extracts all Events and Health Rule Violations in each Application in each of the time ranges

Runs only if Input\Events=true

These subsets of events are supported:
[EVENT_TYPES](../blob/master/ProcessingSteps/JobStepBase.cs)

REST API used:

controller/rest/applications/{0}/problems/healthrule-violations
controller/rest/applications/{0}/events


## ExtractSnapshots (6)


# Index Phase
## IndexControllersApplicationsAndEntities (11)
## IndexControllerAndApplicationConfiguration (12)
## IndexApplicationAndEntityMetrics (13)
## IndexApplicationAndEntityFlowmaps (14)
## IndexEventsAndHealthRuleViolations (15)
## IndexSnapshots (16)


# Report Phase
## ReportControlerApplicationsAndEntities (21)
## ReportControllerAndApplicationConfiguration (22)
## ReportApplicationAndEntityMetrics (23)
## ReportApplicationAndEntityMetricGraphs (24)
## ReportEventsAndHealthRuleViolations (25)
## ReportSnapshots (26)
## ReportSnapshotsMethodCallLines (27)
## ReportIndividualApplicationAndEntityDetails (28)
## ReportFlameGraphs (29)

# End
##Done (30)
This is the final status if no errors occur

## Error (100)
This is the final status if errors occur



