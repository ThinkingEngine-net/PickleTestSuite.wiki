= Statements Supported in Pickle Execution =
Pickle Test Suite will automatically detect and execute certain Gherkin statements to assist in the execution of testing.


== Why? ==

The concept of Gherkin is that a test script is totally self-contained. **Whilst this is still the primary aim**, in the real world, test scripts will need to interact and gather data generate by systems for later test steps.

== How does it work? ==

During execution, when Pickle finds a statement it can support, it will complete that step automatically.
==Compatibility==

The automation that selenium can support will vary by browser and the driver. Where the statement is only compatible with specific browsers, the statement will feature some of the following icons.

=Modern Browsers=
{{fa>chrome?color=#E9323C}} - Google Chrome **(best compatibility)**

{{fa>edge?color=#2080D0}} - Edge Chromium **(best compatibility)**

{{fa>firefox?color=#FF8000}} - Firefox

=Legacy Browsers=

**<color #ed1c24>Legacy browsers are no longer tested or supported.  THe drivers can be used but it is unlikely commands will work.</color>**

{{fa>internet-explorer}} - Internet Explorer

== Searching for a Web Page Element? ==

Wherever a scrip[t mentions an "element" this will be an element of the page (DOM). The default search will identify the **__first__** element that matched the search text provided. It searches in the following in order:

  * ID
  * Name
  * Link Text
  * Partial Link Text
  * CSS Selector
  * XPath
  * Last

This is very inefficient but will generally find an item if it exists. It would be best if you remembered that each of the above implements a search with its own timeout, therefore it could take 20+ seconds to get through to find an XPath. You can change the individual timeout for a statement using - [[#selenium_timeouts|see this section]].

To combat this, firstly the last element found in a script is cached (until the page is changed or reloaded), making secondary actions immediate without a search.

You can also limit the search by preceding the element text with a search criteria keyword. Valid keywords are:

  * [ByID] - The search is for the ID Attribute only.
  * [ByName] - The search is for the Name Attribute only.
  * [ByCLass] - - The search is for the Class Attribute only.
  * [ByLinkText] - Only search link text.
  * [ByPartLinkText] - Only search link text (partial match).
  * [ByTag] - Search for the item with the tHTML Tag specified.
  * [ByCSS] Search for the CSS selector specified.
  * [ByXPath] Search for the XPath specified.
  * [Last] Ignores any further element identifier and uses the web-element used in a previous statement.


Because these keywords limit the search, the result is returned much faster.

For example, if I wanted to press an element with the ID of //Button1//, I could use:
<code>
Given I press "Button1"
</code>

But it would be more efficient to use:
<code>
Given I press "[ByID]Button1"
</code>

The last keyword can make scripts easier to edit with less correction when the page changes.
<code>
Given I clear "[ByID]MyUserNameField"
And I fill in "[last]" with "myemail@myserver.com"
</code>

The above would clear the field and then type the e-mail address into it.


== A List All Supported Statements ==

=Calculated Fields=

^ ^Statement^Syntax^Link^
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record a unique value to {field}|Given I record a unique value to {field}]]</color>| Instructs the tester to generate a unique value (in pickle execution this will be automatic).| [[wiki:pickle:supported_statements:unique_id|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record a unique alphabetic value to {field}|Given I record a unique alphabetic value to {field}]]</color>| Instructs the tester to generate a unique value (in pickle execution this will be automatic).| [[wiki:pickle:supported_statements:unique_id|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I select an item from [item1,item2] and record it to {field}|Given I select an item from [item1,item2] and record it to {field}]]</color>| Instructs the tester to select an item from a pre-defined list.| [[wiki:pickle:supported_statements:list|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I select a date between "1 Feb 2017" and "1 Feb 2018" then record it to {field}|Given I select a date between "1 Feb 2017" and "1 Feb 2018" then record it to {field}]]</color>| Instructs the tester to select a date in a range.| [[wiki:pickle:supported_statements:date|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I select a number between 1 and 99 then record it to {field}|Given I select a number between 1 and 99 then record it to {field}]]</color>| Instructs the tester to select a number in a range.| [[wiki:pickle:supported_statements:number|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I select a number between 1.1 and 1.9 then record it to {field}|Given I select a number between 1.1 and 1.9 then record it to {field}]]</color>| Instructs the tester to select a number in a range.| [[wiki:pickle:supported_statements:number|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record "data" into {field}|Given I record "data" into {field}]]</color>| Instructs the tester to capture a constant string value.| - |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record 9.99 into {field}|Given I record 9.99 into {field}]]</color>| Instructs the tester to capture a number value.| - |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I create an email address for the domain "domain.com" and record it to {field}|Given I create an email address for the domain "domain.com" and record it to {field}]]</color>| Instructs the tester to create a unique e-mail address.| [[wiki:pickle:supported_statements:email|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the date into {field}|Given I record the date into {field}]]</color>| Instructs the tester to record the current date.| - |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the time into {field}|Given I record the time into {field}]]</color>| Instructs the tester to record the current time.| - |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the date/time in the format "dd MMM yy HHmmss" into {field}|Given I record the date/time in the format "dd MMM yy HH:mm:ss" into {field}]]</color>| Instructs the tester to record the current date/time in a specific format.| [[wiki:pickle:supported_statements:currdtformat|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I calculate "1+1" and store it to {field}|Given I calculate "1+1" and store it to {field}]]</color>| Instructs the tester to calculate a value.| [[wiki:pickle:supported_statements:mathcalc|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I add <days> days to "Date" and store it to {field}|Given I add <days> days to "Date" and store it to {field}]]</color>| Instructs the tester to add the sprified number of days to a date and store the value.| - |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I add between <StartDays> and <EndDays> days to "Date" and store it to {field}|Given I add between <StartDays> and <EndDays> days to "Date" and store it to {field}]]</color>| Instructs the tester to randomly add a number of days within a range to a date and store the value.| - |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I convert the date "<date>" as "dd\\MM\\yy", recording it into {field}|Given I convert the date "<date>" as "dd\\MM\\yy", recording it into {field}]]</color>| Instructs the tester to record the specified date in a specific format.| - |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I convert {source} to lowercase|Given I convert {source} to lowercase]]</color>| Instructs Pickle TS tpo vonvert a variable to lowercase.|-|
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I convert {source} to uppercase|Given I convert {source} to uppercase]]</color>| Instructs Pickle TS tpo vonvert a variable to uppercase.|-|
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I convert {source} to titlecase|Given I convert {source} to titlecase]]</color>| Instructs Pickle TS tpo vonvert a variable to title case.|-|
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I extract "RegExp" from "Value" and record it to {field}|Given I extract "RegExp" from "Value" and record it to {field}]]</color>| Capture a subset of the data from a value using a regular expression.|[[wiki:pickle:supported_statements:regexp|Regular Expressions]]|

=Assertions=

^ ^Statement^Syntax^Link^
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given "Value" matches "RegExp"|Given "Value" matches "RegExp"]]</color>| Instructs Pickle TS to evaluate if a value matches a regular expression.|[[wiki:pickle:supported_statements:regexp|Regular Expressions]]|
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given "Value" does not match "RegExp"|Given "Value" does not match "RegExp"]]</color>| Instructs Pickle TS to evaluate if a value matches a regular expression.|[[wiki:pickle:supported_statements:regexp|Regular Expressions]]|
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given "x" equals "x"|Given "x" equals "x"]]</color>| Instructs Pickle TS to compare two values and only pass the step if they are identical.| |
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given "x" does not equal "y"|Given "x" does not equal "y"]]</color>| Instructs Pickle TS to compare two values and only pass the step if they are different.| |
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given "<text>" equals "<text>"|Given "<text>" equals "<text>"]]</color>| Instructs Pickle TS to compare two values and only pass the step if they are identical.| |
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given <num> equals <num>|Given <num> equals <num>]]</color>| Instructs Pickle TS to compare two values and only pass the step if they are identical.| |
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given <num> does not equal <num>|Given <num> does not equal <num>]]</color>| Instructs Pickle TS to compare two values and only pass the step if they are different.| |
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given <num> is greater than <num>|Given <num> is greater than <num>]]</color>| Instructs Pickle TS to compare two values and only pass the step if the first value is greater than the second.| |
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given <num> is less than <num>|Given <num> is less than <num>]]</color>| Instructs Pickle TS to compare two values and only pass the step if the first value is less than the second.| |
|{{fa>question-circle}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given <num> is between <num> and <num>|Given <num> is between <num> and <num>]]</color>| Instructs Pickle TS to compare values and only pass the step if the first value is between the other values.| |


=File Management=

^ ^Statement^Syntax^Link^
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the file "path\file.name" exists|Given the file "path\file.name" exists]]</color>|Verifies a file exists.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the file "path\file.name" does not exists|Given the file "path\file.name" does not exists]]</color>|Verifies a file does not exists.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I delete the file "path\file.name"|Given I delete the file "path\file.name"]]</color>|Delete a file.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I copy the file "path\file.name" to "path\file.name"|Given I copy the file "path\file.name" to "path\file.name"]]</color>|copy a file.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I move the file "path\file.name" to "path\file.name"|Given I move the file "path\file.name" to "path\file.name"]]</color>|move/rename a file.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I create the UTF8\ASCII file "path\file.name" containing "file-content"|Given I create the UTF8\ASCII file "path\file.name" containing "file-content"]]</color>|Create an empty UTF8 or ASCII file with specified contents.|[[#file_writing_macros|See File Writing Macros]]|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I write the UTF8\ASCII characters "data" to the file "path\file.name"|Given I write the UTF8\ASCII characters "data" to the file "path\file.name"]]</color>|Append UTF8 or ASCII data to the specified file.|[[#file_writing_macros|See File Writing Macros]]|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I write the UTF8\ASCII line "data" to the file "path\file.name"|Given I write the UTF8\ASCII line "data" to the file "path\file.name"]]</color>|Append UTF8 or ASCII data to the specified file with a line break after (CR+LF).|[[#file_writing_macros|See File Writing Macros]]|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the data from the UTF8\ASCII file "path" to {field}|Given I record the data from the UTF8\ASCII file "path" to {field}]]</color>|Stores the data from a file into the specified field.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the UTF8\ASCII file "path" contains "RegExp"|Given the UTF8\ASCII file "path" contains "RegExp"]]</color>|Verifies the file contains the specified regular expression.|[[wiki:pickle:supported_statements:regexp|Regular Expressions]]|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the UTF8\ASCII file "path" does not contain "RegExp"|Given the UTF8\ASCII file "path" does not contain "RegExp"]]</color>|Verifies the file does not contain the specified regular expression.|[[wiki:pickle:supported_statements:regexp|Regular Expressions]]|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I replace "Data" with "Data" in the UTF8\ASCII file "path"|Given I replace "Data" with "Data" in the UTF8\ASCII file "path"]]</color>|Replace the specified data in a file.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I match "RegExp"| replacing it with "RegExp" in the UTF8\ASCII file "path"|Given I match "RegExp"| replacing it with "RegExp" in the UTF8\ASCII file "path"]]</color>| Replace the specified data in a file using a regular expression.|[[wiki:pickle:supported_statements:regexp|Regular Expressions]] & [[http://www.blackwasp.co.uk/RegexSubstitutions.aspx|Regular Expression Replacement/Sunstiution]]|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the file "filename" is between 0MB\KB\bytes and 0MB\KB\bytes|Given the file "filename" is between 0MB\KB\bytes and 0MB\KB\bytes]]</color>|Assert a file is between a range of sizes.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the file "filename" is not between 0MB\KB\bytes and 0MB\KB\bytes|Given the file "filename" is not between 0MB\KB\bytes and 0MB\KB\bytes]]</color>|Assert a file is not between a range of sizes.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the name of the latest file created in the folder "path" matching "(RegExp)" to {field}|Given I record the name of the latest file created in the folder "path" matching "(RegExp)" to {field}]]</color>|Stores the filename (not path) of the latest file matching the Regular Expression created in a specified folder.|[[wiki:pickle:supported_statements:regexp|Regular Expressions]]|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the name of the latest file updated in the folder "path" matching "(RegExp)" to {field}|Given I record the name of the latest file updated in the folder "path" matching "(RegExp)" to {field}]]</color>|Stores the filename (not path) of the latest file matching the Regular Expression updated in a specified folder.|[[wiki:pickle:supported_statements:regexp|Regular Expressions]]|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the name of the latest file created in the folder "path" to {field}|Given I record the name of the latest file created in the folder "path" to {field}]]</color>|Stores the filename (not path) of the latest file created in a specified folder.|-|
|{{fa>file}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the name of the latest file updated in the folder "path" to {field}|Given I record the name of the latest file updated in the folder "path" to {field}]]</color>|Stores the filename (not path) of the latest file updated in a specified folder.|-|

=User Response Capture Fields=

^ ^Statement^Syntax^Link^
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the "prompt" into {field}|Given I record the "prompt" into {field}]]</color>| Instructs the tester to capture (enter) a value.| [[wiki:pickle:supported_statements:input|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I capture the "prompt" with the format "format" into {field}|Given I capture the "prompt" with the format "format" into {field}]]</color>| Instructs the tester to capture (enter) a value in a specific format.| [[wiki:pickle:supported_statements:input|{{fa>code}}]] |
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I capture the "Prompt." into {field}|Given I capture the "Prompt." into {field}]]</color>| Instructs the tester to capture (enter) a value.| [[wiki:pickle:supported_statements:input|{{fa>code}}]] |

=Navigation and Page/Tab Management=
^ ^Statement^Syntax^Link^Compatibility^
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I go to "URL"|Given I go to "URL"]]</color>| Navigate to a URL in the browser.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I am on "URL"|Given I am on "URL"]]</color>| Validate the current browser URL.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I am not on "URL"|Given I am not on "URL"]]</color>| Validate the current browser URL is not the specified.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I am on the host "host"|Given I am on the host "host"]]</color>| Validate the current browser URL is within a specified host.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I am not on the host "host"|Given I am not on the host "host"]]</color>| Validate the current browser URL is not within a specified host.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I reload the page|Given I reload the page]]</color>| Reload the current page.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I move backward one page|Given I move backward one page]]</color>| Navigate backward one page.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I dismiss the alert|Given I dismiss the alert]]</color>| Dismisses a popup alert| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I accept the alert|Given I accept the alert]]</color>|Accepts a popup alert| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I switch to the first tab|Given I switch to the first (tab/window)]]</color>|Switches to the first tab/window in the browser| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I switch to the last tab|Given I switch to the last (tab/window)]]</color>|Switches to the last tab/window in the browser| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I switch to tab <num>|Given I switch to (tab/window)<num>]]</color>|Switches to tab/window <num> in the browser. Index started at 1.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I switch to the iFrame "<frame element>"|Given I switch to the iFrame "<frame element>"]]</color>|Switches to iFrame specified.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I switch to the parent iFrame of "<frame element>"|Given I switch to the parent iFrame of "<frame element>"]]</color>|Switches to parent of the iFrame specified.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I switch to the default content|Given I switch to the default content]]</color>|Switches to the deafuly content/frame.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[I switch to the tab with the title containing "searchText"|Given I switch to the (tab/window)containing "searchtext"]]</color>|Switches to first tab/window containing a title with search text specified| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[I switch to the tab with the URL containing "searchText"|Given I switch to the (tab/window) URL containing "searchtext"]]</color>|Switches to first tab/window containing a URL with search text specified| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[I switch to the tab with the source containing "searchText"|Given I switch to (tab/window) the source containing "searchtext"]]</color>|Switches to first tab/window containing a the HTML source with search text specified| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|

=Window Management=
^ ^Statement^Syntax^Link^Compatibility^
|{{fa>cog}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I minimise the browser|Given I minimise the browser]]</color>|Minimises the browser window.||{{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cog}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I maximise the browser|Given I maximise the browser]]</color>|Maximises the browser window.||{{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cog}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I make the browser fullscreen|Given I make the browser fullscreen]]</color>|Makes the browser full screen.||{{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cog}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I move the browser window to 200,200|Given I move the browser window to 200,200]]</color>|Moves the left-upper corner of the browser to the X,Y position.||{{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cog}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I size the browser window to 800 x 600|Given I size the browser window to 800 x 600]]</color>|Resizes the browser to the specified width and height.||{{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|

=Interaction and validation=
^ ^Statement^Syntax^Link^Compatibility^
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I press "<element>"|Given I press "<element>"]]</color>| Click a web <element> based on Name, Link Text, Id, CSS Selector or XPath.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I click "<element>"|Given I click "<element>"]]</color>| Click a web element based on Name, Link Text, Id, CSS Selector or XPath.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I right click "<element>"|Given I right click "<element>"]]</color>| Right click a web element based on Name, Link Text, Id, CSS Selector or XPath.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I double click "<element>"|Given I double click "<element>"]]</color>| double click a web element based on Name, Link Text, Id, CSS Selector or XPath.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I follow"<element>"|Given I follow"<element>"]]</color>| Follow a link based on Name, Link Text, Id, CSS Selector or XPath.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I fill in "<element>" with "value"|Given I fill in "<element>" with "value"]]</color>| Replace a form fields value with that specified.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I fill in "<value>" for "<element>"|Given I fill in "<value>" for "<element>"]]</color>| Replace a form fields value with that specified.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the "<field>" field should contain "<match>"|Given the "<field>" field should contain "<match>"]]</color>| The value of a specified form field should contain <match>.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the "<field>" field should not contain "<match>"|Given the "<field>" field should not contain "<match>"]]</color>| The value of a specified form field should not contain <match>.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I should see "<match>" in the "<field>" element|Given I should see "<match>" in the "<field>" element]]</color>| The value of a specified form field should contain <match>.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I should not see "<match>" in the "<field>" element|Given I should not see "<match>" in the "<field>" element]]</color>| The value of a specified form field should not contain <match>.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the value of "<field>" to {variable}|Given I record the value of "<field>" to {variable}]]</color>| The value of a specified form field will be recorded to the specified variable.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the "<attribute>" of "<element>" to {variable}|Given I record the "<attribute>" of "<element>" to {variable}]]</color>| The attribute of a specified element will be recorded to the specified variable.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I select "<option>" from "<optionlist>"|Given I select "<option>" from "<optionlist>"]]</color>| Select an option from the option list.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I additionally select "<option>" from "<optionlist>"|Given I additionally select "<option>" from "<optionlist>"]]</color>| Select another option from the option list.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I also select "<option>" from "<optionlist>"|Given I also select "<option>" from "<optionlist>"]]</color>| Select another option from the option list.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I select <index> from "<optionlist>"|Given I select <index> from "<optionlist>"]]</color>| Select an option index from the option list.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I additionally select <index> from "<optionlist>"|Given I additionally select <index> from "<optionlist>"]]</color>| Select another option index from the option list.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I also select <index> from "<optionlist>"|Given I also select <index> from "<optionlist>"]]</color>| Select another option index from the list.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I check "<checkbox>"|Given I check "<checkbox>"]]</color>| Check the checkbox element.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I uncheck "<checkbox>"|Given I uncheck "<checkbox>"]]</color>| Uncheck the checkbox element.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I attach the file "<filename>" to "<file form field>" #use %scriptpath% or %docpath% in the path if needed|Given I attach the file "<filename>" to "<file form field>" #use %scriptpath% or %docpath% in the path if needed]]</color>| Attach a file to a file form field.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I should see "<search text>"|Given I should see "<search text>"]]</color>| The source contains the search text.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the response should contain "<search text>"|Given the response should contain "<search text>"]]</color>| The source contains the search text.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I should not see "<search text>"|Given I should not see "<search text>"]]</color>| The source does not contain the search text.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the response should not contain "<search text>"|Given the response should not contain "<search text>"]]</color>| The source does not contain the search text.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the "<checkbox>" checkbox should be checked|Given the "<checkbox>" checkbox should be checked]]</color>| The checkbox field should be checked.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the "<checkbox>" checkbox should not be checked|Given the "<checkbox>" checkbox should not be checked]]</color>| The checkbox field should not be checked.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I should be on "<URL>"|Given I should be on "<URL>"]]</color>| The page should be the specified URL.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the url should match "<URL Fragment>"|Given the url should match "<URL Fragment>"]]</color>| The page URL should contain the URL Fragment.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I should not be on "<URL>"|Given I should not be on "<URL>"]]</color>| The page should not be the specified URL.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the url should not match "<URL Fragment>"|Given the url should not match "<URL Fragment>"]]</color>| The page URL should not contain the specified URL Fragment.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the <index> element should contain "<value>"|Given the <index> element should contain "<value>"]]</color>| The <index> element should have the specified value.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the "<index>" element should contain "<value>"|Given the "<index>" element should contain "<value>"]]</color>| The <index> element should have the specified value.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the "<index>" element should not contain "<value>"|Given the "<index>" element should not contain "<value>"]]</color>| The <index> element should not have the specified value.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the <index> element should not contain "<value>"|Given the <index> element should not contain "<value>"]]</color>| The <index> element should not have the specified value.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I should see an "<element>" element|Given I should see an "<element>" element]]</color>| The element exists on the page.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I should not see an "<element>" element|Given I should not see an "<element>" element]]</color>| The element does not exist on the page.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the response status code should be <httpCode>|Given the response status code should be <httpCode>]]</color>| The HTTP response code is the one specified.| - | {{fa>chrome?color=#E9323C}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the response status code should not be <httpCode>|Given the response status code should not be <httpCode>]]</color>| The HTTP response code is not the one specified.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I wait for <num-seconds> seconds|Given I wait for <num-seconds> seconds]]</color>| The script will wait for the specified number of seconds.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I wait for "<element>" element to be on the page within <num-seconds> seconds|Given I wait for "<element>" element to be on the page within <num-seconds> seconds]]</color>| Waits for the specified element to be visible on the page (not always to the user).| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I wait for "<element>" element to be on the screen within <num-seconds> seconds|Given I wait for "<element>" element to be on the screen within <num-seconds> seconds]]</color>| Waits for the specified element to be visible to the user.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I wait for "<element>" element to not be on the page within <num-seconds> seconds|Given I wait for "<element>" element to not be on the page within <num-seconds> seconds]]</color>| Waits for the specified element to not be visible on the page.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I wait for "<element>" element to not be on the screen within <num-seconds> seconds|Given I wait for "<element>" element to not be on the screen within <num-seconds> seconds]]</color>| Waits for the specified element to not be visible to the user.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given "<element>" element is on the page|Given "<element>" element is on the page]]</color>| Validates that the specified element is on the page (not always visible to the user).| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the user can see "<element>" element|Given the user can see "<element>" element]]</color>| Validates that the specified element is visible to the user.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given "<element>" element is not on the page|Given "<element>" element is not on the page]]</color>| Validates that the specified element is not on the page.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the user cannot see "<element>" element|Given the user cannot see "<element>" element]]</color>| Validates that the specified element is not visible to the user.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I scroll "<element>" element into view|Given I scroll "<element>" element into view]]</color>| Scroll the specified element into view.| - | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I clear {field}|Given I clear {field}]]</color>| Clears the value in a text field.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the innertext of "<Element>" to {field}|Given I record the innertext of "<Element>" to {field}]]</color>| Stores the inner text of an element to the specified field.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the innerhtml of "<Element>" to {field}|Given I record the innerhtml of "<Element>" to {field}]]</color>| Stores the inner HTML of an element to the specified field.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I simulate the drag of "<Element>" onto "<Element>"|Given I simulate the drag of "<Element>" onto "<Element>"]]</color>| Uses JavaScript to drag on element onto another.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|

=JavaScript=

^ ^Statement^Syntax^Link^Compatibility^
|{{fa>terminal}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I run the local JavaScript file "Filename"|Given I run the local JavaScript file "Filename"]]</color>| Runs a locally stored JavaScript file. Allows the inserting of custom funcitons that can be run later. #use %scriptpath% or %docpath% in the path if needed.| [[wiki:pickle:supported_statements:javaScript|{{fa>code}}]] | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>terminal}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I run the JavaScript command "<JsCommand>"|Given I run the JavaScript command "<JsCommand>"]]</color>| Runs a JavaScript command against the browser.| [[wiki:pickle:supported_statements:javaScript|{{fa>code}}]] | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>terminal}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the JavaScript function "<JsCommand>" returns true|Given the JavaScript function "<JsCommand>" returns true]]</color>| Runs a JavaScript function against the browser and ensures that it returns true.| [[wiki:pickle:supported_statements:javaScript|{{fa>code}}]] | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>terminal}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the JavaScript function "<JsCommand>" returns false|Given the JavaScript function "<JsCommand>" returns false]]</color>| Runs a JavaScript function against the browser and ensures that it returns false.| [[wiki:pickle:supported_statements:javaScript|{{fa>code}}]] | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{typcn>code}}{{fa>database}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I record the result of the JavaScript function "<JSCommand>" to {field}|Given I record the result of the JavaScript function "<JSCommand>" to {field}]]</color>| Runs a JavaScript function and record the response into the specified field.| [[wiki:pickle:supported_statements:javaScript|{{fa>code}}]] | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|

=Cookies=

|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I delete all cookies|Given I delete all cookies]]</color>|Deletes all coookies associates with the site.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given I set the cookie called "<cookie name>" to "<value>"|Given I set the cookie called "<cookie name>" to "<value>"]]</color>|Sets/Add the cookie with the value specified.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the cookie called "<cookie name>" contains "<value>"|Given the cookie called "<cookie name>" contains "<value>"]]</color>|Verifies the cookie contains the specified value.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given the cookie called "<cookie name>" does not contain "<value>"|Given the cookie called "<cookie name>" does not contain "<value>"]]</color>|Verifies the cookie does not contain the specified value.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
|{{fa>cogs}}|<color #ff7f27>[[wiki:pickle:supported_statements:Given tI delete the cookie called "cookie name"|Given tI delete the cookie called "cookie name"]]</color>|Deleted the cookie specified.| | {{fa>chrome?color=#E9323C}}{{fa>edge?color=#2080D0}}{{fa>firefox?color=#FF8000}}|
