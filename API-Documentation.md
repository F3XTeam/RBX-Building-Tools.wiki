This doc provides quick info on parts of BT's API that may be of interest to developers working on new tools or extensions for Building Tools by F3X.

The parts of the API not documented here are pretty well-documented using comments within the code, if you want to check those out. **If you need an example of how something works, try searching the codebase.**

## Table of Contents
  *  [Global objects](#global-objects)
     *  System: [Selection](#selection)
     *  System: [History](#history)
     *  System: [ColorPicker](#colorpicker)
     *  Reference: [Tool](#tool)
     *  [ToolType](#tooltype)
     *  Reference: [Player](#player)
     *  Reference: [Mouse](#mouse)
     *  Reference: [UI](#ui)
     *  Function: [_serializeParts](#serializeparts)
     *  Function: [isSelectable](#isselectable)
     *  [ActiveKeys](#activekeys)
     *  [clicking, selecting, click_x, click_y](#clicking-selecting-click_x-click_y)
     *  [CurrentTool](#currenttool)
     *  Table: [Tools](#tools)
     *  Function: [equipTool](#equiptool)
     *  [HttpAvailable, HttpAvailabilityError](#httpavailable-httpavailabilityerror)
     *  [SelectionBoxColor, updateSelectionBoxColor](#selectionboxcolor-updateselectionboxcolor)
  *  [Notes](#notes)
     *  [History record format](#history-record-format)
     *  [Tool format](#tool-format)

## Global objects
These objects are **globally available throughout the core script**.

They can be accessed by outside scripts through `_G.BTCoreEnv[Tool]`, where `Tool` is the tool instance. For example, since the actual tool scripts are separate from the core script, they all begin by waiting for the core script's environment to be available through _G.BTCoreEnv.

```lua
-- Load the main tool's core environment when it's ready
repeat wait() until (
	_G.BTCoreEnv and
	_G.BTCoreEnv[script.Parent.Parent] and
	_G.BTCoreEnv[script.Parent.Parent].CoreReady
);
setfenv( 1, _G.BTCoreEnv[script.Parent.Parent] );
```


### Selection
The system that takes care of and provides functions for managing selection-related stuff.

  *  `Selection.Items` (table) contains all the BasePart instances that are in the current selection. Do not add/remove directly to/from this table; instead use the methods below.
  *  `Selection.Last` (instance or nil) is a reference to the item that was last selected. The last item selected is sometimes important in some tools (e.g. "LAST" axis/pivot mode in the move/rotate tools).

Events:
  *  `Selection.Changed` fires after an item is added or removed from the selection.
  *  `Selection.ItemAdded` fires after an item is added to the selection.
     +  __Argument 1__: (instance) The item that was added to the selection.
  *  `Selection.ItemRemoved` fires after an item is removed from the selection.
     +  __Argument 1__: (instance) The item that was removed from the selection.

Methods:
  *  `Selection:find(Needle)` looks for BasePart `Needle` in the selection and returns its **key** (a number) in `Selection.Items`. If the item is **not** found in the selection, it returns `nil` instead.
  *  `Selection:add(NewPart)` adds BasePart `NewPart` to the selection if it's selectable (which is determined by the global function [`isSelectable`](#isSelectable)).
  *  `Selection:remove(Item)` removes BasePart `Item` from the selection if it's selected.
  *  `Selection:clear()` removes all selected items from the selection.
  *  `Selection:focus(NewFocus)` changes `Selection.Last` to `NewFocus` (see below for details on why it's useful).


### History
This system handles and provides functionality for undo/redo-related stuff.

Events:
  *  `History.Changed` fires after a new history record is added, or after `History:undo()` or `History:redo()` are called.

Methods:
  *  `History:add(Record)` adds a new [history record object](#history-record-format) to the history.
  *  `History:undo()` unapplies the last registered change.
  *  `History:redo()` applies the next registered but undone change.


### ColorPicker
A system that provides a UI for color-picking.

Methods:
  *  `ColorPicker:start(Callback, InitialColor)` opens up a new color picker with the initial color set to Color3 `InitialColor`. Once a color is chosen, it fires the provided function `Callback` with 3 arguments: hue, saturation, and value. You can convert HSV to RGB (for use with Color3) using the function `_HSVToRGB(hue, saturation, value)`, which returns R, G, & B.


### Tool
A variable referring to the Tool or Plugin instance that the code is running under.

### ToolType
Contains either the string `plugin` or `tool`, depending on whether BT is running as a tool or a Studio plugin.

### Player
If BT is running as a tool, the `Player` variable refers to the local player.

### Mouse
This variable refers to the current local mouse.

### UI
Refers to the ScreenGui instance under which all BT UI container frames are placed after being copied from their templates in instance `Tool.Interfaces`.

### _serializeParts
`_serializeParts(Items)` returns a string that can be used to recreate the parts in table `Items`. See [here](https://github.com/F3XTeam/ROBLOX-Building-Tools/search?utf8=%E2%9C%93&q=%22function+_serializeparts%22&type=Code) for its implementation, or [here](https://github.com/F3XTeam/ROBLOX-Building-Tools/blob/master/ImportPlugin.lua) for how it's parsed.

### isSelectable
`isSelectable(Instance)` returns true/false depending on whether `Instance` is a selectable part. You can add onto/extend this function to add more conditions for selecting items.

### ActiveKeys
A table where `ActiveKeys[key number]` returns true if the key is being held down.

### clicking, selecting, click_x, click_y
`clicking` is true when the user is holding down the left mouse button.
`selecting` is true when the user is holding down the shift or ctrl keys to multiselect.
`click_x` and `click_y` hold the coordinates for the position where the mouse was at the time of clicking.

### CurrentTool
A reference to the tool that is currently equipped.

### Tools
A table containing all the tools in BT. This table is populated by external scripts which must be disabled and whose name must be in the format BT__Tool and be placed under the core script, and where the __ must be included in the `tool_list` table in order to be loaded.

### equipTool
`equipTool(Tool)` equips the given tool.

### HttpAvailable, HttpAvailabilityError
`HttpAvailable` is true when HTTP requests are possible. If they are not possible for whatever reason, the error message will be in `HttpAvailabilityError` (usually one of [these](http://wiki.roblox.com/index.php?title=Sending_HTTP_requests#Common_errors)).

### SelectionBoxColor, updateSelectionBoxColor
`SelectionBoxColor` holds the BrickColor of the selection boxes. Calling `updateSelectionBoxColor()` changes all the selection boxes' colors to whatever `SelectionBoxColor` is set to.

## Notes
Some notes on specific details of certain things.

### History record format
History record objects provided to `History:add(Record)` should be tables containing the following things:

  *  A method named `apply`, which should be able to apply the changes.
  *  A method named `unapply`, which should undo the changes (setting any changed things back to their initial state before the change).

[If you look through the code in any tool script and search `startHistoryRecord`](https://github.com/F3XTeam/ROBLOX-Building-Tools/search?p=1&q=startHistoryRecord+%7C+finishHistoryRecord&utf8=%E2%9C%93), you'll see that each tool tends to have 2 functions (`startHistoryRecord`/`finishHistoryRecord`) dedicated to creating history records and committing them to `History:add(Record)`.

### Tool format
Tool scripts must be placed under the core script, disabled, and with the name "BT___Tool", where ___ is a PascalCase version of your tool's name. That same name must be added to the `tool_list` table in the core script for the tool script to be enabled.

First, they must load in the core's environment by setting the current environment through setfenv(1, env) from _G.BTCoreEnv[Tool] once _G.BTCoreEnv[Tool].CoreReady is true (see any tool's code for an example).

Then, it should add a table to the Tools table, with the key being the tool's ID/name. That table should have:

Key       | Description
--------- | -----------
Color     | The BrickColor of the tool, which is used to determine the handle/UI button's color when equipped.
Listeners | A table which must contain a function named `Equipped`, which handles the equipment of the tool. It must also contain a function named `Unequipped`, which handles the unequipment of the tool. The next table lists some other listeners that can be added to this table to capture mouse events (although this can be done from your own code by accessing the `Mouse` object directly, but using these listeners might make it easier so as to not deal with managing all the connections).

Listener key | Required | Description
------------ | -------- | -----------
Equipped     | Yep      | Fires when the tool is equipped, should contain code to start up tool
Unequipped   | Yep      | Fires when the tool is unequipped, should contain code to disable the tool and clean up after it
KeyUp        | Nope     | Fires when a key is released. **Argument 1**: The key.
Move         | Nope     | Fires when the mouse is moved.
Button1Down  | Nope     | Fires when the left mouse button is pressed.
Button1Up    | Nope     | Fires when the left mouse button is released.
Button2Down  | Nope     | Fires when the right mouse button is pressed.
Button2Up    | Nope     | Fires when the right mouse button is released.

Ideally, any resources and functions that are used by the tool should be contained within its table as well. Once the tool has finished defining itself, a member named Loaded should be set to true.

[See the code of any tool for examples](https://github.com/F3XTeam/ROBLOX-Building-Tools/tree/master/tools).