It is easy to add your own components. That is part of the design.

### Step 1 - Picking a starting point
Start from Object or Container, or from a widget that is already close to what you want.

### Step 2 - Boilerplate
Put the class in a file named like the other modules (`ui_mycomponent.lua`). The file receives the `ui` table as its first argument. Use `ui.lib.graphics` for drawing. Return the class at the end.

Register it in `init.lua`:

```
ui.loadModule('MyComponent')
```

Then construct it as `ui.MyComponent({ ... })`. Call `ui.exportGlobals()` only if you also want `UI_MyComponent`.

### Step 3 - Class definition
Do setup in the constructor. Implement `_draw()` if the widget paints. Draw to the local canvas and call the parent `_draw()` when you wrap another widget.

### Step 4 - Additional functionality
Add methods after the constructor. Event handlers go in `callbacks` or as `_keyPressed` / `_mouseReleased` overrides.

### Step 5 - Done
Try it in an example. If it belongs in the default set, send a pull request and match the existing style (tabs, EmmyLua annotations).
