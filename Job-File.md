# Job File Location

To give DEXTER instructions on what to report, you create a job parameter file in simple JSON format. 

DEXTER comes with [DefaultJob.json](../blob/master/DefaultJob.json) job file in the folder with the binaries. Make a copy and edit that to produce job file suitable for your needs.

Here are some [Job File Examples](Job-File-Examples).

You can also use visual creator tool called [DEXTER-UI](https://appdynamics.github.io/dexter-ui) to create job files.

# Job File Sections
AppDynamics DEXTER job input file contains 3 sections:

Section | Purpose
-- | --
[Target](#target-section) | What Controller(s) and Applications(s) to query
[Input](#input-section) | What to get, including time range and what to select, and what to convert to data warehouse CSVs
[Output](#output-section) | What reports to produce using input data

## Target Section
Target parameter is a JSON array of custom JSON object pointing at Controller and specifying which Applications to process. 

Here is an example pointing at 2 Controllers to extract all APM Applications:

```JSON
    "Target": [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": ".*",
            "NameRegex": true,
            "Type": "APM"
        },
        {
            "Controller": "http://demo2.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": ".*",
            "NameRegex": true,
            "Type": "APM"
        }
    ]
```

Here is an example extracting only SIM Application information:

```JSON
    "Target": [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "DOES NOT MATTER",
            "NameRegex": false,
            "Type": "SIM"
        }
    ]
```

Here is an example extracting only DB Collector for "MyDatabaseCollector" collector:

```JSON
    "Target": [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "MyDatabaseCollector",
            "NameRegex": false,
            "Type": "DB"
        }
    ]
```

### Controller (String) 
URL of the controller

https://yourcontroller.saas.appdynamics.com/

### UserName (String)
Username of the user to use to connect to Controller in `<username>@<tenant>` format. Only AppDynamics authentication is supported, no LDAP or SAML.

appdexter@customer1 for user named appdexter and for single-tenant on-premises Controller

appddexter@saastenant for user named appdexter in SaaS Controller

### UserPassword (String)
Password of the user to connect to Controller

Leave blank to be prompted for password when extraction begins

### Application (String)
Application or Applications to query in the Controller

If NameRegex is "true", interpreted as Regular Expression

If NameRegex is "false", interpreted as text.

MyAwesomeProduction == Matches just that Application

ECommerce&#124;Movie.* == Matches ECommerce, ECommerce-Fulfillment and Movie Tickets Online Applications

SOMETHING-NAM-S(G&#124;B)69*&#124;SOMETHING-NAM-SW == Matches SOMETHING-NAM-SW, SOMETHING-NAM-SB690 and SOMETHING-NAM-SG690 Applications<br/><br/>.* or * == Matches all applications in Controller

### NameRegex (Boolean)
Specifies whether Application is interpreted as Regular Expression or not

### Type (String)
Specifies type of Application. Can be "APM", "SIM", "WEB" or "DB"

If empty, "APM" is assumed.

If type is "SIM", value in ApplicationName and NameRegex are ignored.

## Input Section
Input section is a JSON object specifying what to extract (logical model, Configuration rules, Metrics, Events, Snapshots, Flame Graphs) and what time range to operate on. Here is an example that specifies 2 hour time range and extracts everything:

```JSON
    "Input": {
        "TimeRange": {
            "From": "2018-01-31T19:00:00",
            "To": "2018-01-31T21:00:00"
        },
        "Metrics": true,
        "MetricsSelectionCriteria": [ "TransactionApplication", "TransactionTier", "TransactionNode", "TransactionBackend", "TransactionBT", "TransactionSEP", "TransactionError", "TransactionIP", "AgentStats", "OSHardware", "CLRStats", "IISStats", "JVMStats", "BusinessTransactionPercentiles" ],
        "Flowmaps": true,
        "Configuration": true,
        "ConfigurationComparisonReferenceCriteria": {
            "Controller": "https://reference.controller",
            "Application": "ReferenceApp"
        },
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
        },
        "UsersGroupsRolesPermissions": true
    },
```

### TimeRange\From and TimeRange\To (DateTime) 
Specifies beginning and end of the time range to retrieve data from.

The value must conform to any standard .NET DateTime string https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings

Both local or GMT times are supported:

2017-09-19T07:00:00 == September 19, 7:00 AM local time

2017-09-19T14:00:00Z == September 19, 14:00 PM GMT (same as 7am Pacific)

### Flowmaps (Boolean)
Specifies whether to extract and index flow maps for Entities (Application, Tier, Node, Business Transaction and Backend) 

### Metrics (Boolean)
Specified whether to extract and index summary and detail metrics for all Entities, which are used in Entity Metrics, Entity Metric Graphs and Entity Details report

Used in conjunction with MetricsSelectionCriteria

### MetricsSelectionCriteria (Array of Strings)
Selects which sets of metrics export. 

Empty [] array means no metrics will be extracted

Metric sets are defined in EntityMetricsExtractMapping.csv, column "MetricSet". See [Metric Sets](Metric-Sets) for details on how to add your own metrics and customize graphs

### Snaphots (Boolean)
Specifies whether to retrieve Snapshots all Business Transactions

Used in conjunction with SnapshotSelectionCriteria

### SnapshotSelectionCriteria\Tiers (Array of Strings)
Filters Snapshots to be extracted to only ones originating from these Tiers

Regular expressions are supported

[] Empty array means all Tiers will be matched

["ECommerce"] - specifies that ECommerce Tier will match

["ECommerce.*"] - specifies that any Tiers that match specified Regex will match, such as ECommerce and ECommerce-Inventory

["Web", "App", "Middle.*"] – array of settings mixing exact match and Regex match, such as Web, App and Middleware

### SnapshotSelectionCriteria\TierType\[Setting] (Boolean)
Contains settings for filtering by Tier Type. Each of the settings specifies the type of Tier which will be included. 

If "All" is set to "true",  all the other settings are ignored. If "All" is set to "false", other settings for specific Tier Types are checked.

Values:
* All
* APP_AGENT
* DOT_NET_APP_AGENT
* NATIVE_APP_AGENT
* NATIVE_DYNAMIC
* NATIVE_SDK
* NATIVE_WEB_SERVER
* NODEJS_APP_AGENT
* PHP_APP_AGENT
* PYTHON_APP_AGENT
* RUBY_APP_AGENT

### SnapshotSelectionCriteria\BusinessTransactions (Array of Strings)
Filters Snapshots to be extracted to only ones originating from these Business Transactions
Regular expressions are supported

[] Empty array means all Business Transactions will be matched

["Web-Main"] -  specifies that only "Web-Main" Business Transaction will match

["Web-.*"] – specified that any Business Transactions that match specified Regex will match

["Web.*", "SomeService", "XYX.*"] – array of settings mixing exact match and Regex match

### SnapshotSelectionCriteria\BusinessTransactionType\[Setting] (Boolean)
Contains settings for filtering by Business Transaction Type. Each of the settings specifies the type of Business Transaction which will be included. 

If "All" is set to "true",  all the other settings are ignored. If "All" is set to "false", other settings for specific Tier Types are checked.

Values:
* All
* SERVLET
* HTTP
* WEB_SERVICE
* POJO
* JMS
* EJB
* SPRING_BEAN 
* STRUTS_ACTION
* ASP_DOTNET 
* ASP_DOTNET_WEB_SERVICE 
* DOTNET_REMOTING 
* WCF 
* DOTNET_JMS 
* POCO
* PHP_WEB
* PHP_MVC
* PHP_DRUPAL
* PHP_WORDPRESS
* PHP_CLI
* PHP_WEB_SERVICE
* NODEJS_WEB
* NATIVE
* WEB
* PYTHON_WEB
* RUBY_WEB
* RUBY_RAILS
* BINARY_REMOTING

### SnapshotSelectionCriteria\UserExperience\[Setting] (Boolean)
Contains settings for filtering by User Experience

Values:
* Normal
* Slow
* VerySlow
* Stall
* Error

### SnapshotSelectionCriteria\SnapshotType\[Setting] (Boolean)
Contains settings for filtering by Snapshot Type

Values:
* Full
* Partial
* None

### Configuration (Boolean)
Specifies whether to extract and index configuration (BT rules, Backend rules, Data Collectors)

### ConfigurationComparisonReferenceCriteria\Controller and ConfigurationComparisonReferenceCriteria\Application (String)
Specifies which Application to use as reference during configuration comparison.

If Controller is "https://reference.controller" and Application is "ReferenceApp", then configuration comparison is performed against a blank template application (TemplateApplicationConfiguration.xml)

### Events (Boolean)
Specifies whether to extract and index Events and Health Rule Violations for APM Applications, Controller Notifications and Controller Audit Events

### UsersGroupsRolesPermissions (Boolean)
Specifies whether to extract and index Users, Groups, Roles and Permissions

## Output Section
Output section is a JSON object specifying what reports to render (logical model, Configuration rules, Metrics, Events, Snapshots, Flame Graphs).

```JSON
    "Output": {
        "DetectedEntities": true,
        "EntityMetrics": true,
        "EntityMetricGraphs": true,
        "EntityDetails": true,
        "Events": true,
        "Configuration": true,
        "Snapshots": true,
        "FlameGraphs": true,
        "UsersGroupsRolesPermissions": true
    }
```

### DetectedEntities (Boolean)
Specifies whether to render [Detected Entities](Detected-Entities-Report) report for APM applications, [Detected SIM Entities](Detected-SIM-Entities-Report) report for SIM applications and [Detected DB Entities](Detected-DB-Entities-Report) report for DB Collectors

### EntityMetrics (Boolean)
Specifies whether to render [Entity Metrics](Entity-Metrics-Report) report

### EntityMetricGraphs (Boolean)
Specifies whether to render [Entity Metrics Graphs](Entity-Metric-Graphs-Report) report

### EntityDetails (Boolean)
Specifies whether to render [Entity Details](Entity-Details-Report) report for Entities that have some metric activity

### Events (Boolean)
Specifies whether to render [Events](Events-and-Health-Rule-Violations-Report) report

### Configuration (Boolean)
Specifies whether to render [Configuration](Configuration-Report) report

### Snapshots (Boolean)
Specifies whether to render [Snapshots](Snapshots-Report) and [Snapshots Method Calls](Snapshot-Method-Calls-Report) reports

### FlameGraphs (Boolean)
Specifies whether to render [Flame Graphs and Flame Charts](Flame-Graph-Report) reports for Applications, Tiers, Nodes, Business Transactions and All individual Snapshots 

### UsersGroupsRolesPermissions (Boolean)
Specifies whether to render [Users and Permissions](Users-and-Permissions-Report) reports for Users, Groups, Roles and Permissions
