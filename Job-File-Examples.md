# Example 1 - Single Application
ECommerce application from demo1 Controller:

```JSON
{
    "Input": {
        "TimeRange" : {
            "From": "2017-12-29T18:00:00",
            "To": "2017-12-29T20:00:00"
        },
        "Flowmaps": true,
        "Metrics": true,
        "MetricsSelectionCriteria": [ "Transaction", "AgentStats", "OSHardware", "CLRStats", "IISStats", "JVMStats", "BusinessTransactionPercentiles"],
        "Snapshots": true,
        "Configuration": true,
        "Events": true
    },
    "Output": {
        "DetectedEntities": true,
        "EntityMetrics": true,
        "EntityMetricGraphs": true,
        "EntityDetails": true,
        "Snapshots": true,
        "Configuration": true,
        "Events": true
    },
    "Target": [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "resty@customer1",
            "UserPassword": "",
            "Application": "ECommerce",
            "NameRegex": false
        }
    ]
}
```

# Example 2 - Multiple Applications, single Controller
ECommerce and ECommerce-Fulfillment from demo1 Controller:

```JSON
{
    "Input": {
        "TimeRange" : {
            "From": "2017-12-29T18:00:00",
            "To": "2017-12-29T20:00:00"
        },
        "Flowmaps": true,
        "Metrics": true,
        "MetricsSelectionCriteria": [ "Transaction", "AgentStats", "OSHardware", "CLRStats", "IISStats", "JVMStats", "BusinessTransactionPercentiles"],
        "Snapshots": true,
        "Configuration": true,
        "Events": true
    },
    "Output": {
        "DetectedEntities": true,
        "EntityMetrics": true,
        "EntityMetricGraphs": true,
        "EntityDetails": true,
        "Snapshots": true,
        "Configuration": true,
        "Events": true
    },
    "Target": [
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "resty@customer1",
            "UserPassword": "",
            "Application": "ECommerce",
            "NameRegex": false
        },
        {
            "Controller": "http://demo1.appdynamics.com/",
            "UserName": "resty@customer1",
            "UserPassword": "",
            "Application": "ECommerce-Fulfillment",
            "NameRegex": false
        }        
    ]
}



# Example 3 - Multiple Applications, Regex, single Controller
# Example 4 - Multiple Application, Multiple Controllers
# Example 5 - Filtering Which Snapshots to Get