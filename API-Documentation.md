## Table of Contents
  *  [Global objects](#global-objects)
     *  [Selection](#selection)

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
The system that takes care of managing selection-related stuff.

Tables:
  *  `Selection.Items` contains all the BasePart instances that are in the current selection.

Events:
  *  `Selection.Changed` fires after an item is added or removed from the selection.
  *  `Selection.ItemAdded` fires after an item is added to the selection.
     +  __Argument 1__: (instance) The item that was added to the selection.
  *  `Selection.ItemRemoved` fires after an item is removed from the selection.
     +  __Argument 1__: (instance) The item that was removed from the selection.

Methods:
  *  `Selection:find(Needle)` looks for BasePart `Needle` in the selection and returns its **key** (a number) in `Selection.Items`. If the item is **not** found in the selection, it returns `nil` instead.
  *  `Selection:add(NewPart)` adds BasePart `NewPart` to the selection if it's selectable (which is determined by the global function `isSelectable`).
  *  `Selection:remove(Item)` removes BasePart `Item` from the selection if it's selected.
  *  `Selection:clear()` removes all selected items from the selection.
  *  `Selection:focus(NewFocus)` changes `Selection.Last` to `NewFocus` (see below for details on why it's useful).

Other:
  *  `Selection.Last` is a reference to the item that was last selected. The last item selected is sometimes important in some tools (e.g. "LAST" axis/pivot mode in the move/rotate tools).