AppDynamics DEXTER is controlled via command-line parameters

# -j / --jobfile (Mandatory File Path)
Specifies job file to process. Can be relative or absolute

`-j .\JobFiles\demo1ECommerce.json`

Specifies that demo1ECommerce.json job file should be loaded from JobFiles subdirectory relative to the current directory

`-j "C:\appdynamics\AppDynamics.DEXTER\JobFiles\demo1ECommerce.json"`

Specifies absolute path to the job file

# -r / --restart (Optional Boolean) 
Specifies that the job should be restarted from scratch

# -o / --outputfolder (Optional Folder Path) 
Specifies where to store intermediate and final report files

Set this to be at the root of the drive to avoid problems with path length

If not specified:
* `"C:\AppD.Dexter.Out"` is assumed on Windows
* `"%HOME%\AppD.Dexter.Out"` is assumed on Mac and Linux

`-o c:\out`

Specifies that output should be directed to C:\out

`-o \\some\network\share`

Specifies that output should be directed to the network share

`--output out`

Specifies that output should be directed to "out" folder in local directory. Not recommended

# -s / --sequential (Optional Boolean) 

Specifies that some extraction and processing are to be done by single thread instead of multi-threaded. See [Phases-and-Job-Steps](Phases-and-Job-Steps) for which job steps this affects

If not specified, assumed false and execution will be parallel

# -v / --skipversioncheck (Optional Boolean) 

Specifies that that version check against GitHub releases area is to be skipped. 

If not specified, assumed false and check will be performed

# --help
Displays help screen