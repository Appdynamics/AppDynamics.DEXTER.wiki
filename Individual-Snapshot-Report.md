# Overview
Individual Snapshot report provides information about Snapshot, Segments, Exit Calls, traversed Service Endpoints and Business Data for single Snapshot.

Individual Snapshot report is produced when:
* Job file included at least one APM application [Target.Type](Job-File#type-string)=`APM`
* Metadata is extracted via [Input.DetectedEntities](Job-File#detectedentities-boolean)=`true`
* Snapshots are extracted via [Input.Snapshots](Job-File#snapshots-boolean)=`true`
* At least one Snapshot ID is specified via [Input.SnapshotSelectionCriteria.RequestIDs](Job-File#TODO)
* Report is requested via [Output.IndividualSnapshots](Job-File#snapshots-boolean-1)=`true`

OR

* Previous Extract is available
* Application is invoked with the [--request-ids and --report-folder](Command-Line-Parameters#-i---request-ids-individual-snapshots-mandatory-array-of-strings)

# Report File Locations
Individual Snapshot report has the following file name:

    Report\Snapshot.<Controller>.<Application>.<Tier>.<Business Transaction>.<RequestID>.xlsx

For example:

    Snapshot.dev.demo.appdynamics.com-ECommerce.6-ECommerce-Se.15-Checkout.376993-5d39285e-1ebf-49fc-9716-b5bd0ef4f43d.xlsx

# Report Contents
This report contents are identical to [Snapshots](Snapshots-Report) and [Snapshots Method Calls](Snapshot-Method-Calls-Report) reports, except it only contains data for single snapshot.
