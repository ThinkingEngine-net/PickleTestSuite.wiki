When using pickle to manually execute a behat script or when exporting a script as a spreadsheet, instructions (not test steps) for the tester can be included. When executed in Behat or any other tool, they will be ignored!

Instructions could be notes on the testing or pre-requisite confirmations.

The script looks similar to:

 

## What does it do?
When an instruction is placed in a script the tester is notified.

In the spreadsheet, a prominent row is inserted in the script.



If the script is executed manually in Pickle, the tester is forced to acknowledge the instruction.



### Syntax
The syntax is simple. Pickle extends the behat comment structure to ass the command #instruction: . Anything on the line following this comment structure will be treated as an instruction for the tester.

For example:

#instruction: Follow these instructions…
This would display the instructions described in the screens shown above.

### Multi Line Instructions
You can add multiple instructions by inserting the comments on sequential lines. For example:

#instruction: This is line 1 of the instructions
#instruction: This is line 2 of the instructions

This would display the following:



These instructions are attached to the testing step below them. They cannot be attached to a feature and will be ignored if they are placed after the last step of a scenario.