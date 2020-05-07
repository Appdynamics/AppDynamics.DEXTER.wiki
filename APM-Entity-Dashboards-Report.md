# Overview
APM Entity Dashboard report shows Flowmap dashboard screenshot about each and every detected Entity in APM applications (Applications, Tiers, Nodes, Business Transactions, Backends, Mapped Backends, Service Endpoints, Errors and Information Points).

APM Entity Dashboards report is produced when:
* Job file included at least one APM application [Target.Type](Job-File#type-string)=`APM`
* Metadata is extracted via [Input.DetectedEntities](Job-File#detectedentities-boolean)=`true`
* Screenshots are extracted via [Input.EntityDashboards](Job-File#entitydashboards-boolean)=`true`
* Report is requested via [Output.EntityDashboards](Job-File#entitydashboards-boolean-1)=`true`

# Report File Locations
Detected APM Entities report has the following file name:

    Report\ApplicationsDashboards.<Job File Name>.<Start Date and Time in yyyyMMddHHmm>.<Number Of Hours Spanned By Report>.html

For example:
    
    ApplicationsDashboards.APM.demo2Ecommerce.2017091914.2.html

# Report Contents
Data | Pivot
-- | -- 
[List of Applications](#list-of-applications) | 
[Application Entities](#application-entities) | 

# List of Applications
This page shows all APM applications with links to the detail page with screenshots

![](../blob/master/docs/reports/EntityDashboards/ReportThumbnail.png?raw=true)
[Full Size](../blob/master/docs/reports/EntityDashboards/ReportThumbnail.png?raw=true)

# Application Entities
This page shows all APM application entities with links to the full size screenshots

![](../blob/master/docs/reports/EntityDashboards/ApplicationDashboards.png?raw=true)
[Full Size](../blob/master/docs/reports/EntityDashboards/ApplicationDashboards.png?raw=true)