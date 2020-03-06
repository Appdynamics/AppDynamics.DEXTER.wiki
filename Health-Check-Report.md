# Overview

The Health Check report provides a health grade of key application configurations within AppDynamics. It describes well a particular application’s monitoring is configured and identifies configuration gaps, which could prevent customers from getting maximum value from AppDynamics.

Health Check report is produced when:
* Job file included at least one APM application [Target.Type](Job-File#type-string)=`APM`
* Metadata is extracted via [Input.DetectedEntities](Job-File#detectedentities-boolean)=`true`
* Configuration is extracted via [Input.Configuration](Job-File#configuration-boolean)=`true`
* Metrics are extracted via [Input.Metrics](Job-File#metrics-boolean)=`true` OR Flowmaps are extracted via [Input.Flowmaps](Job-File#flowmaps-boolean)=`true`
* Metrics are specified via [Input.MetricsSelectionCriteria](Job-File#metricsselectioncriteria-array-of-strings)
* Report is requested via [Output.HealthCheck](Job-File#healthcheck-boolean)=`true`