# Overview
Registered APM Metrics report shows list of all metrics registereb by nodes and tiers and business transactions in APM Application, and also tells you whether they had any reported values in last hour of the reporting interval.

This makes it useful to see where Metric Registration limits might be getting hit.

Registered APM Metrics report is produced when:
* Job file included at least one APM application [Target.Type](Job-File#type-string)=`APM`
* List of Metrics is extracted via [Input.MetricsList](Job-File#metricslist-boolean)=`true`
* Report is requested via [Output.MetricsList](Job-File#metricslist-boolean-1)=`true`

# Report File Locations
Registered APM Metrics report has the following file name:

    Report\MetricsList.<Job File Name>.<Start Date and Time in yyyyMMddHHmm>.<Number Of Hours Spanned By Report>.xlsx

For example: 

    MetricsList.demodev.all.metr.202008042000.2.xlsx

# Data File Locations
The data for the report is in the following files:

"D:\AppD.Dexter.Out\Demo\demodev.all.metr.202008042000.2\Report\"
"D:\AppD.Dexter.Out\Demo\demodev.all.metr.202008042000.2\Report\"

* Report\ENT\controllers.csv
* Report\METRLISTAPM\metricslist.csv
* Report\METRLISTAPM\metricssummary.csv
