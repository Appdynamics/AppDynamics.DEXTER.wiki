# Phases
AppDynamics DEXTER has 4 phases:
* Input Validation phase, where job file is validated, list of Applications filtered, and time ranges expanded
* Extraction phase, where data is retrieved from Controller(s) and Application(s)
* Indexing phase, where data is converted into intermediate format (mostly CSV files)
* Reporting phase, where reports are generated

The phases run sequentially. The phases are broken out into multiple steps, also ran in certain sequence. Some steps run multiple threads in parallel to speed things up.

# Extract Phase

# Index Phase

# Report Phase