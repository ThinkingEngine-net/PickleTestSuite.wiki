# Inserting Scripts/Snippets into your script
Pickle TS allows you to dynamically insert script snippets from a separate file. The file is inserted when the script is executed.

This mechanism is useful for creating shared snippets used in several scripts (for example, a login or pre-seeding a script with parameters).  This simplifies the maintenance and correction of errors.

It does not allow for conditional insertion or control of flow. To achieve this, you would use test plans.

# How?
To complete this use the following command/comment within your script:
``` Gherkin
#Execute:<relative path to script snippet>
```

The following example would insert a script called ```UnitTest-#8-snippet.feature``` in the same folder as the script being executed.

``` Gherkin
#Execute:UnitTest-#8-snippet.feature
```

# Is a snippet script different to a normal gherkin script? 

Yes and No 8-), a snippet script does not have to contain any feature or other declarations.  It therefore can just contain the statements to be executed. 

# Insert Raw statement into a Scenario

In the example below the statements are "raw" and are inserted into a scenario.  If they were inserted anywhere else, they would "break" the execution.

**UnitTest-#8-snippet.feature**
``` Gherkin
Given I record 100 into {VarExt}
```

## Example
Using the script snippet file above, the following script inserts the above command into the script.

**UnitTest-#8.feature**
``` Gherkin
## Unit Test - Script insert Tests

Feature: Insert an invalid script!

  Scenario: Embed Script (no Path - relative)
    Given I record 2 into {Var2}
    #Execute:UnitTest-#8-snippet.feature
    And I calculate "{Var2}+{VarExt}" and store it to {Answer2}
    Then {Answer2} equals 102

```
The final script would look like:

``` Gherkin
## Unit Test - Script insert Tests

Feature: Insert an invalid script!

  Scenario: Embed Script (no Path - relative)
    Given I record 2 into {Var2}
    Given I record 100 into {VarExt}
    And I calculate "{Var2}+{VarExt}" and store it to {Answer2}
    Then {Answer2} equals 102

```
The script would be successful.

# Inserting a complete and tested script

You can also insert a tested script into Pickle TS.  It will disable any feature statement to reduce the risk of the execution breaking. For example, the following script inserts a second working script.


**math-a.feature**
``` Gherkin
Feature: Insert a script

  Scenario: Embed Script (no Path - relative)
    Given I record 2 into {Var1}
    And I record 2 into {Var1}
    And I calculate "{Var1}+{Var2}" into {ans1}

#Execute:math-b.feature

```

Script inserted:

**math-b.feature**
``` Gherkin

  Scenario: Embed Script (no Path - relative)
    Given I record 3 into {Var1}
    And I record 4 into {Var1}
    And I calculate "{Var1}+{Var2}" into {ans2}

#Execute:math-b.feature

```

The final script would look something like:

``` Gherkin
Feature: Insert a script

  Scenario: Embed Script (no Path - relative)
    Given I record 2 into {Var1}
    And I record 2 into {Var1}
    And I calculate "{Var1}+{Var2}" into {ans1}

  #!execRemoved!# Scenario: Embed Script (no Path - relative)
    Given I record 3 into {Var1}
    And I record 4 into {Var1}
    And I calculate "{Var1}+{Var2}" into {ans2}
```