Metrics that are extracted by AppDynamics DEXTER from Controller are selected by specifying the name of the Metric Set in the [Job File](Job-File). 

Metric Sets are defined in [EntityMetricsExtractMapping.csv](../blob/master/EntityMetricsExtractMapping.csv) mapping file, in column MetricSet.

# Structure of Metrics Extract Mapping file
Column | Data Type | Purpose
-- | -- | -- 
EntityType | String | Type of AppDynamics Entity this metric applies to<br/><br/>Can be: Application, Node, Tier, Backend, Business Transaction, Service Endpoint, Error, Information Point
MetricPath | String | Metric Path in the controller, including wildcards if necessary
MetricName | String | Metric name to display, which his Metric Path without the Entity Name
FolderName | Integer | Name of the folder which will be used to store the metrics on the file system
RangeRollupType | String | Type of rollup for an hourly range to use in the Metric Graphs report<br/><br/>Can be: AVERAGE, SUM
Graph | String | Name of the Sheet in Metric Graphs report which displays this metric. If Empty, the metric is not graphed anywhere, but it is still converted
Axis | String | Which axis to graph this metric on<br/><br/>Can be: PRIMARY, SECONDARY
LineColor | String | Color to use when graphic the metric on Metric Graphs report, in RGB format
MetricSet | String | Name of the set of metrics this metric falls under

Here is an example that extracts Calls per Minute for Application and tiers
EntityType	MetricPath	MetricName	FolderName	RangeRollupType	Graph	Axis	LineColor	MetricSet
Application	Overall Application Performance|Average Response Time (ms)	Average Response Time (ms)	ART	AVERAGE	CallsAndResponse	SECONDARY	108000	Transaction
Tier	Overall Application Performance|*|Calls per Minute	Calls per Minute	CPM	SUM	CallsAndResponse	PRIMARY	0000FF	Transaction
Figure 31 EntityMetricsExtractMapping.csv metric set definition file columns
It is possible to add your own metrics to the list, such as JMX metrics from MBeans, Custom metrics from Extensions, PerfMon metrics from Windows applications or Information Point custom math metrics. 
Some examples of customizations are already in the file, such as BackendCallsSpecificCustom1, CustomMetricCustom1, JMXStatsCustom1 and InformationPointCustom1. 
When adding a new metrics:
•	Specify name of metric set in MetricSet column
•	Select unique FolderName within specific EntityType
•	Specify short, unique Graph name within specific EntityType
•	Choose Axis to display metric on. If only one metric, always chose PRIMARY
•	Specify valid RGB color
And of course, do not forget to specify MetricsSet in MetricsSelectionCriteria property in the job file.
