# Command Line Execution
Pickle TS provides a command line for the execution of individual scripts and test plans.

# Warning
There is a risk that any inputs/user interactions (e.g. unknown statements) will be shown and either cause an error or lock the UI and execution. Therefore, you should ensure your scripts don't require user interaction unless that is the deliberate purpose.

# What if errors occur?

If an error in compilation or execution occurs and can not be managed, the test script will fail, and the error will be written to the output file specified when executing the command.

### Executing a Script 

The command structure for executing a script is:

``` command
pickle.exe execute:<script file name> output:<report output file name (text)>
```

**Parameters**
  * <color #00a2e8><script file name></color> - The name of the test script to execute - it can be relative to the pickle exe or an absolute path.
  * <color #00a2e8><report output file name (text)></color> - The name of the out put file for the text test report.


== Example ==
<code dos>
pickle.exe execute:"C:\my tests\script1.feature" output:"c:\my tests\reports\script1.txt"
</code>

The above will compile the script and execute it if there are no errors. 

It will output 3 files if no execution errors occur (testing errors should not affect this):
  - c:\my tests\reports\script1.txt - Contains the plain text test report.
  - c:\my tests\reports\script1.txt.rft - contains a rich text version of the report.
  - c:\my tests\reports\script1.txt.html - contains an HTML version of the report.

if only the txt file is created, it is likely there has been an error.

=== Executing a test Plan===

The command structure for executing a script is:

<code dos>
pickle.exe execute:<project folder> testplan:<test plan name> output:<report output file name (text)>
</code>

**Parameters**
  * <color #00a2e8><project folder></color> - The folder name of the project containing the testplan - it can be relative to the pickle exe or an absolute path.
  * <color #00a2e8><report output file name (text)></color> - The name of the out put file for the text test report.
  * <color #00a2e8><test plan name></color> - The name of the test plan to execute (can be found in the project explorer.


== Example ==
<code dos>
pickle.exe execute:"C:\my tests\" output:"c:\my tests\reports\project1.txt" testplan:"My Fiorst Test Plan"
</code>

The above will compile the test plan and execute it if there are no errors. 


For each test script executed in the test plan, It will output 3 files if no execution errors occur (testing errors should not affect this):
  - c:\my tests\reports\project1-000.txt - Contains the plain text test report.
  - c:\my tests\reports\project1-000.rft - contains a rich text version of the report.
  - c:\my tests\reports\project1-000.html - contains an HTML version of the report.

if only the txt file is created, it is likely there has been an error. 

The 3 digits trailing the filename will be incremented for each script. Therefore the second script executed would have a file report name of "project1-001". 

Test reports are output in the order they are executed.
