# Core Components

## Object
The base component that all other components derive from. Common properties include width, height, configuration, callbacks, tooltip, and an internal canvas. A widget only draws to its own canvas. The parent Container composites those canvases.

## Container
Holds child objects, draws them, and forwards events. `add` / `remove` place children on its canvas. Document order is used for layout and Tab focus; paint and hit-test use draw-order copies.

## App
Top-level Container. It runs `os.pullEvent`, presents the screen, and exposes application callbacks. See [Events](https://github.com/imevul/ui/wiki/Events).

# Additional Components

## Window
A Container with a colored border and a title. The frame is drawn after children so content cannot eat the chrome.

### ModalWindow
A Window that blocks mouse events to widgets behind it and is drawn last.

## Text
Displays a string. Can resize with the string length, and supports padding and alignment.

## Image
Draws an nfp / `paintutils` image from a source path.

## Button
Text with a background. Use `onClick` or `mouseReleased`. Set `default = true` so Enter activates it when focus is not in an Input.

## Input
Text field with caret, overflow scroll, optional `maxLength`, arrows, and click-to-caret. `onChange` while typing, `onSubmit` on Enter.

## NumberField
Integer Input with `min` / `max` / `step`. Up and down arrows step the value.

## Checkbox
Checked / unchecked Text. Space or click toggles.

## Radio / RadioGroup
Radio is a Checkbox that selects an `optionValue` instead of toggling off. RadioGroup keeps one selection and exposes `getValue` / `setValue` / `onChange`.

## ToggleButton
A Checkbox with different styling.

## Slider
An interactive Bar. `STYLE_SLIDER` (handle) or `STYLE_BAR`. Arrows and mouse both work.

## Bar
Progress meter from `value` / `minValue` / `maxValue`. Solid color or a fill gradient.

## DropDown
A Button that opens a menu of child components.

## Tooltip
A `?` Button that toggles the app tooltip bubble. Any Object may also set `tooltip` for focus / hover hints.

## Dialog
Callable helper (`ui.dialog` / `ui.alert` / `ui.confirm`) that opens a ModalWindow with a message and buttons.

# Panels

## Panel
A Container you can use stand-alone. Optional border and title.

## List
Scrollable item list. Children live on an inner ScrollPanel. An optional Slider is the scrollbar.

## TabPanel
A Panel with tabs you define. Creates TabButtons and swaps the visible page.

### TabButton
A Button that tracks which tab it belongs to.

## ScrollPanel
A Panel whose content can be larger than the widget. Mouse scroll moves the visible area. Can auto-grow when you add children.

# Layouts

Containers can take a layout that positions children. You can extend the base Layout class.

## Layout
Does nothing by itself. Same end result as `layout = nil`.

## ListLayout
`direction` is `Direction.VERTICAL` (default) or `Direction.HORIZONTAL`. `spacing` is the gap between children. Honors parent padding.

## GridLayout
Places children in a grid. Set columns and/or rows, or leave one as 0 to compute the other. Combining that with `nil` width/height can surprise you.
