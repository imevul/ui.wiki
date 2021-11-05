# Core Components

## Object
The base component that all other components derive from. This class defines a common set of properties that all components will have, such as width, height, configuration, callbacks, and an internal canvas reference. All components only have to care about how they should be rendered to their own canvas. There's no need to know where the component will be placed in the application. The Container will take care of drawing each components canvas to their canvas, and so on.

## Container
A Container is an object that has logic for handling other objects contained within itself. This is what provides the hierarchical drawing of components. The Container provides methods for adding (or removing) components to itself on specific coordinates within its own canvas. It also takes care of telling those objects when they should render themselves, and also draws those components in their correct locations relative to the container itself.

The Container also registers several event callbacks in order to handle Component focus. This way, the Container can tell each each component inside it when to have focus or not, as well as forwarding events like keypresses to the focused component.

## App
This is the top-level component in the hierarchy. It is a Container that handles initialization, hooks into relevant Cobalt events, and exposes several event callbacks itself that you can use to add your own application functionality.

# Additional Components

## Window
The Window class is simply a Container with additional styling. It has a colored border and a title.

## Text
The Text components purpose is to display a string and provides some functionality for automatically resizing the component according to the string length, as well as some common text properties like padding and alignment.

## Button
A Button is just a Text component with a background and border. Remember, all components can register callback events, so handling for example mouse clicks could also be done on a simple Text component.

## Input
An Input field for accepting text entered by the user. It builds on top of a regular Text component, but also handles receiving keypress events when focused. It exposes a couple of useful events to handle when the user is entering text, or has finished entering text. It also has a different visual style when focused, to indicate to the user that text can be entered.

## Checkbox
The Checkbox extends the Text component to provide a checked/unchecked state for user input. Like the Input component, it has a different visual style when focused, and also handles one specific keypress event (the 'space' key) for toggling the checkbox state. Mouse click events are of course also handled.

## Bar
Your standard progress bar component. It has a current value and max value, and will display a colored bar with a length proportional to the ratio between value and maxValue. It supports either a solid color, or changing the color depending on fill percentage.