All interactions with the application will usually be through events and callbacks.

# Standard events
The App component exposes several standard events for you to use:
* `load()` - Triggered from Cobalt when it has loaded.
* `update(dt)` - Triggered from Cobalt for each tick of the update timer. The `dt` parameter is the delta time since the last update.
* `keyPressed(key, keyCode)` - Triggered when a key is pressed. `key` is the name of the pressed key, and `keyCode` is the corresponding key code.
* `keyReleased(key, keyCode)` - Triggered when a key is released (no longer pressed)
* `mousePressed(x, y, button)` - Triggered when a mouse button is pressed. `x` and `y` are the mouse coordinates, and `button` is the mouse button that was pressed.
* `mouseReleased(x, y, button)` - Triggered when a mouse button is released.
* `textInput(char)` - Triggered from Cobalt when text is entered by the user. `char` is the character being entered.

These events will also be forwarded to any components inside it, as long as the containers in the hierarchy is listening to them. The events that are forwarded by the Container component include:
* `keyPressed(key, keyCode)`
* `keyReleased(key, keyCode)`
* `mousePressed(x, y, button)`
* `mouseReleased(x, y, button)`
* `textInput(char)`

# Non-standard events
The App component also defines a generic event handler in order to expose any other event triggered by your computer. This could include rednet, timers, etc. The event name for these will simply be whatever the original event was named. For example: `rednet_message`. (See: [Extending Cobalt](#extending-cobalt) section)

# Additional events
Some components expose their own events, for example the Input component will send an `onChange` event when the user is entering text, and an `onSubmit` event when the user is done entering text. The Object component also exposes `onFocus` and `onBlur` events, common to all components.

# Event handlers
Event handlers/callbacks can be added to any component during initialization. They will be specified as a set of functions named the same as the event, and with the relevant arguments.

An example where handlers is registered on the App component could look like this:
```
local app = UI_App({
	config = {
	},
	callbacks = {
		keyReleased = function(app, key, keyCode)
			if key == 'q' then
				app:quit()
			end
		end,
		update = function(app, dt)
			-- Perform some of your application logic
		end
	}
})
```

An example for how this could look on a Button component:
```
win:add(UI_Button({
	text = 'X',
	color = colors.red,
	callbacks = {
		mouseReleased = function()
			app:quit()
		end
	}
}), win.width - 1, 0)
```

In order to catch any non-standard event, you would do something like this:
```
local app = UI_App({
	config = {
	},
	callbacks = {
		rednet_mesage = function(sender, message, protocol)
			-- Handle the message
		end,
		timer = function(app, dt)
			-- Do something when one of your timers trigger
		end
	}
})
```

# Extending Cobalt
By default, Cobalt does not forward any non-standard events. If you want to use any event not handled here (for example rednet, custom timers, etc), you will need to add 4 lines of code to the init.lua file in Cobalt:
```
else
	if cobalt.eventhandler then cobalt.eventhandler(e, a, b, c, d, e) end
```
These lines should be added on line 110 (in the timer if-statement), and on line 124 (after all of the elseif's).
