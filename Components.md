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

### ModalWindow
An extension of Window that prevents mouse events from bypassing to elements behind it. Will always be drawn last. (Draw order with multiple ModalWindows visible at the same time is undefined.)

## Text
The Text components purpose is to display a string and provides some functionality for automatically resizing the component according to the string length, as well as some common text properties like padding and alignment.

## Image
A component that draws an image. Specify a source file to use. Compatible with Cobalt Image types (for example nfp - the format used by the `paint` program.)

## Button
A Button is just a Text component with a background and border. Remember, all components can register callback events, so handling for example mouse clicks could also be done on a simple Text component.

## Input
An Input field for accepting text entered by the user. It builds on top of a regular Text component, but also handles receiving keypress events when focused. It exposes a couple of useful events to handle when the user is entering text, or has finished entering text. It also has a different visual style when focused, to indicate to the user that text can be entered.

## Checkbox
The Checkbox extends the Text component to provide a checked/unchecked state for user input. Like the Input component, it has a different visual style when focused, and also handles one specific keypress event (the 'space' key) for toggling the checkbox state. Mouse click events are of course also handled.

## ToggleButton
Basically a checkbox, but with a bit different styling.

## Slider
A progress Bar you can interact with. Comes with two different styles (STYLE_BAR and STYLE_SLIDER). The slider style has a single handle that indicates what the current value is, whereas the bar style looks just like a Bar component. Both keyboard (arrow keys) and mouse input is possible.

## Bar
Your standard progress bar component. It has a current value and max value, and will display a colored bar with a length proportional to the ratio between value and maxValue. It supports either a solid color, or changing the color depending on fill percentage.

## DropDown
A Button with a drop-down menu. You define what components should be visible on the menu.

# Panels

Panels are a category of container components that wrap more complex interaction inside of them.

## Panel
The base Panel class. You can use this component stand-alone just like the others. It's similar to a window.

## TabPanel
A Panel that contain multiple tabs that you define. Will automatically create the related buttons and handle the layout of the internal components. Clicking on any of the TabButtons will cause the corresponding tab to be shown.

### TabButton
An extension of the Button class that has extra properties for tracking which tab they belong to.

## ScrollPanel
A Panel where the internal canvas can be bigger than the component itself. The visible area can then be scrolled up/down/left/right using a mouse, and new sub-components will come into view. Can be set to either scale up automatically when you add components, or to keep a predefined internal canvas size.

# Layouts
Starting with version 1.1.0, there is support for defining layouts that containers can use. These automatically position child components in a container according to the layout rules. As usual, you can also extend the base Layout class and define your own.

## Layout
The base Layout class. This one does nothing by itself. It's similar to having `nil` specified as a layout, at least based on the end-result.

## ListLayout
Super easy layout. Comes with two options: `direction` and `spacing`. Direction can be either Direction.VERTICAL (default) or Direction.HORIZONTAL, and spacing defines how much space should exist between elements. This layout also considers padding on the parent.

## GridLayout
Places elements in a grid. Specify number of columns and rows the grid should have, or you could try specifying one or both of them as 0 and let it figure out where to place things anyways. Note however that doing this, combined with `nil` width/height can have unexpected results.
