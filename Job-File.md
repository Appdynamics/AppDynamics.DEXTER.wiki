# Job File Location

To give DEXTER instructions on what to report, you create a job parameter file in simple JSON format. 

DEXTER comes with [DefaultJob.json](../blob/master/DefaultJob.json). Make a copy and edit that to produce job file suitable for your needs.

# Job File Sections
AppDynamics DEXTER job input file contains 3 sections:

Section | Purpose
-- | --
Target | What Controller(s) and Applications(s) to query
Input | What to get, including time range and what to select, and what to convert to data warehouse CSVs
Output | What reports to produce using input data

## Target Section
Target parameter is a JSON array of custom JSON object pointing at Controller and specifying which Applications to process. Here is an example pointing at 2 Controllers:

```JSON
    "Target": [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": ".*",
            "NameRegex": true
        },
        {
            "Controller": "http://demo2.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": ".*",
            "NameRegex": true
        }
    ]
```
### Controller (String) 
URL of the controller
Carefully observe HTTP or HTTPS

Example:
https://yourcontroller.saas.appdynamics.com/

Name | Value
-- | --
Name | Controller
Data Type | String
Purpose | URL of the controller
Example | https://yourcontroller.saas.appdynamics.com/<br/>

### UserName
Name | Value
-- | --
Name | UserName
Data Type | String
Purpose | Username of the user to use to connect to Controller in <username>@<tenant> format
Example | appdexter@customer1 for user named appdexter and for single-tenant on-premises Controller<br/><br/>appddexter@saastenant for user named appdexter in SaaS Controller

### UserPassword
Name | Value
-- | --
Name | UserPassword
Data Type | String
Purpose | Password of the user to connect to Controller
Example | Leave blank to be prompted for password when extraction begins

### Application
Name | Value
-- | --
Name | Application
Data Type | String
Purpose | Application or Applications to query in the Controller
Example | If NameRegex is "true", interpreted as Regular Expression.<br/>If NameRegex is "false", interpreted as text.<br/><br/>MyAwesomeProduction == Matches just that Application<br/><br/>ECommerce&#124;Movie.* == Matches ECommerce, ECommerce-Fulfillment and Movie Tickets Online Applications<br/><br/>SOMETHING-NAM-S(G&#124;B)69*&#124;SOMETHING-NAM-SW == Matches SOMETHING-NAM-SW, SOMETHING-NAM-SB690 and SOMETHING-NAM-SG690 Applications<br/><br/>.* or * == Matches all applications in Controller

### NameRegex
Name | Value
-- | --
Name | NameRegex
Data Type | Boolean
Purpose | Specifies whether Application is interpreted as Regular Expression or not
Example | true

## Input Section
Input section is a JSON object specifying what to extract (logical model, Configuration rules, Metrics, Events, Snapshots, Flame Graphs) and what time range to operate on. Here is an example that specifies 2 hour time range and extracts everything:

```JSON
    "Input": {
        "TimeRange": {
            "From": "2018-01-31T19:00:00",
            "To": "2018-01-31T21:00:00"
        },
        "Metrics": true,
        "MetricsSelectionCriteria": ["Transaction", "AgentStats", "OSHardware", "CLRStats", "IISStats", "JVMStats", "BusinessTransactionPercentiles"],
        "Flowmaps": true,
        "Configuration": true,
        "Events": true,
        "Snapshots": true,
        "SnapshotSelectionCriteria": {
            "Tiers": [],
            "TierType": {
                "All": true, 
                "APP_AGENT": false, "DOT_NET_APP_AGENT": false, "NATIVE_APP_AGENT": false, "NATIVE_DYNAMIC": false, "NATIVE_SDK": false,
                "NATIVE_WEB_SERVER": false, "NODEJS_APP_AGENT": false, "PHP_APP_AGENT": false, "PYTHON_APP_AGENT": false, "RUBY_APP_AGENT": false
            },
            "BusinessTransactions": [],
            "BusinessTransactionType": {
                "All": true,
                "SERVLET": false, "HTTP": false, "WEB_SERVICE": false, "POJO": false, "JMS": false, "EJB": false, "SPRING_BEAN": false, "STRUTS_ACTION": false, "ASP_DOTNET": false, "ASP_DOTNET_WEB_SERVICE": false, "DOTNET_REMOTING": false, "WCF": false, "DOTNET_JMS": false, "POCO": false,
                "PHP_WEB": false, "PHP_MVC": false, "PHP_DRUPAL": false, "PHP_WORDPRESS": false, "PHP_CLI": false, "PHP_WEB_SERVICE": false, "NODEJS_WEB": false, "NATIVE": false, "WEB": false, "PYTHON_WEB": false, "RUBY_WEB": false, "RUBY_RAILS": false, "BINARY_REMOTING": false
            },
            "UserExperience": {
                "Normal": true, 
                "Slow": true, 
                "VerySlow": true, 
                "Stall": true, 
                "Error": true},
            "SnapshotType": { 
                "Full": true, 
                "Partial": true, 
                "None": true
            }
        }
    },
```
### TimeRange
Name | Value
-- | --
Name | TimeRange
Data Type | Object
Purpose | Contains the time range
Example | 

### TimeRange\From
Name | Value
-- | --
Name | From
Data Type | DateTime
Purpose | Specifies beginning of the time range to retrieve data from.
Example | The value must conform to any standard .NET DateTime string<br/>
<br/>https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings
<br/>Both local or GMT times are supported
<br/>2017-09-19T07:00:00 == September 19, 7:00 AM local time
2017-09-19T14:00:00Z == == September 19, 14:00 PM GMT (same as 7am Pacific)


## Output Section
Output section is a JSON object specifying what reports to render (logical model, Configuration rules, Metrics, Events, Snapshots, Flame Graphs) and what time range to operate on. Here is an example that specifies 2 hour time range and extracts everything:

DEXTER to extract and report on the logical model, configuration rules, performance metrics, dependency data, events, and snapshots

```JSON
    "Output": {
        "DetectedEntities": true,
        "EntityMetrics": true,
        "EntityMetricGraphs": true,
        "EntityDetails": true,
        "Events": true,
        "Configuration": true,
        "Snapshots": true,
        "FlameGraphs": true
    },
}
```