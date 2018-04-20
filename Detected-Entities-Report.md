# Overview
Detected Entities report shows information about each and every detected Entity (Application, Tier, Node, Business Transaction, Backend, Service Endpoint, Errors and Information Point)

# Report File Locations
Detected Entities report is produced when Output.DetectedEntities=True. It uses detected metadata data that is always extracted. 

Detected 

Detected Entities report has the following file format `Report\DetectedEntities.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx`

For example, `demo2Ecommerce.2017091914-2017091916.DetectedEntities.xlsx`

# Data File Locations
The data for the report is in the following files:

```
"Report\ENT\applications.csv"
"Report\ENT\backends.csv"
"Report\ENT\businesstransactions.csv"
"Report\ENT\controllers.csv"
"Report\ENT\errors.csv"
"Report\ENT\nodes.csv"
"Report\ENT\serviceendpoints.csv"
"Report\ENT\tiers.csv"
```
