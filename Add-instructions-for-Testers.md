When using Pickle to execute a script manually or when exporting a script as a spreadsheet, instructions (not test steps) for the tester can be included. When executed outside of Pickle, they will be ignored!

Instructions could be notes on the testing or pre-requisite confirmations.

# What does it do?

When an instruction is placed in a script, the tester is notified.
*  In the spreadsheet, a prominent row is inserted in the script.
*  If the script is executed Pickle, the tester is forced to acknowledge the instruction.

# Syntax
The syntax is simple. Pickle extends the behat comment structure to ass the command ```#instruction:```. Anything on the line following this comment structure will be treated as an instruction for the tester.

For example:
``` Gherkin
#instruction: Follow these instructions…
Given a local administrator named "Greg"
```

 If the script is executed Pickle, this will display the instructions in a window as illustrated below.

![Pickle TS Logo](https://thinkingengine.marescal.co.uk/images/pickle-instructions.PNG)

# Multi Line Instructions
You can add multiple instructions by inserting the comments on sequential lines. For example:

``` Gherkin
#instruction: This is line 1 of the instructions
#instruction: This is line 2 of the instructions
Given a local administrator named "Greg"
```

This would display the following:

![Pickle TS Logo](https://thinkingengine.marescal.co.uk/images/pickle-instructions-ml.PNG)


These instructions are attached to the testing step below. They cannot be attached to a feature and will be ignored if placed after a scenario's last step.