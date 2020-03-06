# Overview

The Health Check report provides a health grade of key application configurations within AppDynamics. It describes well a particular application’s monitoring is configured and identifies configuration gaps, which could prevent customers from getting maximum value from AppDynamics.

Health Check report is produced when:
* Job file included at least one APM application [Target.Type](Job-File#type-string)=`APM`
* Metadata is extracted via [Input.DetectedEntities](Job-File#detectedentities-boolean)=`true`
* Configuration is extracted via [Input.Configuration](Job-File#configuration-boolean)=`true`
* Metrics are extracted via [Input.Metrics](Job-File#metrics-boolean)=`true` OR Flowmaps are extracted via [Input.Flowmaps](Job-File#flowmaps-boolean)=`true`
* Metrics are specified via [Input.MetricsSelectionCriteria](Job-File#metricsselectioncriteria-array-of-strings)
* Report is requested via [Output.HealthCheck](Job-File#healthcheck-boolean)=`true`

# Report File Locations
Entity Metrics report has the following file name:

    Report\HealthCheck.<Job File Name>.<Start Date and Time>-<End Date and Time>.xlsx

For example: 

    HealthCheck.demodev.all.201910232300-201910240000.xlsx

# Data File Locations
The data for the report is in the following files:

* Report\HEALTH\healthcheck.PLAT.results.csv
* Report\HEALTHAPM\healthcheck.APM.results.csv

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[4.Applications](#4applications), [4.Applications.Hourly](#4applicationshourly) | [4.Applications.Pivot](#4applicationspivot)
[4.Applications.Activity Flow](#4applicationsactivity-flow) | 
[5.Tiers](#5tiers), [5.Tiers.Hourly](#5tiershourly) | [5.Tiers.Pivot](#5tierspivot), [5.Tiers.Availability](#5tiersavailability)
