**Note:** All widget functions should always be called with the object:func() syntax or by passing itself as the first argument.

## Widget

Base widget class. Can't be used as is but can be extended to create custom widgets.

### Fields
|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|visible|boolean|true|If true, the widget will be drawn|
|fill_mode|"none" \| "horizontal" \| "vertical" \| "full"|"none"|Which directions a widget should fill all available space|
|h_align|"left" \| "center" \| "right"|"center"|Horizontal position of widget within available space|
|v_align|"top" \| "center" \| "bottom"|"center"|Vertical position of widget within available space|
|fg_color|color|white|Foreground color (text color)|
|bg_color|color|*inherits from parent*|Background color|
|event_handlers|table|{}|Table for adding event handlers to widgets|
|padding|table|{left=0, right=0, top=0, bottom=0}|Amount of padding characters on each side of the widget|

### Internal Fields
|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|rect|table|{x=0, y=0, w=0, h=0}|The absolute position and size of the widget|
|size_want|table|{w=0, h=0}|The minimum size desired by the widget|

### Functions

**set_visible**(visible: *boolean*) - Sets the visibility of the widget and queues a screen redraw if needed.

**set_fill_mode**(fill_mode: *string*) - Sets the fill mode of the widget and queues a resize if needed.

**set_h_align**(h_align: *string*) - Sets the horizontal alignment of the widget and queues a resize if needed.

**set_v_align**(v_align: *string*) - Sets the vertical alignment of the widget and queues a resize if needed.

**set_fg_color**(fg_color: *color*) - Sets the foreground color of the widget and queues a redraw if needed.

**set_bg_color**(bg_color: *color*) - Sets the background color of the widget and queues a redraw if needed.

**set_focused**() - Sets this widget as the focused widget. If **visible** is *false*, unsets focused widget.

**is_focused**() - Returns whether or not the widget is focused.


### Internal Functions

**update_rect**(available_rect: *table*) - Updates the widget's rect based on the given rect describing the available space.

**draw**() - Draws the widget to the render buffer.

**get_widget_by_pos**(x: *int*, y: *int*) - Returns the widget that the given coordinates are contained within.

**handle_click**(btn: *int*, x: *int*, y: *int*) - Called when widget is clicked on. Sets widget focused and calls widget's **on_click** if it is defined.

**handle_tick**() - Called every tick. Calls widget's **on_tick** if it is defined.

**handle_event**(event: *string*, ...) - Called when any event occurs. Calls the function in **event_handlers** for the given event type, if one is defined.

## Frame

Most basic container type widget. Can contain a single widget.

### Fields
|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|child|Widget|nil|The contained widget|

### Functions

