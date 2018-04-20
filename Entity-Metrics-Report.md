# Overview
Entity Metrics report shows summary and graphs for all Metrics for each and every detected Application, Tier, Node, Business Transaction, Backend, Service Endpoint, Errors and Information Point. 

This makes it very valuable in times when you want to rapidly assess hundreds of Applications, Tiers and Business Transactions and see which ones need your attention.

The scatter plot chart above each table provides description of Calls vs Response for each row. As the table is filtered, the data in the chart will change.

# Report File Locations
Entity Metrics report is produced when Input\Metrics=True and Output.EntityMetrics=True.

Entity Metrics report has the following file format `Report\EntityMetrics.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `demo2Ecommerce.2017091914-2017091916.EntityMetrics.xlsx`

# Data File Locations
The data for the report is in the following files:

* Report\METR\APP.entities.full.csv
* Report\METR\APP.entities.hour.csv
* Report\METR\BACK.entities.full.csv
* Report\METR\BACK.entities.hour.csv
* Report\METR\BT.entities.full.csv
* Report\METR\BT.entities.hour.csv
* Report\METR\ERR.entities.full.csv
* Report\METR\ERR.entities.hour.csv
* Report\METR\NODE.entities.full.csv
* Report\METR\NODE.entities.hour.csv
* Report\METR\SEP.entities.full.csv
* Report\METR\SEP.entities.hour.csv
* Report\METR\TIER.entities.full.csv
* Report\METR\TIER.entities.hour.csv