# Overview
Events and Health Rule Violations report provides information about Events and Health Rule Violations in the requested time range in all Applications of all types, as well as Controller Audit log events and Controller Notifications.

Events and Health Rule Violations report is produced when:
* Events are extracted via [Input.Events](Job-File#events-boolean)=`true`
* Report is requested via [Output.Events](Job-File#events-boolean-1)=`true`

# Report File Locations
Events and Health Rule Violations report has the following file name:

    Report\Events.<Job File Name>.<Start Date and Time in yyyyMMddHHmm>.<Number Of Hours Spanned By Report>.xlsx

For example:

    Events.demo2Ecommerce.2017091914.2.xlsx

# Data File Locations
The data for the report is in the following files:

* Report\ENT\controllers.csv
* Report\EVTAPP\application.events.csv
* Report\EVTAPP\events.csv
* Report\EVTAPP\event.details.csv
* Report\EVTAPP\hrviolationevents.csv
* Report\EVTCNTR\auditevents.csv
* Report\EVTCNTR\notifications.csv

# Data Schema
![](../blob/master/docs/reports/Schema/EventsAndHealthRuleViolations.png?raw=true)
[Full Size](../blob/master/docs/reports/Schema/EventsAndHealthRuleViolations.png?raw=true)

# Report Contents
Data | Pivot
-- | -- 
[1.Parameters](#1parameters) | 
[2.Contents](#2contents) | 
[3.Controllers](#3controllers) | 
[4.Appplications](#4applications) | 
[5.Events](#5events) | [5.Events.Type](#5eventstype), [5.Events.Timeline](#5eventstimeline)
[6.Event Details](#6event-details) | [6.Event Details.Type](#6event-detailstype)
[7.HR Violations](#7hr-violations) | [7.HR Violations.Type](#7hr-violationstype)
[8.Audit Events](#8audit-events) | [8.Audit Events.Type](#8audit-eventstype), [8.Audit Events.Timeline](#8audit-eventstimeline)
[9.Notifications](#8notifications) | 

# 1.Parameters
This sheet describes the parameters of the extraction and reporting job that produced this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
UserName | String | User that was used to retrieve data from the Controller
Application | String | Name of Application that was queried
ApplicationID | Integer | ID of Application in Controller
ApplicationType | String | Type of the Application

# 2.Contents
This sheet provides quick access to the contents of this report and provides at-a-glance number of rows in each of the sheet's tables.

Column | Data Type | Purpose
-- | -- | -- 
Sheet Name | String | Name of the sheet in the report
Num Entities | Integer | Number of Entities in that sheet
Link | Hyperlink | Link to the sheet in the report

# 3.Controllers
This sheet provides information about Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
Version | String | Version of the Controller
VersionDetail | String | Full version string of the Controller
NumApps | Integer | Number of all APM Applications registered in the Controller
NumAPMApps | Integer | Number of APM Applications registered in the Controller
NumWEBApps | Integer | Number of WEB Applications registered in the Controller
NumMOBILEApps | Integer | Number of MOBILE Applications registered in the Controller
NumIOTApps | Integer | Number of IoT Applications registered in the Controller
NumSIMApps | Integer | Number of SIM Applications registered in the Controller
NumBIQApps | Integer | Number of BIQ Applications registered in the Controller
NumDBApps | Integer | Number of DB Applications registered in the Controller
ControllerLink | URL | Link to Controller

# 4.Applications
This sheet provides Event summary information about all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
Type | String | Type of the Application
NumEvents | Integer | Total number of Events
NumEventsInfo | Integer | Total number of Events with Info severity
NumEventsWarning | Integer | Total number of Events with Warning severity
NumEventsError | Integer | Total number of Events with Error severity
NumHRViolations | Integer | Total number of Health Rule Violations
NumHRViolationsWarning | Integer | Total number of Health Rule Violations in Warning state
NumHRViolationsCritical | Integer | Total number of Health Rule Violations in Critical state
HasActivity | Boolean | Whether this Entity had any activity
From | DateTime | Beginning of time range queried, local time
To | DateTime | End of time range queried, local time
FromUtc | DateTime | Beginning of time range queried, UTC time
ToUtc | DateTime | End of time range queried, UTC time
Duration | Integer | Duration of time range queried, in minutes
ApplicationID | Integer | ID of Application in Controller
ControllerLink | URL | Link to Controller for this time range
ApplicationLink | URL | Link to Application in Controller for this time range

# 5.Events
This sheet lists all Events that occurred in the specified time range in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
EventID | Integer | ID of the Event
Occurred | DateTime | When Event occurred, local time
OccurredUtc | DateTime | When Event occurred, UTC time
Summary | String | Summary of the Event
NumDetails | Integer | Number of detail records associated with Event
Type | String | Type of the Event<br/>See [Types of Events supported](Phases-and-Job-Steps#extractapplicationeventsandhealthruleviolations-7)
SubType | String | Subtype of the Event as reported by Controller
Severity | String | Severity of the Event (INFO, WARN, ERROR)
TierName | String | Name of Tier to which this Event applies, if applicable
NodeName | String | Name of Node to which this Event applies, if applicable
MachineName | String | Name of Machine to which this Event applies, if applicable
BTName | String | Name of Business Transaction to which this Event applies, if applicable
TriggeredEntityType | String | Type of Entity that triggered this Event
TriggeredEntityName | String | Name of Entity that triggered this Event
TriggeredEntityID | Integer | ID of Entity that triggered this Event
ApplicationID | Integer | ID of Application in Controller
TierID | Integer | ID of Tier in Application if this Event applies to it
NodeID | Integer | ID of Node in Application if this Event applies to it
MachineID | Integer | ID of Machine in Application if this Event applies to it
BTID | Integer | Name of Business Transaction if this Event applies to it
ControllerLink | URL | Link to Controller for this time range
ApplicationLink | URL | Link to Application in Controller for this time range
TierLink | URL | Link to Tier in Controller for this time range
NodeLink | URL | Link to Node in Controller for this time range
BTLink | URL | Link to Business Transaction in Controller for this time range
EventLink | URL | Link to Event in Controller

# 5.Events.Type
This sheet uses data in 5.Events sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Events by Type, Subtype and summarized by Severity in all Controllers, Applications and Tiers. 

Columns | Rows | Values | Filters
-- | -- | -- | --
 | Severity | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | Type | | 
 | | SubType | | 
 | | TierName | | 
 | | BTName | | 
 | | NodeName | | 
 | | | EventID (Count) | 

Example report showing a fairly busy Controller with lots of Event types happening:

![](../blob/master/docs/reports/EventsAndHealthRuleViolations/5.Events.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/EventsAndHealthRuleViolations/5.Events.Type.png?raw=true)

# 5.Events.Timeline
This sheet uses data in 5.Events sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides per-minute summary of events by Severity, Type and SubType. 

Columns | Rows | Values | Filters
-- | -- | -- | --
 | Severity | | | 
 | Type | | | 
 | Subtype | | | 
 | | Occurred | | 
 | | | EventID (Count) | 
 | | | | ApplicationName
 | | | | TierName
 | | | | BTName
 | | | | TriggeredEntityName

In this example, we are showing comparisons between 6PM and 7PM for the events broken out by Severity:
 
![](../blob/master/docs/reports/EventsAndHealthRuleViolations/5.Events.Timeline.png?raw=true)
[Full Size](../blob/master/docs/reports/EventsAndHealthRuleViolations/5.Events.Timeline.png?raw=true)

Filtering on Severity=WARN and Type=POLICY_OPEN_WARNING, we can see results per hour, seeing that 6PM has more BUSINESS_TRANSACTION events than 7PM:

![](../blob/master/docs/reports/EventsAndHealthRuleViolations/5.Events.Timeline.Filtered.png?raw=true)
[Full Size](../blob/master/docs/reports/EventsAndHealthRuleViolations/5.Events.Timeline.Filtered.png?raw=true)

# 6.Event Details
This sheet lists all Events Details that occurred in Events in the specified time range in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
EventID | Integer | ID of the Event
Occurred | DateTime | When Event occurred, local time
OccurredUtc | DateTime | When Event occurred, UTC time
Summary | String | Summary of the Event
Type | String | Type of the Event<br/>See [Types of Events supported](Phases-and-Job-Steps#extractapplicationeventsandhealthruleviolations-7)
SubType | String | Subtype of the Event as reported by Controller
Severity | String | Severity of the Event (INFO, WARN, ERROR)
DetailAction | String | Action of this detail (for APPLICATION_CONFIG_CHANGE: Added Option, Added Variable, Modified Property, Modified Variable, Removed Option, Removed Variable)
DetailName | String | Name of event detail
DetailValue | String | Value of event detail
DetailValueOld | String | Old value (for APPLICATION_CONFIG_CHANGE: Modified Property, Modified Variable)
TierName | String | Name of Tier to which this Event applies, if applicable
NodeName | String | Name of Node to which this Event applies, if applicable
MachineName | String | Name of Machine to which this Event applies, if applicable
ApplicationID | Integer | ID of Application in Controller
BTName | String | Name of Business Transaction to which this Event applies, if applicable
TierID | Integer | ID of Tier in Application if this Event applies to it
NodeID | Integer | ID of Node in Application if this Event applies to it
MachineID | Integer | ID of Machine in Application if this Event applies to it
BTID | Integer | Name of Business Transaction if this Event applies to it

# 6.Event Details.Type
This sheet uses data in 6.Event Details sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Events by Type, Subtype and summarized by Severity in all Controllers, Applications and Tiers. 

Columns | Rows | Values | Filters
-- | -- | -- | --
 | | | | Severity
 | | | | DetailAction
 | DataType | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | Type | | 
 | | DetailName | | 
 | | | EventID (Count) | 

Example report showing a APPLICATION_CONFIG_CHANGE event with Modified Variable event type details broke out by data type:

![](../blob/master/docs/reports/EventsAndHealthRuleViolations/6.EventDetails.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/EventsAndHealthRuleViolations/6.EventDetails.Type.png?raw=true)

# 7.HR Violations
This sheet lists all Health Rule Violations that occurred in the specified time range in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
ApplicationName | String | Name of Application
EventID | Integer | ID of the Event
Severity | String | Severity of the Event (INFO, WARN, ERROR)
Status | String | Status of the Event
Description | String | Summary of the Event
From | DateTime | Beginning of Health Rule Violation, local time
To | DateTime | Beginning of Health Rule Violation, local time
FromUtc | DateTime | Beginning of Health Rule Violation, UTC time
ToUtc | DateTime | Beginning of Health Rule Violation, UTC time
HealthRuleName | String | Name of Health Rule that caused this Event
EntityType | String | Type of Entity that this Health Rule is tied to
EntityName | String | Name of Entity that this Health Rule is tied to
EntityID | Integer | ID of Entity that this Health Rule is tied to
ApplicationID | Integer | ID of Application in Controller
HealthRuleID | String | ID of Health Rule that triggered this Health Rule Violation
ControllerLink | URL | Link to Controller for this time range
ApplicationLink | URL | Link to Application in Controller for this time range
HealthRuleLink | URL | Link to Heath Rules in Controller for this Application
EntityLink | URL | Link to Entity in Controller for this time range
EventLink | URL | Link to Event in Controller

# 7.HR Violations.Type
This sheet uses data in 6.HR Violations sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Health Rule Violations by Type, Subtype and summarized by Severity in all Controllers, Applications and Tiers. 

Columns | Rows | Values | Filters
-- | -- | -- | --
 | Severity | | | 
 | | Controller | | 
 | | ApplicationName | | 
 | | Status | | 
 | | HealthRuleName | | 
 | | EntityType | | 
 | | EntityName | | 
 | | | EventID (Count) | 

Example report showing a fairly busy Controller with lots of Health Rule Violations happening:

![](../blob/master/docs/reports/EventsAndHealthRuleViolations/7.HRViolations.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/EventsAndHealthRuleViolations/7.HRViolations.Type.png?raw=true)

Here is the drill down to one of the Health Rule Violations where we see it triggering in multiple Applications:

![](../blob/master/docs/reports/EventsAndHealthRuleViolations/7.HRViolations.Type.Drilldown.png?raw=true)
[Full Size](../blob/master/docs/reports/EventsAndHealthRuleViolations/7.HRViolations.Type.Drilldown.png?raw=true)

# 8.Audit Events
This sheet lists all Health Rule Violations that occurred in the specified time range in all Applications in all Controllers covered by this report.

Column | Data Type | Purpose
-- | -- | -- 
Controller | URL | Controller that was queried
UserName | String | User name of the user being audited
LoginType | String | Type of login (INTERNAL, SAML, LDAP)
AccountName | String | Name of the account used by user
Action | String | Action described by this audit event
EntityName | String | Name of Entity associated with audit event
EntityType | String | Type of Entity associated with audit event
EntityID | Integer | ID of Entity associated with audit event
Occurred | DateTime | Beginning of Health Rule Violation, local time
OccurredUtc | DateTime | Beginning of Health Rule Violation, UTC time

# 8.Audit Events.Type
This sheet uses data in 7.Audit Events sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides breakdown of Health Rule Violations by Type, Subtype and summarized by Severity in all Controllers, Applications and Tiers. 

Columns | Rows | Values | Filters
-- | -- | -- | --
 | LoginType | | | 
 | UserName | | | 
 | | Controller | | 
 | | Action | | 
 | | EntityType | | 
 | | EntityName | | 
 | | | EntityID (Count) | 

Example report showing list of all Audit events broken down by type of Entity and types of logins:

![](../blob/master/docs/reports/EventsAndHealthRuleViolations/8.AuditEvents.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/EventsAndHealthRuleViolations/8.AuditEvents.Type.png?raw=true)

# 8.Audit Events.Timeline
This sheet uses data in 7.Audit Events sheet as source for pivot table to enable summary reporting and ad-hoc drill-down.

Default configuration provides per-minute summary of events by Severity, Type and SubType. 

Columns | Rows | Values | Filters
-- | -- | -- | --
 | Action | | | 
 | EntityType | | | 
 | EntityName | | | 
 | | Occurred | | 
 | | | EntityID (Count) | 
 | | | | UserName

In this example, we are showing comparisons between various times of the report, broken down by types of Audit Events:
 
![](../blob/master/docs/reports/EventsAndHealthRuleViolations/7.AuditEvents.Type.png?raw=true)
[Full Size](../blob/master/docs/reports/EventsAndHealthRuleViolations/7.AuditEvents.Type.png?raw=true)

# 9.Notifications
This sheet lists all Notifications that are currently displayed in upper-right hand corner of the Controller.

The format of the table is the same as [5.Events](#5events).