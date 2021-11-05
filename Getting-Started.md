It's very easy to get started! Just follow these instructions to get going.

# Installation
First make sure you install [Cobalt 2](https://github.com/ebernerd/cobalt-2), since it is a required dependency. Next, download the Imevul UI library and put it in the root directory of your in-game computer. There are many ways to do this, so just pick one that you prefer. Here are a few examples:
* Putting the files in the /world/computercraft/computer/<YOUR COMPUTER ID> folder.
* Downloading them in-game using a github client, wget, or similar.

# How to use

The different modules are made available with a `UI_` prefix, for example `UI_App`.

```
local ui = dofile('/imevul/ui/init.lua')

-- Create the application itself
local app = UI_App({
	callbacks = {
		keyReleased = function(app, key, keyCode)
			-- Make sure we can quit the application
			if key == 'q' then
				app:quit()
			end
		end
	}
})

-- Create a window
local win = UI_Window({
	title = 'My window',
	width = app.width,
	height = app.height
})

-- Add the window as a child to the app
app:add(win)

-- Create and add a text object as a child to the window
win:add(UI_Text({
	text = 'My text'
}), 2, 2)

-- Start the main event loop
app:initialize()
```

# More examples

I also recommend you take a look at the [examples](https://github.com/imevul/imevul-ui/tree/master/imevul/ui/examples) if you want to learn more.