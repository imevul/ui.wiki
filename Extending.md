It is very easy to add your own components. That is part of the design philosophy after all.

### Step 1 - Picking a starting point
Pick an existing component to use as a base. This can be either Object or Container if you want to start with a light-weight base, or you could pick one of the other components that already provide some base functionality similar to the one you are creating.

### Step 2 - Boilerplate
Add the boilerplate code to set up the component in a new file that is named the same as the new class. This will include the args, ui, and cobalt references at the top, followed by your class definition. You also need to make sure you return the new class at the end of the file.

You should also register your component in the init.lua file, for example: `UI_MyComponent = loadModule('MyComponent')`

### Step 3 - Class definition
Add any needed setup logic to the constructor (the function in your class definition). Also implement the _draw() and _render() functions if the component will draw anything to the screen. You should stick to drawing to the local canvas unless you know what you're getting yourself into. Remember to call the parent _draw() function as well.

### Step 4 - Additional functionality
Add any methods/functions you want your new component to have after the class definition. This is also where you would add event handlers for any event.

### Step 5 - Done
You're done! Go ahead and try out your new component. If you think it would be useful to others and that it belongs in the set of default components, feel free to send a Pull Request. Make sure you follow the existing code style if you do.