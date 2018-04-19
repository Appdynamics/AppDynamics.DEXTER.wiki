AppDynamics DEXTER is controlled via command-line parameters

Parameter | Datatype | Purpose | Example Value
-- | -- | -- | --
-j / --jobfile | String Path | Specifies job file to process<br/><br/>Mandatory<br/><br/>Can be relative or absolute| -j .\JobFiles\demo1ECommerce.json<br/><br/>Specifies that demo1ECommerce.json job file should be loaded from JobFiles subdirectory relative to the current directory<br/><br/>-j "C:\appdynamics\AppDynamics.DEXTER\JobFiles\demo1ECommerce.json"<br/><br/>Specifies absolute path to the job file
-r / --restart  | Boolean | Specifies that the job should be restarted from scratch | 
-o / --outputfolder | String Path | Specifies where to store intermediate and final report files | Optional<br/><br/>
If not specified, "C:\AppD.Dexter.Out" is assumed on Windows and "%HOME%\AppD.Dexter.Out" is assumed on Mac and Linux<br/><br/>Recommend you set this to be at the root of the drive to avoid problems with path length<br/><br/>-o c:\out
Specifies that output should be directed to C:\out

-o \\some\network\share
Specifies that output should be directed to the network share

--output out
Specifies that output should be directed to "out" folder in local directory. Not recommended

-s
--sequential | Boolean | Specifies that data extraction for snapshots and some report processing generation are to be done by single thread
Optional
If not specified, assumed false and execution will be parallel | 
--help | None | Displays help screen | 
