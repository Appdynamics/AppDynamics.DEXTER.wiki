# List Of Examples
Reference | Explanation
-- | -- 
[Example 1 - Single Application](#example-1---single-application) | Simplest example with one APM Application
[Example 2 - Multiple Applications, Single Controller](#example-2---multiple-applications-single-controller) | Two APM Applications
[Example 3 - Multiple Applications, Regex, Single Controller](#example-3---multiple-applications-regex-single-controller) | All APM Applications with regex
[Example 4 - Multiple Application, Multiple Controllers](#example-4---multiple-application-multiple-controllers) | All APM Applications with regex, multiple Controllers
[Example 5 - Filtering Which Snapshots to Get](#example-5---filtering-which-snapshots-to-get) | Shows how to use SnapshotSelectionCriteria
[Example 6 - All Application Types](#example-6---all-application-types) | All Application types
[Example 7 - Comparing 2 APM Applications](#example-7---comparing-2-apm-and-2-web-applications) | Comparing 2 APM Application Configurations
[Example 8 - Getting License Information and Agent License Usage Usage](#example-8---getting-license-information-and-agent-license-usage-usage) | Getting License Information and Agent License Usage Usage
[Example 9 - Minimum Necessary for Health Check](#example-9---minimum-necessary-for-health-check) | Performing Health Check

# Example 1 - Single Application
ECommerce APM Application from demo1 Controller, taking every type of data for 1 hour starting at beginning of past hour and building every kind of report:

```JSON
{
    "Target":
    [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce",
            "NameRegex": false,
            "Type": "APM"
        }
    ],
    "Input": {
        "TimeFrame": {
            "MarkDate": "TODAY",
            "MarkTime": "PREVIOUS_HOUR",
            "Duration": "1:00:00"
        },
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "EventsSelectionCriteria": [ "All" ],
        "Configuration": true,
        "ConfigurationComparisonReferenceAPM": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceWEB": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceMOBILE": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceDB": { "Controller": "", "Application": "" },
        "DetectedEntities": true,
        "Metrics": true,
        "MetricsSelectionCriteria": {
            "MetricSets": [ "TransactionApplication", "TransactionTier", "TransactionNode", "TransactionBackend", "TransactionBT", "TransactionSEP", "TransactionError", "TransactionIP", "AgentStats", "OSHardware", "CLRStats", "IISStats", "IISReqCounts", "IISReqPerf", "JVMStats", "JMXDBConnStats", "JMXWebContainerStats", "BusinessTransactionPercentiles", 
            "BIQMetric", "BIQBizJourney",
            "DBKPI", "DBServerStats", "DBIO", "DBEngineStats",
            "WEBTransactionApplication", "WEBTransactionPage", "WEBTransactionAJAX", "WEBTransactionVirtualPage",
            "MOBILETransactionApplication", "MOBILETransactionNetworkRequest",
            "SIMHardware" ],
            "IncludeHourAndMinuteDetail": true
        },
        "MetricsList": true,
        "Flowmaps": true,
        "EntityDashboards": true,
        "EntityDashboardSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "Nodes": [],
            "NodeTypes": [ "All" ],
            "Backends": [],
            "BackendTypes": [ "All" ]
        },
        "Snapshots": true,
        "SnapshotSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "RequestIDs": [],
            "UserExperience": {
                "Normal": true,
                "Slow": true,
                "VerySlow": true,
                "Stall": true,
                "Error": true
            },
            "SnapshotType": {
                "Full": true,
                "Partial": true,
                "None": true
            }
        }
    },
    "Output": {
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "Configuration": true,
        "DetectedEntities": true,
        "EntityMetrics": true,
        "EntityMetricGraphs": true,
        "MetricsList": true,
        "Flowmaps": true,
        "EntityDashboards": true,
        "EntityDetails": true,
        "Snapshots": true,
        "IndividualSnapshots": false,
        "FlameGraphs": true,
        "ApplicationSummary": true
    }
}
```

# Example 2 - Multiple Applications, Single Controller
ECommerce and ECommerce-Fulfillment APM Applications from demo1 Controller, taking every type of data out and building every kind of report:

```JSON
{
    "Target":
    [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce",
            "NameRegex": false,
            "Type": "APM"
        },
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce-Fulfillment",
            "NameRegex": false,
            "Type": "APM"
        }
    ],
    "Input": {
        "TimeFrame": {
            "MarkDate": "TODAY",
            "MarkTime": "PREVIOUS_HOUR",
            "Duration": "1:00:00"
        },
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "EventsSelectionCriteria": [ "All" ],
        "Configuration": true,
        "ConfigurationComparisonReferenceAPM": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceWEB": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceMOBILE": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceDB": { "Controller": "", "Application": "" },
        "DetectedEntities": true,
        "Metrics": true,
        "MetricsSelectionCriteria": {
            "MetricSets": [ "TransactionApplication", "TransactionTier", "TransactionNode", "TransactionBackend", "TransactionBT", "TransactionSEP", "TransactionError", "TransactionIP", "AgentStats", "OSHardware", "CLRStats", "IISStats", "IISReqCounts", "IISReqPerf", "JVMStats", "JMXDBConnStats", "JMXWebContainerStats", "BusinessTransactionPercentiles", 
            "BIQMetric", "BIQBizJourney",
            "DBKPI", "DBServerStats", "DBIO", "DBEngineStats",
            "WEBTransactionApplication", "WEBTransactionPage", "WEBTransactionAJAX", "WEBTransactionVirtualPage",
            "MOBILETransactionApplication", "MOBILETransactionNetworkRequest",
            "SIMHardware" ],
            "IncludeHourAndMinuteDetail": true
        },
        "MetricsList": true,
        "Flowmaps": true,
        "EntityDashboards": true,
        "EntityDashboardSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "Nodes": [],
            "NodeTypes": [ "All" ],
            "Backends": [],
            "BackendTypes": [ "All" ]
        },
        "Snapshots": true,
        "SnapshotSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "RequestIDs": [],
            "UserExperience": {
                "Normal": true,
                "Slow": true,
                "VerySlow": true,
                "Stall": true,
                "Error": true
            },
            "SnapshotType": {
                "Full": true,
                "Partial": true,
                "None": true
            }
        }
    },
    "Output": {
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "Configuration": true,
        "DetectedEntities": true,
        "EntityMetrics": true,
        "EntityMetricGraphs": true,
        "MetricsList": true,
        "Flowmaps": true,
        "EntityDashboards": true,
        "EntityDetails": true,
        "Snapshots": true,
        "IndividualSnapshots": false,
        "FlameGraphs": true,
        "ApplicationSummary": true
    }
}
```

# Example 3 - Multiple Applications, Regex, Single Controller
All APM Applications from demo1 Controller, taking every type of data out and building every kind of report:

```JSON
{
    "Target":
    [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": ".*",
            "NameRegex": true,
            "Type": "APM"
        }
    ],
    "Input": {
        "TimeFrame": {
            "MarkDate": "TODAY",
            "MarkTime": "PREVIOUS_HOUR",
            "Duration": "1:00:00"
        },
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "EventsSelectionCriteria": [ "All" ],
        "Configuration": true,
        "ConfigurationComparisonReferenceAPM": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceWEB": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceMOBILE": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceDB": { "Controller": "", "Application": "" },
        "DetectedEntities": true,
        "Metrics": true,
        "MetricsSelectionCriteria": {
            "MetricSets": [ "TransactionApplication", "TransactionTier", "TransactionNode", "TransactionBackend", "TransactionBT", "TransactionSEP", "TransactionError", "TransactionIP", "AgentStats", "OSHardware", "CLRStats", "IISStats", "IISReqCounts", "IISReqPerf", "JVMStats", "JMXDBConnStats", "JMXWebContainerStats", "BusinessTransactionPercentiles", 
            "BIQMetric", "BIQBizJourney",
            "DBKPI", "DBServerStats", "DBIO", "DBEngineStats",
            "WEBTransactionApplication", "WEBTransactionPage", "WEBTransactionAJAX", "WEBTransactionVirtualPage",
            "MOBILETransactionApplication", "MOBILETransactionNetworkRequest",
            "SIMHardware" ],
            "IncludeHourAndMinuteDetail": true
        },
        "MetricsList": true,
        "Flowmaps": true,
        "EntityDashboards": true,
        "EntityDashboardSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "Nodes": [],
            "NodeTypes": [ "All" ],
            "Backends": [],
            "BackendTypes": [ "All" ]
        },
        "Snapshots": true,
        "SnapshotSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "RequestIDs": [],
            "UserExperience": {
                "Normal": true,
                "Slow": true,
                "VerySlow": true,
                "Stall": true,
                "Error": true
            },
            "SnapshotType": {
                "Full": true,
                "Partial": true,
                "None": true
            }
        }
    },
    "Output": {
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "Configuration": true,
        "DetectedEntities": true,
        "EntityMetrics": true,
        "EntityMetricGraphs": true,
        "MetricsList": true,
        "Flowmaps": true,
        "EntityDashboards": true,
        "EntityDetails": true,
        "Snapshots": true,
        "IndividualSnapshots": false,
        "FlameGraphs": true,
        "ApplicationSummary": true
    }
}
```

# Example 4 - Multiple Application, Multiple Controllers
All Applications from demo1 and demo2 Controllers, taking every type of data out and building every kind of report:

```JSON
{
    "Target":
    [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "*",
            "NameRegex": true,
            "Type": "APM"
        },
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": ".*",
            "NameRegex": true,
            "Type": "APM"
        }
    ],
    "Input": {
        "TimeFrame": {
            "MarkDate": "TODAY",
            "MarkTime": "PREVIOUS_HOUR",
            "Duration": "1:00:00"
        },
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "EventsSelectionCriteria": [ "All" ],
        "Configuration": true,
        "ConfigurationComparisonReferenceAPM": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceWEB": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceMOBILE": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceDB": { "Controller": "", "Application": "" },
        "DetectedEntities": true,
        "Metrics": true,
        "MetricsSelectionCriteria": {
            "MetricSets": [ "TransactionApplication", "TransactionTier", "TransactionNode", "TransactionBackend", "TransactionBT", "TransactionSEP", "TransactionError", "TransactionIP", "AgentStats", "OSHardware", "CLRStats", "IISStats", "IISReqCounts", "IISReqPerf", "JVMStats", "JMXDBConnStats", "JMXWebContainerStats", "BusinessTransactionPercentiles", 
            "BIQMetric", "BIQBizJourney",
            "DBKPI", "DBServerStats", "DBIO", "DBEngineStats",
            "WEBTransactionApplication", "WEBTransactionPage", "WEBTransactionAJAX", "WEBTransactionVirtualPage",
            "MOBILETransactionApplication", "MOBILETransactionNetworkRequest",
            "SIMHardware" ],
            "IncludeHourAndMinuteDetail": true
        },
        "MetricsList": true,
        "Flowmaps": true,
        "EntityDashboards": true,
        "EntityDashboardSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "Nodes": [],
            "NodeTypes": [ "All" ],
            "Backends": [],
            "BackendTypes": [ "All" ]
        },
        "Snapshots": true,
        "SnapshotSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "RequestIDs": [],
            "UserExperience": {
                "Normal": true,
                "Slow": true,
                "VerySlow": true,
                "Stall": true,
                "Error": true
            },
            "SnapshotType": {
                "Full": true,
                "Partial": true,
                "None": true
            }
        }
    },
    "Output": {
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "Configuration": true,
        "DetectedEntities": true,
        "EntityMetrics": true,
        "EntityMetricGraphs": true,
        "MetricsList": true,
        "Flowmaps": true,
        "EntityDashboards": true,
        "EntityDetails": true,
        "Snapshots": true,
        "IndividualSnapshots": false,
        "FlameGraphs": true,
        "ApplicationSummary": true
    }
}
```

# Example 5 - Filtering Which Snapshots to Get
Use the following example to retrieve only Snapshots that match the following criteria, and build Entities, Snapshots, Call Graphs, Flame Graphs and Entity Details reports.

* Come from "Web" tier
* Comes from .NET Agent tier type
* Comes from "/api/data", "Login-AuthenticationEngine", "Web-List-.*", "Async-Svc.SendEmailActivityService" Business Transactions, including regular expression matches
* Comes from ASP.NET and WCF Business Transaction types
* Are any user experience except Normal
* Are only Full call graphs

```JSON
{
    "Target":
    [
        {
            "Controller": "https://account.saas.appdynamics.com",
            "UserName": "username@account",
            "UserPassword": "",
            "Application": "ABCDEFG",
            "NameRegex": false,
            "Type": "APM"
        }
    ],
    "Input": {
        "TimeFrame": {
            "MarkDate": "TODAY",
            "MarkTime": "PREVIOUS_HOUR",
            "Duration": "1:00:00"
        },
        "DetectedEntities": true,
        "Snapshots": true,
        "SnapshotSelectionCriteria": {
            "Tiers" : [ "Web" ],
            "TierTypes": [ "DOT_NET_APP_AGENT" ],
            "BusinessTransactions" : [ 
                 "/api/data", 
                 "Login-AuthenticationEngine", 
                 "Web-List-.*", 
                 "Async-Svc.SendEmailActivityService" ],
            "BusinessTransactionTypes": [ "ASP_DOTNET", "WCF" ],
            "RequestIDs": [],
            "UserExperience": {
                "Normal": false,
                "Slow": true,
                "VerySlow": true,
                "Stall": true,
                "Error": true
            },
            "SnapshotType": {
                "Full": true,
                "Partial": false,
                "None": false
            }
        }
    },
    "Output": {
        "DetectedEntities": true,
        "EntityDetails": true,
        "Snapshots": true,
        "FlameGraphs": true
    }
}
```

# Example 6 - All Application Types
Extracting all Application Types, not just APM:

```JSON
{
"Target":
    [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "*",
            "NameRegex": true,
            "Type": "APM"
        },
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": ".*",
            "NameRegex": true,
            "Type": "WEB"
        },
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": ".*",
            "NameRegex": true,
            "Type": "MOBILE"
        },
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "The name of BIQ Application does not matter - there is only one in every Controller",
            "NameRegex": false,
            "Type": "BIQ"
        },
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "The name of SIM Application does not matter - there is only one in every Controller",
            "NameRegex": false,
            "Type": "SIM"
        },
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": ".*",
            "NameRegex": true,
            "Type": "DB"
        }
    ],
    "Input": {
        "TimeFrame": {
            "MarkDate": "TODAY",
            "MarkTime": "PREVIOUS_HOUR",
            "Duration": "1:00:00"
        },
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "EventsSelectionCriteria": [ "All" ],
        "Configuration": true,
        "ConfigurationComparisonReferenceAPM": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceWEB": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceMOBILE": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceDB": { "Controller": "", "Application": "" },
        "DetectedEntities": true,
        "MetricsSelectionCriteria": {
            "MetricSets": [ "TransactionApplication", "TransactionTier", "TransactionNode", "TransactionBackend", "TransactionBT", "TransactionSEP", "TransactionError", "TransactionIP", "AgentStats", "OSHardware", "CLRStats", "IISStats", "IISReqCounts", "IISReqPerf", "JVMStats", "JMXDBConnStats", "JMXWebContainerStats", "BusinessTransactionPercentiles", 
            "BIQMetric", "BIQBizJourney",
            "DBKPI", "DBServerStats", "DBIO", "DBEngineStats",
            "WEBTransactionApplication", "WEBTransactionPage", "WEBTransactionAJAX", "WEBTransactionVirtualPage",
            "MOBILETransactionApplication", "MOBILETransactionNetworkRequest",
            "SIMHardware" ],
            "IncludeHourAndMinuteDetail": true
        },
        "MetricsList": true,
        "Flowmaps": true,
        "Snapshots": true,
        "EntityDashboards": true,
        "EntityDashboardSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "Nodes": [],
            "NodeTypes": [ "All" ],
            "Backends": [],
            "BackendTypes": [ "All" ]
        },
        "Snapshots": true,
        "SnapshotSelectionCriteria": {
            "Tiers": [],
            "TierTypes": [ "All" ],
            "BusinessTransactions": [],
            "BusinessTransactionTypes": [ "All" ],
            "RequestIDs": [],
            "UserExperience": {
                "Normal": true,
                "Slow": true,
                "VerySlow": true,
                "Stall": true,
                "Error": true
            },
            "SnapshotType": {
                "Full": true,
                "Partial": true,
                "None": true
            }
        }
    },
    "Output": {
        "UsersGroupsRolesPermissions": true,
        "Dashboards": true,
        "Events": true,
        "Configuration": true,
        "DetectedEntities": true,
        "EntityMetrics": true,
        "EntityMetricGraphs": true,
        "MetricsList": true,
        "Flowmaps": true,
        "EntityDashboards": true,
        "EntityDetails": true,
        "Snapshots": true,
        "IndividualSnapshots": false,
        "FlameGraphs": true,
        "ApplicationSummary": true
    }
}
```

# Example 7 - Comparing 2 APM and 2 WEB Applications
ECommerce APM and EUM Applications from demo1 and demo2 Controllers, producing Configuration Comparison report comparing demo1 to demo2:

```JSON
{
    "Target":
    [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce",
            "NameRegex": false,
            "Type": "APM"
        },
        {
            "Controller": "http://demo2.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce-Fulfillment",
            "NameRegex": false,
            "Type": "APM"
        },
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce-EUM",
            "NameRegex": false,
            "Type": "WEB"
        },
        {
            "Controller": "http://demo2.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce-Fulfillment-EUM",
            "NameRegex": false,
            "Type": "WEB"
        }
    ],
    "Input": {
        "TimeFrame": {
            "MarkDate": "TODAY",
            "MarkTime": "PREVIOUS_HOUR",
            "Duration": "1:00:00"
        },
        "Configuration": true,
        "ConfigurationComparisonReferenceAPM": { "Controller": "http://demo1.appdynamics.com", "Application": "ECommerce" },
        "ConfigurationComparisonReferenceWEB": { "Controller": "http://demo1.appdynamics.com", "Application": "ECommerce-EUM" },
        "ConfigurationComparisonReferenceMOBILE": { "Controller": "", "Application": "" },
        "ConfigurationComparisonReferenceDB": { "Controller": "", "Application": "" },
        "DetectedEntities": true
    },
    "Output": {
        "Configuration": true,
        "DetectedEntities": true
    }
}
```

# Example 8 - Getting License Information and Agent License Usage Usage
ECommerce APM Applications from demo1 and demo2 Controllers, producing full controller license consumption and per-APM agent breakdowns for 1 last week

```JSON
{
    "Target":
    [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce",
            "NameRegex": false,
            "Type": "APM"
        },
        {
            "Controller": "http://demo2.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce-Fulfillment",
            "NameRegex": false,
            "Type": "APM"
        }
    ],
    "Input": {
        "TimeFrame": {
            "MarkDate": "MONDAY",
            "MarkTime": "00:00:00",
            "Duration": "7.0:00:00"
        },        
        "Licenses": true,
        "DetectedEntities": true,
        "Metrics": true,
        "MetricsSelectionCriteria": {
            "MetricSets": [ "AgentStats" ],
            "IncludeHourAndMinuteDetail": true
        },
    },
    "Output": {
        "DetectedEntities": true,
        "EntityMetrics": true,
        "Licenses": true
    }
}
```

# Example 9 - Minimum Necessary for Health Check
ECommerce APM Application from demo1 Controller, taking only the items necessary to perform Health Check report.

```JSON
{
    "Input":
    {
        "TimeRange":
        {
            "From": "2020-04-15T17:00:00",
            "To": "2020-04-15T18:00:00"
        },
        "Configuration": true,
        "Metrics": true,
        "MetricsSelectionCriteria": {
            "MetricSets":
            [
                "TransactionApplication",
                "TransactionTier",
                "TransactionNode",
                "TransactionBackend",
                "TransactionBT",
                "TransactionSEP",
                "TransactionError"
            ],
            "IncludeHourAndMinuteDetail": true
        },
        "DetectedEntities": true
    },
    "Output":
    {
        "HealthCheck": true,
        "DetectedEntities": true,
        "Configuration": true
    },
    "Target":
    [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "username@customer1",
            "UserPassword": "",
            "Application": "ECommerce",
            "NameRegex": false,
            "Type": "APM"
        }
    ]
}
```
