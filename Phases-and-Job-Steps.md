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
* controller/rest/applications

# Extract Phase
## ExtractControllerApplicationsAndEntities (1)

## ExtractControllerAndApplicationConfiguration (2)
## ExtractApplicationAndEntityMetrics (3)
## ExtractApplicationAndEntityFlowmaps (4)
## ExtractEventsAndHealthRuleViolations (5)
## ExtractSnapshots (6)


# Index Phase
blah

# Report Phase
blah