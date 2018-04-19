# Walkthrough
If you are new to AppDynamics DEXTER and want to learn, consider reading through [Walkthrough](Getting-Started-Walkthrough).

# Using DEXTER
Specify data to operate on with [Job File](Job-File).

Review some of the [Job File Examples](Job-File-Examples).

Understand default and add your own [Metric Sets](Metric-Sets) to extract metrics.

Review all available in [Command Line Parameters](Command-Line-Parameters).

Understand execution sequence in [Phases and Job Steps](Phases-and-Job-Steps). You can stop the job and [Restart Job From Specific Step](Restart-Job-From-Specific-Step).

Understand [Durations of Job Steps](Durations-of-Job-Steps).

# Controller Impact
The number of parallel threads used in each of the extraction steps has been arrived by experimentation and is designed to emulate moderate, but not excessive load from the users. 

Metadata, Configuration, Event and Metric extractions provide fairly negligible impact on the Controller. Snapshots are considerably more expensive and can be slow. 

Avoid running multiple AppDynamics DEXTER extracts against the same Controller because the load is multiplied.

# Getting Support
Support is provided by the author. Contact me via GitHub or at "daniel.odievich at appdynamics.com"

Please provide your job file and include your [Log Files](Find-Log-Files).

# Future Roadmap
Here are the things I am considering to add to future versions of AppDynamics DEXTER:
* Server Visibility metadata and metrics
* End User Monitoring metadata and maybe metrics
* Dashboards metadata
* Controller Audit log, when that API catches up with good data
* User, Group and Role configuration
* Configuration comparison report of the selected dataset (like https://github.com/Appdynamics/ConfigurationComparer only better)
* Compare releases report

