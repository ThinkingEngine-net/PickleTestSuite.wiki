# Using Javascript in Automation

**Warning**: Executing and using JavaScript in a browser may break the page/application being tested and invalidate any further testing.  Ensure your code is isolated from the application.

Pickle supports the insertion and execution of Javascript in browser automation. 

# Basic Example

Assuming we have a local JavaScirpt file called test.js:

``` Javascript
pickleTestObj = new function(){
  this.isTrue=true;
  this.isFalse = false;
  this.isAny = false;
}
```

I could use the following script to insert and integrate it:

``` Gherkin
@JavaScript @scripts
Scenario: Web Automation - Basic Test
    Given I go to "http://thinkingengine.net/unittest/AutomUnitTest.html"
    And I run the local JavaScript file "%scriptpath%\unittests\test.js"
    And I run the JavaScript command "pickleTestObj.isAny=true;"
    Then the JavaScript function "pickleTestObj.isTrue;" returns true
    Then the JavaScript function "pickleTestObj.isFalse;" returns false
    Then the JavaScript function "pickleTestObj.isAny;" returns true
```

# Auto Loading Scripts 

Pickle will automatically load the default JavaScript file if it exists.  This means you do not have to load the script by a statement.

The default javascript file is always relative to the current test script being executed and should be located in a folder called "js" and called "features.js".

For example, if the script was located as '''"c:\myScripts\regression.feature"''', the autoload javascript file would have to be located as "c:\myScripts**\js\features.js**".

The autoload feature is **fragile** because modern web applications don't require the script to navigate to new pages but rather either navigate themselves or dynamically load the data onto a current page.  Pickle provides a method for resolving this.  If you provide the following configuration in the scripts JSON file, Pickle TS will check on each web command that the script is loaded.  The cost is latency (slower scripts) because it has to find the JavaScript command to verify.

``` JSON
{
"forceScriptLoad": true,
}
```
It can also be enabled on the config screen:

![Force JavaScript to Load Window](https://thinkingengine.marescal.co.uk/images/forcejavascriptload.png)
{{:wiki:pickle:supported_statements:forcejavascriptload.png?nolink&400|}}
===== Accessing - Test Scipt Variable =====

Pickle maintains a JavaScript global variable called <color #ff7f27>$PickleTS</color>. This variable provides access to TestScript variables/fields via it's <color #ff7f27>vars</color> array.

==== Syntax ====

<code javascript>
$PickleTS.vars["<field>"]
</code>
<alert type="info">When specifying the field remove the curly braces ("{" & "}")</alert>

===== Accessing the Last Web Element =====

You can access the last web element used or identified in a gherkin script command.

Pickle maintains a JavaSciprt global variable called <color #ff7f27>$PickleTS</color>. This variable provides access to the last wenbelment via it's <color #ff7f27>lastElement</color> property.

==== Syntax ====

<code javascript>
$PickleTS.lastelement
</code>
<alert type="info">It can return null if the page has chnage and now element has been searched for/used.</alert>

===== Storing JavaScript data in a Pickle Variable =====

You can use the following statement to retrieve data from JavaScript and store it in a variable.

<code>
Given I record the result of the JavaScript function "<JSCommand>" to {field}
</code>

===== Advanced Example =====

The example below illustrates the use of pickle data fields in JavaScript.

==== Gherkin Script ====
If I execute the following script:
<code>
Feature: Test JavaScript Variables

@JavaScript
  Scenario: Unit Test Script
    Given I go to "http://thinkingengine.net/unittest/AutomUnitTest.html"
    Given I should see an "[ByTag]h1" element
    Given I record a unique value to {myfield1}
    Given I record a unique value to {myfield2}
    Given I run the JavaScript command "true;"
    And I record the result of the JavaScript function "$PickleTS.vars['myfield1']" to {jsField}
</code>

==== Browser Console Output ====
The browsers debug console shows the data created automatically:

{{:wiki:pickle:supported_statements:scriptvars.png?nolink&800|}}

==== Test Output ====
The Resulting Test Output will be:
<code>
Summary
Status:Passed
Failed:0
Passed:1
Total Cases:1

Test Cases

Scenario: Unit Test Script
## Status:Passed
Given I go to "http://thinkingengine.net/unittest/AutomUnitTest.html" ## [Passed]
## Notes: Navigated to {http://thinkingengine.net/unittest/AutomUnitTest.html}.
## Execution Method: AutoWeb
Given I should see an "[ByTag]h1" element ## [Passed]
## Notes: element exists. 
## Execution Method: AutoWeb
Given I record a unique value to {myfield1} ## [Passed]
## Notes: Created unique Id.  Updated {myfield1} = 201906081053506116981
## Execution Method: Calculated
Given I record a unique value to {myfield2} ## [Passed]
## Notes: Created unique Id.  Updated {myfield2} = 201906081053506227439
## Execution Method: Calculated
Given I run the JavaScript command "true;" ## [Passed]
## Notes: Script Executed.
## Execution Method: AutoWeb
And I record the result of the JavaScript function "$PickleTS.vars['myfield1']" to {jsField} ## [Passed]
## Notes: Script Executed and result stored. Updated {jsField} = 201906081053506116981
## Execution Method: AutoWeb

Dynamic Data (Variables)

3 variables declared.

------ Begin Variable List ------
---------------------------------------------------------------------------------------
| myfield1                                 | 201906081053506116981                    |
| myfield2                                 | 201906081053506227439                    |
| jsField                                  | 201906081053506116981                    |
---------------------------------------------------------------------------------------
------ End Variable List ------

</code>

===== Defining Custom Gherkin Statements =====

It is possible to extend the gherkin statement via JavaScript. Important notes:

  * Standard statement will take precedent - i.e. if you use an identical statement to those build into Pickle, it will be ignored.
  * The statement must be declared in a very specific format - see below.
  * The receiving JavaScript function must be structured correctly.

==== Statement Scope ====
The definition of statements is controlled by scope and access to a given statement is dependant on that scope.

=== Pickle Statements==
Pickle internal statements are **globally accessible** and can be used in **all pickle scrip**t.  The accessibility can be affected by a scenario's tag (for example a web automation statement will become manual if the scenario does not have the @javascript tag.

=== Statements in Autoloaded Javascript ===
These custom statements are available within **all scenarios for a specific script**. If the next script (only applicable to test plans) does not have an autoload script, the previous custom statement will not be available.

===Scripts inserted by Statemen===
Scripts that are inserted using [<color #ff7f27>Given I run the local JavaScript file "Filename"</color>] statement will be available form the point the statement is executed and **will only be available during that scenario**.

===Scope Summary===
  * <color #00a2e8>Pickle Statements : Global</color>
     * <color #ff7f27>Test Plan</color>
        * <color #ff7f27>Test Script/Feature</color>
        * <color #00a2e8>Autoloaded Script : Feature</color>
           * <color #ff7f27>Test Scenario</color>
           * <color #00a2e8>Statement laoded Script : scenario</color>
==== Defining a custom statement ====
To define a custom statement, you add a structured comment, anywhere within the script.  It's good practice to add the comment above the function it calls but this is not mandatory.

Essentially you create a comment that defines the function to call when the statement expression is matched.  It calls that function providing the parameters captured and the web element found (if applicable).  In return, the function returns the outcome of the statement.

Example:
<code javascript>
//Pickle Statement: $pickleTSCustomStatements.CustomStatement1 =  Given I capture (.*) and (.*)
	CustomStatement1 : function(capturedElement, Capturedvalues)
	{
		this.ele=capturedElement;
		this.params=Capturedvalues;
		
		return "{success: true, message:'ok'}";
	}
</code>

===Comment Structure===

**Syntax**

<color #22b14c>%%/%%%%/%%Pickle Statement:</color> <color #ed1c24><JSFunction></color> = <color #ff7f27><Statement Regex></color>


**Use**

The definition is created prefixed as a single line JavaScript comment followed by the keyword Pickle Statement: (<color #22b14c>Pickle Statement:</color>).


The comment then indicated the <color #ed1c24>function</color> in your JavaScript that will be used to process the statement. This is followed by an equals (=) sign.

The remainder of the comment defines the <color #ff7f27>[[https://www.regular-expressions.info/quickstart.html|regular expression]]</color> uses to define the Gherkin Statement.


**Example**

Taking the example comment above:

<color #22b14c>%%/%%%%/%%Pickle Statement:</color> <color #ed1c24>$pickleTSCustomStatements.CustomStatement1</color> = <color #ff7f27>Given I capture (.*) and (.*)</color>

===Specifying that a statement needs a web element===

It is possible to indicate that one of the parameters captured in the gherkin [[https://www.regular-expressions.info/quickstart.html|regular expression]] statement are search criteria for a web page element.  When found, it will use the standard search syntax used by other automation statements pickle (ByName, ByID, etc) to find the element.

To do this set the criteria of one of the regular expression [[https://www.regular-expressions.info/brackets.html|capture groups]] to "WebElement".

For example, in the statement above we can change it to capture a web element:

<color #22b14c>%%/%%%%/%%Pickle Statement:</color> <color #ed1c24>$pickleTSCustomStatements.CustomStatement1</color> = <color #ff7f27>Given I capture "**<color #00a2e8>(webelement)</color>**" and (.*)</color>

===Defining the JavaScript Function ===

The functions being called by pickle must be defined to receive two parameters:

<code javascript>
function(webElement, capturedParameters)
</code>

The function __**must**__ return a <color #00a2e8>string</color> that containsthe specificJSON Structure below:

<code JavaScript>
{success=<bool> , Message='Message'}
</code>

<alert type="warning">Do not return the JSON object - return the string representation.  For example returning a string containing "{success=true, message='It Worked!'}" would be valid.</alert>

==Function Parameters==
<code javascript>
function(webElement, capturedParameters)
</code>

  * **webElement** - If a  web element has been matched, the Reference to the JavaScirpt Object for the element will be provided.  Could be null.
  * **capturedParameters** - A string array listing all the parameters captured during the evaluation of the expression. The first element [0] contains the statement that was matched in its entirety.
Example: {{:wiki:pickle:supported_statements:jscustomestatementparams1.png?nolink&400|}}

==== Custom statements Example ====
In the following example, we autoload a javascript file that defines custom statements for a test script. The third function has an error in its statement declaration (deliberately).

=== The JavaScrip Function ===
The following code declares 3 Gherking Statements (the third has an error).

<code JavaScript>
$pickleTSCustomStatements= {
	ele:null,
	params:null,


	//Pickle Statement: $pickleTSCustomStatements.CustomStatement1 =  Given I capture (.*) and (.*)
	CustomStatement1 : function(capturedElement, Capturedvalues)
	{
		this.ele=capturedElement;
		this.params=Capturedvalues;
		
		return "{success: true, message:'ok'}";
	},

	//Pickle Statement: $pickleTSCustomStatements.CustomStatement2 =  Given I find element "(WebElement)" and capture (.*)
	CustomStatement2 : function(capturedElement, Capturedvalues)
	{
		this.ele=capturedElement;
		this.params=Capturedvalues;
		return "{success: false, message:'Broken'}";
	},
	
	//Pickle Statement: $pickleTSCustomStatements.CustomStatement3 =  Given I find element "(WebElement)" and capture (*.)
	//Defintion above has a syntax error (*. should be .*)
	CustomStatement3 : function(capturedElement, Capturedvalues)
	{
		this.ele=capturedElement;
		this.params=Capturedvalues;
		return "{success: false, message:'Broken'}";
	}
}
</code>

===The Test Script ===

<code>
Feature: Test JavaScript Variables

@JavaScript
  Scenario: Unit Test Script
    Given I go to "http://thinkingengine.net/unittest/AutomUnitTest.html"
    Given I capture 10 and 20
    Given I find element "[ByTag]h1" and capture 33
</code>

===The browser console===

The output after statement 2 & 3 are executed:

{{:wiki:pickle:supported_statements:jscustomestatementparams2.png?nolink&600|}}

You can see that the second output's "ele" property now has the H1 element linked that was being searched for.

===Script Output===

The results will show as follows:

{{:wiki:pickle:supported_statements:jscustomestatementresults.png?nolink&600|}}

<alert type="info">The last statement fails because the function "$pickleTSCustomStatements.CustomStatement3" returns success as false - "{success: false, message:'Broken'}" </alert>

The report output will be:

<code>
Summary
Status:Failed
Failed:1
Passed:0
Total Cases:1

Test Cases

Scenario: Unit Test Script
## Status:Failed
Given I go to "http://thinkingengine.net/unittest/AutomUnitTest.html" ## [Passed]
## Notes: Navigated to {http://thinkingengine.net/unittest/AutomUnitTest.html}.
## Execution Method: AutoWeb
Given I capture 10 and 20 ## [Passed]
## Notes: CustomJS [$pickleTSCustomStatements.CustomStatement1] succeeded. = ok
## Execution Method: AutoWeb
Given I find element "[ByTag]h1" and capture 33 ## [Failed]
## Notes: CustomJS [$pickleTSCustomStatements.CustomStatement2] failed. = {success: false, message:'Broken'}
## Execution Method: AutoWeb

Dynamic Data (Variables)

No variables declared.

Custom JS Statement Errors

I find element "(.*)" and capture (*.) :: Calling [$pickleTSCustomStatements.CustomStatement3]
parsing "^\s*(?:Then|When|Given|And|But|then|when|given|and|but)\s+I find element "(.*)" and capture (*.)" - Quantifier {x,y} following nothing.
</code>

You will notice that the last section of the report highlights any issues it found when executing custom statements:

<color #00a2e8>**Custom JS Statement Errors**</color>

I find element "(.*)" and capture (*.) :: Calling [$pickleTSCustomStatements.CustomStatement3]
<color #7092be>parsing "^\s*(?:Then|When|Given|And|But|then|when|given|and|but)\s+I find element "(.*)" and capture (*.)" - Quantifier {x,y} following nothing.</color>


