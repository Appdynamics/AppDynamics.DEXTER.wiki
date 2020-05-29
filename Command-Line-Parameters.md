AppDynamics DEXTER is controlled via these command-line parameters.

# -j / --job-file (Mandatory File Path)
Specifies job file to process. Can be relative or absolute

On Windows: 

`-j .\JobFiles\demo1ECommerce.json`

On Linux or Mac: 

`-j ./JobFiles/demo1ECommerce.json`

Specifies that demo1ECommerce.json job file should be loaded from JobFiles subdirectory relative to the current directory

On Windows: 

`--job-file "C:\appdynamics\AppDynamics.DEXTER\JobFiles\demo1ECommerce.json"`

Specifies absolute path to the job file using longform version of the switch

# -n, --job-name
Job name to use instead of job name that would be automatically defined via --job-file parameter

# -d / --delete-previous-job-output (Optional Boolean) 
Specifies that the job should be restarted from scratch and any previous job results found in output folder be deleted.

# -o / --output-folder (Optional Folder Path) 
Specifies where to store intermediate and final report files

On Windows, set this to be close to the root of the drive to avoid problems with path length

If not specified:
* `"C:\AppD.Dexter.Out"` is assumed on Windows
* `"%HOME%\AppD.Dexter.Out"` is assumed on Mac and Linux

`-o c:\out`

Specifies that output should be directed to C:\out

`-o \\some\network\share`

Specifies that output should be directed to the network share

`--output-folder out`

Specifies that output should be directed to "out" folder in local directory using long form version of the switch

# -s / --sequential-processing (Optional Boolean) 
Specifies that some extraction and processing are to be done by single thread instead of multi-threaded. See [Phases-and-Job-Steps](Phases-and-Job-Steps) for which job steps this affects.

If not specified, assumed false and execution will be parallel

# -v / --skip-version-check (Optional Boolean) 
Specifies that that version check against GitHub releases area is to be skipped

If not specified, assumed false and check will be performed

# --help
Displays the help screen

# --version
Displays version