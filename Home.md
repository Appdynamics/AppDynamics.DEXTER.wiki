# Welcome to the AppDynamics.DEXTER wiki!

## Walkthrough
If you are new to AppDynamics DEXTER and want to learn, consider reading through [Walkthrough](Getting-Started-Walkthrough).

## Using DEXTER
Specify data to operate on with [Job File](Job-File).

Review some of the [Job File Examples](Job-File-Examples).

Understand default and add your own [Metric Sets](Metric-Sets) to extract metrics.

Review all available in [Command Line Parameters](Command-Line-Parameters).

Understand execution sequence in [Phases and Job Steps](Phases-and-Job-Steps). You can stop the job and [Restart Job From Specific Step](Restart-Job-From-Specific-Step).

Understand [Durations of Job Steps](Durations-of-Job-Steps).

## Getting Support
Support is provided by the author. Contact me via GitHub or at "daniel.odievich at appdynamics.com"

Please provide your job file and logs from `/logs` subfolder.

DEXTER generates bunch of logs in the `\logs` subfolder to the executable

There are 3 log files:

Log file | Purpose
-- | -- 
AppDynamics.Dexter.Console.YYYY-MM-DD.log | Logs what is output to Console window
AppDynamics.Dexter.Controller.YYYY-MM-DD.log | Logs duration and detail of all HTTP calls to the Controller 
AppDynamics.Dexter.Main.YYYY-MM-DD.log | Logs main application activity

Log configuration is in NLog format managed by NLog.config.
Logs will roll over every day and after reaching size of 50MB.



## Future Roadmap
Here are the things I am considering to add to future versions of AppDynamics DEXTER:
* Server Visibility metadata and metrics
* End User Monitoring metadata and maybe metrics
* Dashboards metadata
* Controller Audit log, when that API catches up with good data
* User, Group and Role configuration
* Configuration comparison report of the selected dataset (like https://github.com/Appdynamics/ConfigurationComparer only better)
* Compare releases report

