# Introduction

In [Walkthrough Part 1](Walkthrough-Part-1) we discovered how Metrics, Events and Snapshots extracted from the AppDynamics Platform become available for offline data mining and archival use. 

In this article, we’ll dig deep into application performance analysis with Snapshot data. When exploring as opposed to going into immediate triage, it can be beneficial to analyze code snapshots en masse. 

# Investigating Performance Details of Calls with Snapshots Report
In the Entity Details report (reviewed in Part One), we saw Oracle database slowdowns in the ECommerce application. Let’s learn more about those slowdowns. 

The [Snapshots](Snapshots-Report) report (`Report\Snapshots.<Job File Name>.<Start Date and Time in yyyyMMddHHmm>.<Number Of Hours Spanned By Report>.xlsx`) contains information about all Snapshots in a given time range, including:
* Snapshot summary 
* Segments that Snapshots consist of, representing separate threads and/or executables
* Exit Calls in all Segments, such as database queries and HTTP calls
* Service Endpoints traversed by Segments, if configured
* Business Data (HTTP and Method Invocation Data Collectors) with context data about variables
* Call Graphs with detailed method timing

The Snapshots report table of contents sheet shows the vast amount of valuable data that has been captured by AppDynamics’ APM agents and sent to the AppDynamics Controller. There are 73K Snapshots available in this report, spread across 14 applications. It’s not practical to review them all individually, of course. This report, however, provides easy access to that data, letting you turn it into valuable insights:

![Snapshots TOC](../blob/master/docs/walkthrough/part2/SnapshotsTOC.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotsTOC.png?raw=true)

Opening the 5.Snapshots.Type sheet and filtering it to Application (_ApplicationName=ECommerce_) and desired Business Transactions (_BTName=Checkout and Checkout - Mobile_), we see the Snapshot counts segmented by user experience:

![](../blob/master/docs/walkthrough/part2/SnapshotsType.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotsType.png?raw=true)

Switching to the _5.Snapshots.Timeline_ sheet, we see the same data ordered by the event time stamp. In its collapsed state, the sheet shows very similar performance between the 7PM and 8PM time intervals:

![](../blob/master/docs/walkthrough/part2/SnapshotsTimelineCollapsed.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotsTimelineCollapsed.png?raw=true)

Let’s expand the Hours column to include per-minute transaction activity. A new pattern emerges—a slowdown in the first 15 to 18 minutes of each hour:

![](../blob/master/docs/walkthrough/part2/SnapshotsTimelineExpanded.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotsTimelineExpanded.png?raw=true)
 
In the [Entity Details](Entity-Details-Report) report from Part 1 of this series, we saw evidence that database calls to Oracle were causing slowdowns in application performance. Let’s find out exactly which queries are to blame. 

Switching to the _7.Exit Calls.Type_ sheet, we again filter to Application (_ApplicationName=ECommerce_) and desired Business Transactions (_BTName=Checkout and Checkout - Mobile_). Immediately, we see the main offenders: first, a SQL statement calling the JDBC Backend (Oracle database); and second, a frequent web service call:

![](../blob/master/docs/walkthrough/part2/SnapshotsExitCallsType.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotsExitCallsType.png?raw=true)

By taking a closer look at the _7.Exit Calls.Timeline_ sheet - filtered to the two Business Transactions we care about - we can confirm the time those activities occurred. Clearly, the database calls are the main culprit behind the regular hourly slowdowns:

![](../blob/master/docs/walkthrough/part2/SnapshotsExitCallsTimeline.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotsExitCallsTimeline.png?raw=true)

# Visualizing a Large Number of Exit Calls with Snapshots Report Data

Let’s do a wider cast here and use alternative exploration tools to review all Snapshot data in every Application, not just ECommerce. 

Since the [Snapshots](Snapshots-Report) report is provided in clean, well-formatted CSV files, we can easily analyze it using powerful data visualization utilities such as Tableau and Microsoft Power BI Studio.

With the same data we used in Excel, let’s create a scatter plot in Power BI, one that graphs all Exit Calls by call duration vs. frequency. The resulting data is filtered to show items > a one-second duration, and color-coded to the type of Exit Call. One simple screen shows us a summary of all 287K calls:

![](../blob/master/docs/walkthrough/part2/PowerBISnapshotsExitCallsScatter.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/PowerBISnapshotsExitCallsScatter.png?raw=true)

Let’s now look at the most frequent slow-offenders. By adding a filter (_Number of Calls > 50_ and _Average Duration > 5000 ms._) we see that one HTTP and two database calls to a microservice are to blame for the majority of our slow calls across two Controllers and 14 Applications:

![](../blob/master/docs/walkthrough/part2/PowerBISnapshotsExitCallsScatterFiltered.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/PowerBISnapshotsExitCallsScatterFiltered.png?raw=true)
 
With just a few clicks, here is the same visualization in Tableau:

![](../blob/master/docs/walkthrough/part2/TableauSnapshotsExitCallsScatterFiltered.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/TableauSnapshotsExitCallsScatterFiltered.png?raw=true)
 
# Method Call Analysis with Snapshot Method Calls Report

In AppDynamics APM monitoring, Call Graphs are often the most valuable component of Snapshots. Their detailed method call information is very beneficial for analyzing the performance of application code not directly related to database queries and HTTP calls. 

AppDynamics DEXTER provides a [Snapshot Method Calls](Snapshot-Method-Calls-Report) report (`Report\Snapshots.MethodCallLines<Job File Name>.<Start Date and Time in yyyyMMddHHmm>.<Number Of Hours Spanned By Report>.xlsx`), allowing for aggregate call graph analysis. This added capability is beneficial, as the AppDynamics UI currently focuses on digging into individual snapshots.

Our data extraction resulted in a Method Calls report containing 760K call graph elements from 73K snapshots:

![Snapshot Method Calls TOC](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsTOC.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsTOC.png?raw=true)

The _11.Calls.Type_ Excel sheet provides a drill-down PivotTable of method calls in all Snapshots, grouped by Business Transaction and call type and its associated Framework. AppDynamics DEXTER derives Framework from the class and method signature during the Transformation phase. 

The report below shows the performance of each method in the specific namespace (_Framework=com.appdynamics_), which the ECommerce application produced in both the demo1 and demo2 Controllers:

![](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsType.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsType.png?raw=true)
 
We can also look at methods that fall into one of the 14 Execution Range "bucket" calculated by DEXTER. Here we remove everything faster than 100 ms:

![](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsExecRangeFilter.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsExecRangeFilter.png?raw=true)
 
Let’s also filter to just the _"Checkout"_ Business Transaction and expand the PivotTable to give all the details. Looking at the method names in the FullName column of the PivotTable, it appears that all the methods are exit calls:

![](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsTypeFiltered.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsTypeFiltered.png?raw=true)
 
The same data, pivoted in another way in _11.Calls.Location_ Excel sheet, shows us which Frameworks contain the slowest performing methods. Below, we filter to _"Checkout"_ Business Transaction and group all but the _SPRING_BEAN_ call types. We see that the methods in the "com.appdynamicspilot (AppDynamics)" namespace are responsible for the majority of calls that consume execution time:

![](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsLocation.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsLocation.png?raw=true)

Let’s filter everything except for _"com.appdynamics"_ and _"com.appdynamicspilot"_ Frameworks, and filter out fast execution ranges. Here we see the offending methods: "raisePO", which sends many queries downstream, and _"executeOracleQuery"_, which executes very slow SQL queries:

![](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsLocationFiltered.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/SnapshotMethodCallsLocationFiltered.png?raw=true)

# Visualizing Large Number of Call Graphs with Snapshots Report Data

By loading the CSV files from our PivotTable into Microsoft Power BI, we can plot the 760K rows of Call Graph data in a single, compact, interactive scatter plot. Here we plot Execution time vs Frequency of Calls, and color-code by type of Framework, filtering to show only methods with an execution time > 50 ms.

![](../blob/master/docs/walkthrough/part2/PowerBISnapshotMethodCallsScatter.png?raw=true)
[Full Size](../blob/master/docs/walkthrough/part2/PowerBISnapshotMethodCallsScatter.png?raw=true)

One of the Method Call measurements created by AppDynamics DEXTER during the Transformation phase is ExecToHere, which is how long it takes in a given Snapshot to get to the specific call. That ExecToHere measurement is assigned to the size of the scatter plot bubble. The bigger the bubble, the later the method is executed during the application request. 

# Conclusion

If you have invested in the deployment and configuration of AppDynamics APM agents, you’ve seen the value that even a single Snapshot can provide when you’re diagnosing performance problems. 

AppDynamics DEXTER provides access to all Snapshots, allowing you to turn your application data into valuable insights. In addition, you can analyze this data in popular data warehousing applications such as Power BI and Tableau, and combine it with additional data to produce your own reports.

# Next

Return to [Getting Started](Getting-Started-Walkthrough)

Return to [Walkthrough Part 1](Walkthrough-Part-1)

Proceed to [Walkthrough Part 3](Walkthrough-Part-3)