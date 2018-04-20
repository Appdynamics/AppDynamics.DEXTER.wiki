# Overview
Entity Metrics report shows graphs for all Metrics for each and every detected Application, Tier, Node, Business Transaction, Backend, Service Endpoint, Errors and Information Point. 

The report graphs are only produced for Entities that had some metric activity (HasActivity=True in EntityMetrics report).

The sets of metrics are driven by EntityMetricsExtractMapping.csv. See [Metric Sets](Metric-Sets) for more information.

# Report File Locations
Entity Metric Graphs report is produced when Input\Metrics=True and Output.EntityMetrics=True.


Entity Metric Graphs report has the following file format `Report\<Controller>\<Application>\<APP|TIER|NODE|BT|BACK|ERR|SEP|IP>\MetricGraphs.<APP|TIER|NODE|BT|BACK|ERR|SEP|IP>.<ControllerName>.<ApplicationName>.<EntityName>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `APP\MetricGraphs.APP.demo1.appdynamics.com.ECommerce.66.2017111020-2017111022.xlsx`

# Data File Locations
The data for the report is in the following files:

* Report\METR\<APP|TIER|NODE|BT|BACK|ERR|SEP|IP>.<Metric Folder Name>.metricvalues.csv

