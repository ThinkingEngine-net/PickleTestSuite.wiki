## C# Gherkin Plugins for Pickle Test Suite
From Version 1.16.0.0, Pickle TS supports the extension of Gherkin Statement via plugins.

### What does it support?

* Custom gherkin statements
* Pass and Fail feedback on steps
* Statements included in editor intellisense.
* Access to the Pickle Web Automation Object (and raw selenium through it).
* Ability to query and write custom variables.

## The Basics

To create a simple library:
1. Create a windows .net class library (.Net 4.7.2).
2. Add references to the installed **Pickle.Core.dll** and **pickle.automation.dll**.
3. Add the "using" statements below.
4. Add **Selenium.Support** and **Selenium.WebDriver** for selenium (WebDriver.dll and Webdriver.Support.Dll). This is needed to use the raw selenium driver ((link)[https://www.automatetheplanet.com/selenium-webdriver-csharp-cheat-sheet/|autom.RawSeleniumDriver]).
   1. Create the class definition inheriting **pickle.core.PlugIn**.
   2. Change the name  declared for your plugin - **public Statements() : base("<color #ed1c24>My New Plugin</color>") { }**
   3. If you wish, you can add a configuration window - **public Statements() : base("My New Plugin",<color #ed1c24>new Form1()</color>) { }** 
   4. Create your override Init method (to register your methods).
   5. Code your methods.
   6. Code your registration calls.
   7. Compile
   8. Copy to the plugins sub-folder of Pickle App folder.
   9. Test.

==== How do I know it's loading correctly ====
  - It compiles.
  - You can see that it has loaded in the about screen.
  - Pickle reports not errors at startup.
  - When you use intellisense in a pickle script your statement appear.

==== Registering Methods/callbacks ====
=== Registering a new Gherkin Statement ===
In the classes **Init** method, use the **CustomGherkinStatements.CreateStatement()** method to register a new statement.

Format
<code c#>CustomGherkinStatements.CreateStatement(String StatementRegExp, 
         String StatementExmple, String HelpText, MatchedGherkingStatement MethodToCall)</code>

Parameters:
  * StatementRegExp - A string that specified the regexp for the statement.  If it is matched, the plugin method will be called. You should not include statement keywords (Given, Then, And, etc) because Pickle TS will manage this element.
  * StatementExample - This is the text that will be used in the editor intellisense - Always start with the keyword "Given".
  * HelpText - this text will appear in the description in intellisense.
  * MethodToCall - The method to call when StatementRegExp is matched. It must be declared with the format matching [[wiki:pickle:c-plugins:MatchedGherkinStatement|MatchedGherkinStatement]].

== The statement Processor: MatchedGherkingStatement Method Format ==

The format for the statement processor method is specific:

<code c#>
public static GherkinStatementResult MyMethod(DynamicTestData data,
          string statement, MatchCollection matches, Form Parent, 
          bool onlyCreateIfNotExist, ExecutionMethod method, WebDriver autom) 
</code>
 
Method Requirements
  * The method must be declared ad public and static.
  * It will be passed the dynamic data currently in the test ([[wiki:pickle:c-plugins:DynamicTestData]]).
  * It will be passed the raw Gherkin Statement.
  * It will be passed the regular expression [[https://docs.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.matchcollection?view=net-5.0|matchCollection]] that cause it to be selected.
  * It will pass a reference to the parent form (for UI integrations).
  * It will pass the onlyCreateIfNotExist flag to inform you if the script has instructed that variables should not be updated but only created. You should honour this request.
  * It will inform you of the execution method (autom - automation) in this case
  * It will provide access to the [[wiki:pickle:c-plugins:WebDriver]] via the autom object.
  * You must return a [[wiki:pickle:c-plugins:GherkinStatementResult]] object.

=== Registering a pre/post-test cycle (script) processor ===
You can declare methods to be called before a test script (cycle) is executed or after it has been completed. They are provided with full access to the test cycle (script), TestCase (scenario), test steps (statements). Post execution you also have access to all dynamic data ([[wiki:pickle:c-plugins:DynamicTestData]]) generated and results compiled at all levels.

The registration format is identical and requires you to register a method meeting the definition of [[wiki:pickle:c-plugins:PluginCycleMethodExecution]].

Format:
<code c#>
public void PreCyclePeak(testCycle tc)
{
}

public void PostCyclePeak(testCycle tc)
{
}
</code>

both receive a [[wiki:pickle:c-plugins:TestCycle]] object when called.

The registration command is identical with the exception of the method called:
<code c#>
Plugins.Manager.RegisterPreCycleMethod(PreCyclePeak);
Plugins.Manager.RegisterPostCycleMethod(PostCyclePeak);
</code>

====Example Script====

<code c#>
using pickle.core;
using System;
using System.Text.RegularExpressions;
using pickle.automation;
using System.Windows.Forms;

namespace picklePluginUnitTest
{
    public class Statements : pickle.core.PlugIn
    {
        public Statements() : base("My New Plugin",new Form1()) { }

        public override void init()
        {
            CustomGherkinStatements.CreateStatement("I unit test a PlugIn by storing a value to {(.+)}",
                    "Given I unit test a PlugIn by storing a value to {field}",
                    "Unit test that will intiave the var with the name of the PlugIn.", Statements.unitTestStatement);

            Plugins.Manager.RegisterPreCycleMethod(PreCyclePeak);
            Plugins.Manager.RegisterPostCycleMethod(PostCyclePeak);
        }

        public static GherkinStatementResult unitTestStatement(DynamicTestData data, string statement, MatchCollection matches, Form Parent, bool onlyCreateIfNotExist, ExecutionMethod method, WebDriver autom)
        {

            try
            {
                // -------  Error Management

                if (matches.Count != 1)
                {
                    return new GherkinStatementResult { success = false, matched = true, message = "Field Reading Error [a]", ExecuteVia = ExecutionMethod.Calculated };
                }

                if (matches[0].Groups.Count != 2)
                {
                    return new GherkinStatementResult { success = false, matched = true, message = "Field Reading Error [b]", ExecuteVia = ExecutionMethod.Calculated };
                }

                // ------ Read field

                string fld = matches[0].Groups[1].Value;


                data.update(fld, "UnitTest");

                return new GherkinStatementResult { success = true, matched = true, message = "Unit Test Successful", ExecuteVia = ExecutionMethod.Calculated };
            }
            catch (Exception exc)
            {
                return new GherkinStatementResult { success = true, matched = false, message = "UnitTest Error. " + exc.ToString(), ExecuteVia = ExecutionMethod.Calculated };
            }
        }

        public void PreCyclePeak(testCycle tc)
        {
            MessageBox.Show("Test Cycle '"+tc.text+"'starting");
            
        }

        public void PostCyclePeak(testCycle tc)
        {
            MessageBox.Show("Test Cycle Ended. "+tc.Passed+" Passed.");
           
        }


    }
    public class DoesNothing : pickle.core.PlugIn
    {
        public DoesNothing() : base("Does Nothing") { }
    }
}
</code>
