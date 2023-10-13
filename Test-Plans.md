# What are test plans?

In Pickle, test plans allow a number of scripts to be synchronised into one execution.  This could be to create a sequence of execution, but it could also create a branching script based on the success of a previous script of the data produced from a previous script.

# How does it work?
Firstly, you need your individual test scripts prepared. You can then create a new test plan (see below) and use the visual editor to define your test plan.

![test Plan Editor](https://thinkingengine.marescal.co.uk/images/testplaneditor.PNG)

# Creating a test plan

1. In the project explorer window, right-click on the **test Plans** folder.
2. Select "Create Test Plan"
3. The test plan will open in the editor.

# Test Plan Features

The diagram below illustrates the key features of the test plan editor.

![Test PLan Features](https://thinkingengine.marescal.co.uk/images/TestPlanGuides_1.PNG)

* Test Plan Tools
   * Add/Remove Scripts
   * Validate the test plan
   * Execute the test plan
   * Zoom controls
   * Refresh the test plan view and layout.
* The panel to the right of the editor allows you to configure the currently selected script.
   * You can select the type of script to execute.
      * Pickle - Execute a pickle script
      * Behat - Execut a Behat Script
      * Command - Execute a command line
   * You can select a script/command and give the script a meaningful name.
   * You can select to inherit dynamic data (variables) from the previous script.  **Pickle Scripts Only**
   * You can define conditional criteria for the execution of the script (creating branching).
   * You can select the browser in which to execute a script. **Pickle Scripts Only**

# Dynamic Data

**Pickle Scripts Only**

Each script can inherit the shared data of the previous script (and their predecessors the parent script has inherited).  If this is not enabled, the script will run in isolation.

# Execution Conditions
There are five options:
*  None - No condition
* If Parent Passes - Only executes if the parent script passes.
* If Parent Fails - Only executes if the parent script fails. Ideal for cleanup scripts.
* If parent output matches - The results of the command or script are evaluated for a regular expression.
* If shared data matches - It allows you to specify a logical evaluation against the variables from the parent script.  For example: ```{itemCount}=20```

# Branching

Adding child scripts to a parent creates branching.  If there is more than one branch with the same condition, the test plan will indicate an error.

It is possible to create several branches from a parent as long as each has a distinct condition.

## Default Child Branch
You must have a child script that has no condition.  This will be used when no conditions are matched.

# Script Node Display
The diagram below illustrates the visual indications within the visual editor node:

![Test PLan Features](https://thinkingengine.marescal.co.uk/images/TestPlanGuides_2.PNG)
