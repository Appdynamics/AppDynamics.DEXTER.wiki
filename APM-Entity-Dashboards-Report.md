# Overview
APM Entity Dashboard report shows Flowmap dashboard screenshot about each and every detected Entity in APM applications (Applications, Tiers, Nodes, Business Transactions, Backends, Mapped Backends, Service Endpoints, Errors and Information Points).

Detected APM Entities report is produced when:
* Job file included at least one APM application [Target.Type](Job-File#type-string)=`APM`
* Metadata is extracted via [Input.DetectedEntities](Job-File#detectedentities-boolean)=`true`
* Screenshots are extracted via [Input.EntityDashboards](Job-File#entitydashboards-boolean)=`true`
* Report is requested via [Output.EntityDashboards](Job-File#entitydashboards-boolean-1)=`true`
