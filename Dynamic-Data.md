# Dynamic Statements Data Supported in Pickle Execution
Pickle Test Suite will automatically detect and execute certain Gherkin statements to assist in the execution of testing. This ability can be used to generate dynamic data during the execution of scripts.  Executing Dynamic Data statements creates a  temporary cache of most variables that can be used in:

* Other statements in the same scenario.
* Later scenarios in the same script.
* Across scripts in a test plan (configured in the test step editor).
* To decide which tests steps are executed in a test plan (test step evaluation criteria).

## Why?

The concept of Gherkin is that a test script is totally self-contained. **Whilst this is still the primary aim**, in the real world, test scripts will need to interact and gather data generate by systems for later test steps.

## How does it work?

During execution, when Pickle finds a statement it can help with, it will complete that step automatically.

Consider the scenario that you need to create a date of birth (randomly) for an individual.  You would typically write something like this:

``` Gherkin
Given that I enter a date of birth in the DOB field
Then I confirm that the DOB Field contains a date of birth
```

It would work but does not specifically validate the actual input because it cannot be stored in the script. Pickle provides standard syntax to help with that situation:

``` Gherkin
Given I select a date between "1 Jan 1940" and "31 Dec 2000" then record it to {All-DOB}
Then I confirm that the DOB Field contains {All-DOB}
```

When Pickle encounters these statements:
* Pickle generates a random date between the specified dates automatically and passes the step (with a relevant comment).
* Pickle displays step 2 to the tester with {All-DOB} replaced with the generated date and asks for the tester to manually confirm it is correct.

For example, if the date generated was 22 March 1974, the statement the tester is asked to execute would be parsed as:

``` Gherkin
Then I confirm that the DOB Field contains 22 March 1974
```

**Note:** The syntax is designed so that it can be interpreted by a tester directly if not executed in Pickle.

## Overwrite Data?

By default Pickle will overwrite the current data when it encounters a statement that stores new data.  This can be avoided by post-pending ```(if it does not exist)``` to any statement. For example:

``` Cherkin
Given I select a date between "1 Jan 1940" and "31 Dec 2000" then record it to {All-DOB} (if it does not exist)
```

The field {All-DOB} will only be updated if it does not exist. This approach is extremely useful when chaining scripts together within a test plan.

## Predefining data in the script?

You can use the ```#define:``` statement to configure variables without having to use gherkins statements/ During execution, when Pickle finds a ```#define:``` directive, it configures the scenario with the defined variable. If the variables are declared at the Feature level, they will be added to the first scenario.

### Syntax

``` Gherkin
#define: My Variable = 22
```

This would create a variable called ```My Variable``` and set its value to 22.

## Scope and Data

Data is created and updated dynamically at the point the statement is reached. It then exists and is usable in any subsequent scenarios. For example:

``` Gherkin

  Scenario: Field does not exist (too early)
    Given I display {All-id}
    Then it will not work because it does not exist yet

  Scenario: Generate ID
    Then I record a unique value to {All-id}
    Then I enter the ID into a field
  
  Scenario: Data Traverses Scenario's
    Given that I can see the following id : {All-id}
    And I can see the ID string "{All-id}"
    Then the above will work because the data is created in the previous scenario
```

## Protecting/Hiding data in the script?

**Added in 1.17.0.0</alert>**
You can use the ```#protect:` statement to hide variable data in the test output/reports. This allows you to hide sensitive data (e.g. passwords).

**Added in 1.12.0.0**
You can use the ```#obsfuscated:``` statement to hide variable data in the script and output/reports. This allows you to hide sensitive data (e.g. passwords).  It uses obfuscation (it can be converted in the edit menu) to help obscure the data.  It is **not secure** and just helps hide the data.  Any string in the script can be reverse engineered using the same function in the edit menu.

### Syntax 
``` Gherkin
#protext: MyVariable
```

This would hide the final output from "MyVariable".

### Example

``` Gherkin

  Scenario: Protected
    #protect: varProtect
    #define: varDef = A
    #define: varProtect=should not see this
    Given "{varDef}" equals "A"
    Given "{varProtect}" equals "should not see this"
    Given "{varProtect}-{varProtect}-{varDef}" equals "should not see this-should not see this-A"
    Given I record "{varProtect}" into {newvar}
    
```

Running the report produced the following output:

```
Scenario: Protected
## Status:Passed
Given "A" equals "A" ## [Passed]
## Notes: Values match.
## Execution Method: Calculated
Given "#-*******************-#" equals "#-*******************-#" ## [Passed]
## Notes: Values match.
## Execution Method: Calculated
Given "#-*******************-#-#-*******************-#-A" equals "#-*******************-#-#-*******************-#-A" ## [Passed]
## Notes: Values match.
## Execution Method: Calculated
Given I record "#-*******************-#" into {newvar} ## [Passed]
## Notes: Input Captured.  Updated {newvar} = #-*******************-#
## Execution Method: Calculated

Dynamic Data (Variables)

11 variables declared.

------ Begin Variable List ------
--------------------------------------------------------------------------------------------------------------
| varProtect                               | #-*******************-#                  | Protected            |
| varDef                                   | A                                        |                      |
| newvar                                   | should not see this                      |                      |
--------------------------------------------------------------------------------------------------------------
------ End Variable List ------
```

The data stored in the variable is replaces with "#-*******************-#" when output.  **Note:** The no. of *'s matches the number of characters in the data hidden.

## Disabling Protection

You can globally disable the protect/hide function when configuring the execution.  To do this check the "Debug" option:

![Force JavaScript to Load Window](https://thinkingengine.marescal.co.uk/images/debug.png)

You can also configure it in the [[wiki:pickle:sautomconfig|JSON Config Script]]:

<code javascript>
{
  "debug": false
}
</code>

==Audit and Reporting

Auditing the data recorded/generated is a key element of this functionality. It is audited in 3 ways:
  * When data is recorded/generated, the comment in the test step records what has been recorded.
  * When a step uses data previously generated, the step is updated to include that data.  This ensures there is no ambiguity.
  * The end-of-execution report, displays the above two items and provided a summary of all generated data (in its final state) at the bottom. 

==Can these steps fail?

The short answer is yes.  They generally fail for only a few reasons:
  - The parameter data is invalid (e.g. you enter an invalid date where a date is required).
  - Where the statement requires user input, the tester cancels that input.
  - A fault in Pickle (we have tested it but ...) 8-O m(

When an error occurs
  - an error message is shown to the tester.
  - the step is automatically failed
  - the error/issue is recorded to the comment for that step.
  - The standard Pickle workflow is followed (i.e. the tester will be asked if they wish to fail the whole scenario).



