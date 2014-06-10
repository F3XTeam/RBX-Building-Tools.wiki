The source code in Building Tools is purposefully extensively documented through embedded comments, such that it's easy to figure out how everything works by reading the code and searching through it. Understandably, however, a guide might be useful for getting started on that.

# Code Style
Originally, the code for Building Tools was written according to the following format:

  -  Function names were camelCase
  -  String and number variable names were lowercase_and_underscored
  -  Tables and instances were PascalCase

However, **all new code should be written strictly in PascalCase.** Old code in the above format will be migrated to PascalCase over time.

# Project Organization
The code in Building Tools falls under 3 categories:

## Platform code
The platform code is at the center of the tool. It resides in `Core.lua` in the repository and the script `Building Tools by F3X` in the built tool/plugin.

### Functions
* To connect all tools together by providing a common environment
* To contain functions & systems that are used throughout multiple tools
  * The selection system
  * The history system
  * Useful functions (to manipulate strings, instances, tables, etc. and to do special things)
* To provide essential functionality that allows for the usage of the tools
  * Tool equipment/loading
  * Dock UI functionality
  * Tool-independent keyboard shortcuts
  * Selecting


## Tool code
Tool code, which resides in `[ToolName].lua` in the repository and "Building Tools by F3X > BT[ToolName]Tool` in the built tool/plugin, defines each tool and its functionality.

### Functions
* Define the tool and its functionality and behavior
* Register the tool into the main platform


## Support code
Support code provides functionality to support the platform/tool code in cases where server-side code is required, since platform/tool code runs locally on the client.

* `HTTPGet/Post > Script`
* The UI component counter > `Script`