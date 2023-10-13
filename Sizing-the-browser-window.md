# Resizing the  Browser Window

Pickle TS allows you to control the size of the browser window to create consistent behaviour across devices with different desktop sizes. These can be configured in four different ways:

* Default behaviour for Pickle TS in its options.
* Default behaviour for the script in the execution window.
* Via the script configuration file.
* Via automation commands in a script

**Note:** These functions resize the window size; it *does not* guarantee an identical browser display size as that depends on the visual theme of Windows and the tools bars, etc, enabled in the browser.

# Prioritisation

1. Ordered List ItemCommand within a script will always be executed.
2. Sizing defined within a script config will always be prioritised at browser launch.
3. Preferences for Pickle overrides configuration in the execution window.

# Default Pickle Configuration

You can set the default behaviour for all scripts in Pickle TS via the preferences **(View->Options)**.

![Browser Size defaults](https://thinkingengine.marescal.co.uk/images/screenshot_2022-11-05_082051.jpg)

* Selecting "Force Browser sizing for every script" enables this feature and disables the ability to configure the launch size in the execution window.
* Selecting "Always maximise the browse" will ensure that the browser expands to use the whole desktop available.
* Alternatively, define the position and size of the window in pixels.

# Script Execution Window

At the point of executing an individual script, you can configure the launch behaviour of the window. This option will be disabled if the configuration above is applied globally to pickle.

![Browser Size in script execution](https://thinkingengine.marescal.co.uk/images/creenshot_2022-11-05_083141.jpg)

The configuration is the same as for the above.

# Via a script Configuration

Specifying sizing parameters in a configuration file has the advantage that you can use different resolutions for different tests. An example is provided below. See [configuration files](Configuring-Parameters) for more details.

``` JSON
{
  "maximiseBrowser": false,
  "sizeBrowser": false,
  "browserX": 0,
  "browserY": 0,
  "browserWidth": 800,
  "browserHeight": 600
}
```

# Using Pickle Automation Commands

The following statements are supported.  See the [[wiki:pickle:supported_statements|syntax guide]] for more details.

* Given I maximise the browser
* Given I minimise the browser
* Given I size the browser window to 800 x 600
* Given I move the browser window to 200,200

Example Code:

``` Gherkin
## Author: Pickle
## Updated : 05 Nov 22
## Applies to: #101 - window Sizing

Feature: What is the Feature about?

@javascript @maxMin
  Scenario: Maximise
    Given I maximise the browser
    Then the browser is maximised
    
@javascript @maxMin
  Scenario: Minimise
    Given I minimise the browser
    Then the browser is minimised
    
@javascript @resize
  Scenario: Resize
    Given I size the browser window to 800 x 600
    Then the browser is sized to 800x600    
    
@Javascript @resize
  Scenario: Move
    Given I move the browser window to 200,200
    Then the browser is moved to 200, 200    
```
