# Walkthrough
If you are new to AppDynamics DEXTER and want an introduction, read through this 3 part [Walkthrough](Getting-Started-Walkthrough).

# Extract Data and Create a Report
Specify data to operate on with [Job File](Job-File).

Review some of the [Job File Examples](Job-File-Examples).

Understand which metrics are extracted by default and add your own [Metric Sets](Metric-Sets) to extract more.

Review all available in [Command Line Parameters](Command-Line-Parameters).

Understand execution sequence in [Phases and Job Steps](Phases-and-Job-Steps). You can stop the job and [Restart Job From Specific Step](Restart-Job-From-Specific-Step).

Understand [Durations of Job Steps](Durations-of-Job-Steps).

Review [Controller Impact](Controller-Impact).

# Output Folder Structure
AppDynamics DEXTER outputs data into Output folder specified in `--outputfolder` command-line parameter. If not specified:
* `"C:\AppD.Dexter.Out"` is assumed on Windows
* `"%HOME%\AppD.Dexter.Out"` is assumed on Mac and Linux

For example, if you specified `mycontroller.json`, the Output folder is `C:\AppD.Dexter.Out\mycontroller`.

Data from Controller that is extracted during [Extract](Phases-and-Job-Steps#extract-phase) phase is saved to `[Output]\Data` folder.

Converted data that is produced during [Index](Phases-and-Job-Steps#index-phase) phase is saved to `[Output]\Index` folder.

Final CSV files and Excel reports that are produced during [Report](Phases-and-Job-Steps#report-phase) are saved to `[Output]\Report` folder 

![Report Folder Contents](../blob/master/docs/walkthrough/part1/ReportFolderContents.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part1/ReportFolderContents.png?raw=true)

# Viewing Reports in Excel
Use Office 2016/Office 365 or Office Online to open the Excel reports. You will be presented with various tables and Pivot Tables

Regretfully, Google Sheets doesn’t handle these spreadsheets very well, but the CSV files can be loaded into them quite easily.

# Creating and Viewing Reports in PowerBI
AppDynamics DEXTER includes templates for [Microsoft PowerBI](https://powerbi.microsoft.com/), which is a great visualization can install for free for local desktop use on Windows workstations.

PowerBI report templates are provided with AppDynamics DEXTER in `PowerBITemplates` folder.

![Available PowerBI Templates](../blob/master/docs/powerbi/ListOfAvailableTempates.png?raw=true)
[Full Size](../blob/master/docs/powerbi/ListOfAvailableTempates.png?raw=true)

To create a PowerBI report with the data, open PowerBI report template (*.pbit file) and provide path to the `[Output]\Report` folder when prompted. 

![Specify Path to Report Data](../blob/master/docs/powerbi/SpecifyPathToReportFolderInTemplate.png?raw=true)
[Full Size](../blob/master/docs/reports/SpecifyPathToReportFolderInTemplate.png?raw=true)

You can then save resulting the resulting report as *.pbix file

# Report Descriptions

Report | Image | Purpose
-- | -- | -- 
[Detected Entities](Detected-Entities-Report) | ![](../blob/master/docs/reports/DetectedEntities/ReportThumbnail.png?raw=true) | Detected Entities report shows information about each and every detected Entity (Application, Tier, Node, Business Transaction, Backend, Service Endpoint, Errors and Information Point)
[Detected Entities in PowerBI](Detected-Entities-Report-in-PowerBI) | ![](../blob/master/docs/reports/DetectedEntitiesPowerBI/ReportThumbnail.png?raw=true) | Detected Entities report in PowerBI offers interactive visual exploration of detected entity data
[Entity Metrics](Entity-Metrics-Report) | ![](../blob/master/docs/reports/EntityMetrics/ReportThumbnail.png?raw=true) | Entity Metrics report shows summary and graphs for all Metrics for each and every detected Entity (Application, Tier, Node, Business Transaction, Backend, Service Endpoint, Errors and Information Point)
[Entity Metrics in PowerBI](Entity-Metrics-Report-in-PowerBI) | ![](../blob/master/docs/powerbi/EntityMetrics/ReportThumbnail.png?raw=true) | Entity Metrics report in PowerBI offers interactive visual exploration of CPM, ART and EPM metrics
[Entity Flowmaps in PowerBI](Entity-Flowmaps-Report-in-PowerBI) | ![](../blob/master/docs/powerbi/EntityFlowmaps/ReportThumbnail.png?raw=true) | Entity Flowmaps report in PowerBI shows interactive visuals for Flow Maps of Applications, Tiers, Nodes, Business Transactions and Backends using flow diagrams
[Entity Metric Graphs](Entity-Metric-Graphs-Report) | ![](../blob/master/docs/reports/EntityMetricGraphs/ReportThumbnail.png?raw=true) | Entity Metric Graphs report combines information about detected Entities with their Metric data to show all entities with activity in the requested time ranges, and provides visual graphs of all of the metrics that were requested
[Configuration](Configuration-Report) | ![](../blob/master/docs/reports/Configuration/ReportThumbnail.png?raw=true) | Configuration report provides information about Controller Settings and Application configuration
[Events and Health Rule Violations](Events-and-Health-Rule-Violations-Report) | ![](../blob/master/docs/reports/EventsAndHealthRuleViolations/ReportThumbnail.png?raw=true) | Events report provides information about Events and Health Rule Violations in the requested time range in all Applications
[Events and Health Rule Violations in PowerBI](Events-and-Health-Rule-Violations-Report-in-PowerBI) | ![](../blob/master/docs/powerbi/EventsAndHealthRuleViolations/ReportThumbnail.png?raw=true) | Events report in PowerBI offers interactive visual exploration of Event and Health Rule Violation data
[Entity Details](Entity-Details-Report) | ![](../blob/master/docs/reports/EntityDetails/ReportThumbnail.png?raw=true) | Entity Details report provides summary view into all activity that affected this Entity, including Timeline view
[Snapshots](Snapshots-Report) | ![](../blob/master/docs/reports/Snapshots/ReportThumbnail.png?raw=true) | Snapshots report provides information about Snapshots, Segments, Exit Calls, traversed Service Endpoints and Business Data for all Snapshots
[Snapshots in PowerBI](Snapshots-Report-in-PowerBI) | ![](../blob/master/docs/powerbi/Snapshots/ReportThumbnail.png?raw=true) | Snapshots report in PowerBI offers interactive visual exploration of all Snapshot data
[Snapshot Method Calls](Snapshot-Method-Calls-Report) | ![](../blob/master/docs/reports/SnapshotMethodCalls/ReportThumbnail.png?raw=true) | Snapshot Method Calls report provides information about Snapshot Call Graphs for all Snapshots
[Snapshot Method Calls in PowerBI](Snapshot-Method-Calls-Report-in-PowerBI) | ![](../blob/master/docs/powerbi/SnapshotMethodCalls/ReportThumbnail.png?raw=true) | Snapshot Method Calls report in PowerBI offers interactive visual exploration of all Snapshot Call Graphs
[Flame Graph and Chart](Flame-Graph-Report) | ![](../blob/master/docs/reports/FlameGraphs/ReportThumbnail.png?raw=true) | Flame Graph and Flame Chart report provides single-pane visualization of all Call Graphs in all Snapshots

# Getting Support
Support is provided by the author. Contact me via GitHub or at "daniel.odievich at appdynamics.com"

Please provide your job file and include your [Log Files](Log-Files).

# Future Roadmap
Here are the things I am planning on adding to future versions of AppDynamics DEXTER:
* Server Visibility metadata and metrics
* End User Monitoring metadata and maybe metrics
* Dashboards metadata
* Controller Audit log, when that API catches up with good data
* User, Group and Role configuration
* Configuration comparison report of the selected dataset (like https://github.com/Appdynamics/ConfigurationComparer only better)
* Compare releases report