This doc provides quick info on parts of BT's API that may be of interest to developers working on new tools or extensions for Building Tools by F3X.

The parts of the API not documented here are pretty well-documented using comments within the code, if you want to check those out. **If you need an example of how something works, try searching the codebase.**

## Table of Contents
  *  [Global objects](#global-objects)
     *  System: [Selection](#selection)
     *  System: [History](#history)
     *  System: [ColorPicker](#colorpicker)
  *  [Notes](#notes)
     *  [History record format](#history-record-format)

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


## Notes
Some notes on specific details of certain things.

### History record format
History record objects provided to `History:add(Record)` should be tables containing the following things:

  *  A method named `apply`, which should be able to apply the changes.
  *  A method named `unapply`, which should undo the changes (setting any changed things back to their initial state before the change).

[If you look through the code in any tool script and search `startHistoryRecord`](https://github.com/F3XTeam/ROBLOX-Building-Tools/search?p=1&q=startHistoryRecord+%7C+finishHistoryRecord&utf8=%E2%9C%93), you'll see that each tool tends to have 2 functions (`startHistoryRecord`/`finishHistoryRecord`) dedicated to creating history records and committing them to `History:add(Record)`.