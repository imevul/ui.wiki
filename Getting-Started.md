It's very easy to get started.

# Installation

Download the library onto the in-game computer (or mount it in CraftOS-PC). A few ways:

* Run `pastebin run beC3s7jZ`
* Clone the repo so the library lives at `/imevul/ui`
* On the host, `make run` mounts the library read-only at `/imevul/ui`

There is no separate graphics dependency. Drawing is `imevul/ui/lib/graphics.lua`.

# How to use

`dofile` returns a table of constructors. Call `ui.exportGlobals()` only if you still want the old `UI_*` names.

```
local ui = dofile('/imevul/ui/init.lua')

local app = ui.App({
	callbacks = {
		keyReleased = function(app, key, keyCode)
			if key == 'q' then
				app:quit()
			end
		end
	}
})

local win = ui.Window({
	title = 'My window',
	width = app.width,
	height = app.height
})
app:add(win)

win:add(ui.Text({
	text = 'My text'
}), 2, 2)

app:initialize()
```

Tab / Shift-Tab move focus, click empty space to clear it, Enter clicks a `default = true` Button, and Escape closes a closable window or hides a modal.

# More examples

See [examples](https://github.com/imevul/ui/tree/master/imevul/ui/examples) (`example-basic.lua`, `example-widgets.lua`, `example-advanced.lua`).
