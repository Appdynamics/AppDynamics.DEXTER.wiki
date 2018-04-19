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
Target parameter is a JSON array containing custom object pointing at Controller. Here is an example pointing at 2 Controllers:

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
### Controller
Name | Value
-- | --
Name | Controller
Data Type | String
Purpose | URL of the controller
Example | https://yourcontroller.saas.appdynamics.com/<br/>Carefully observe HTTP or HTTPS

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
Example | If NameRegex is "true", interpreted as Regular Expression.<br/>If NameRegex is "false", interpreted as text.<br/><br/>`MyAwesomeProduction` == Matches just that Application<br/><br/>`ECommerce|Movie.*` == Matches ECommerce, ECommerce-Fulfillment and Movie Tickets Online Applications<br/><br/>`SOMETHING-NAM-S(G|B)69*|SOMETHING-NAM-SW` == Matches SOMETHING-NAM-SW, SOMETHING-NAM-SB690 and SOMETHING-NAM-SG690 Applications<br/><br/>.* or * == Matches all applications in Controller


Parameter | Data Type | Purpose | Notes
 | String | Application or Applications to query in the Controller
 | 
`MyAwesomeProduction` == Matches just that Application
`ECommerce|Movie.*` == Matches ECommerce, ECommerce-Fulfillment and Movie Tickets Online Applications
CRMLIVE-NAM-S(G|B)69*|CRMLIVE-NAM-SW == Matches CRMLIVE-NAM-SW, CRMLIVE-NAM-SB690 and CRMLIVE-NAM-SG690 Applications
.* == Matches all applications in Controller
NameRegex | Boolean | Specifies whether Application is interpreted as Regular Expression or not. | True




## Input Section
DEXTER to extract and report on the logical model, configuration rules, performance metrics, dependency data, events, and snapshots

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

## Output Section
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

