All interactions with the application go through events and callbacks. App owns `os.pullEvent`; there is nothing to patch.

# Standard events

App exposes these callbacks:

* `load()` - After the app has finished loading, before the loop presents the first frame.
* `update(dt)` - Each tick of the update timer. `dt` is the delta time since the last update.
* `keyPressed(key, keyCode)` - A key was pressed. `key` is the name, `keyCode` is the numeric code.
* `keyReleased(key, keyCode)` - A key was released.
* `mousePressed(x, y, button)` - A mouse button was pressed. Coordinates are 0-based.
* `mouseReleased(x, y, button)` - A mouse button was released.
* `mouseDrag(x, y, button)` - The mouse moved while a button is held.
* `mouseScroll(x, y, direction)` - The scroll wheel moved.
* `textInput(char)` - A character was typed.

Clicking empty space or window chrome clears focus. Clicks outside an open modal do not steal that modal's focus.

Container forwards these to children (focused widgets for keys / text; hit-tested widgets for mouse):

* `keyPressed(key, keyCode)`
* `keyReleased(key, keyCode)`
* `mousePressed(x, y, button)`
* `mouseReleased(x, y, button)`
* `mouseDrag(x, y, button)`
* `mouseScroll(x, y, direction)`
* `textInput(char)`

# Other computer events

Any event App does not handle itself is passed to `_eventHandler`, which calls `callbacks[event]` if present. The callback name is the original event name, for example `rednet_message` or `term_resize`.

# Component events

Some widgets add their own callbacks, for example Input `onChange` / `onSubmit`. Every Object also has `onFocus` and `onBlur`. Constructor `callbacks` can also include `onAdd`, `onRemove`, `onResize`, and `onSetVisible`.

# Event handlers

Register callbacks on the constructor:

```
local app = ui.App({
	callbacks = {
		keyReleased = function(app, key, keyCode)
			if key == 'q' then
				app:quit()
			end
		end,
		update = function(app, dt)
			-- application logic
		end
	}
})
```

On a Button:

```
local button = ui.Button({
	text = 'X',
	color = colors.red,
	callbacks = {
		mouseReleased = function()
			app:quit()
		end
	}
})
```

Non-standard events use the CC event name:

```
local app = ui.App({
	callbacks = {
		rednet_message = function(app, sender, message, protocol)
			-- handle the message
		end,
		timer = function(app, id)
			-- one of your timers fired (not the App tick)
		end
	}
})
```
