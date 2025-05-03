All widget functions should always be called with the object:func() syntax or by passing itself as the first argument.

OS event handler functions can be inserted into the `event_handlers` table of any widget, with the key being the name of the event to handle. OS events propagate downwards from the root widget, and any handlers are called regardless of a widget's focus state.

Functions starting with `on_` are GUI event handler functions. They are not implemented on the widget classes, but can be implemented on instances of widgets to add custom interaction behavior. GUI events do not propagate.

## Widget

Base class for all widgets, can be extended to create custom widgets. Not very useful on its own.

### Fields
|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|visible|boolean|true|If true, the widget will be drawn|
|fill_mode|"none" \| "horizontal" \| "vertical" \| "full"|"none"|Which directions a widget should fill all available space|
|h_align|"left" \| "center" \| "right"|"left"|Horizontal position of widget within available space|
|v_align|"top" \| "center" \| "bottom"|"top"|Vertical position of widget within available space|
|fg_color|color|white|Foreground color (text color)|
|bg_color|color|*inherits from parent*|Background color|
|padding|table|{left=0, right=0, top=0, bottom=0}|Amount of padding characters on each side of the widget|
|event_handlers|table|{}|Table for adding OS event handlers to widgets|

### Internal Fields
|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|rect|table|{x=0, y=0, w=0, h=0}|The absolute position and size of the widget|
|size_want|table|{w=0, h=0}|The minimum size desired by the widget|

### Functions

**new**()
- Constructor.

**set_visible**(visible: *boolean*)
- Sets the visibility of the widget and queues a screen redraw if needed.

**set_fill_mode**(fill_mode: *string*)
 - Sets the fill mode of the widget and queues a resize if needed.

**set_h_align**(h_align: *string*)
 - Sets the horizontal alignment of the widget and queues a resize if needed.

**set_v_align**(v_align: *string*)
 - Sets the vertical alignment of the widget and queues a resize if needed.

**set_fg_color**(fg_color: *color*)
 - Sets the foreground color of the widget and queues a redraw if needed.

**set_bg_color**(bg_color: *color*)
 - Sets the background color of the widget and queues a redraw if needed.

**set_focused**()
 - Sets this widget as the focused widget. If **visible** is *false*, unsets focused widget.

**is_focused**()
 - Returns whether or not the widget is focused.


### Internal Functions

**update_size_want**()
 - Updates the widget's minimum desired size based on its content.

**update_rect**(available_rect: *table*)
 - Updates the widget's rect based on the given rect describing the available space.

**draw**(buf)
 - Draws the widget to the given buffer.

**get_widget_by_pos**(x: *int*, y: *int*)
 - Returns the widget that the given coordinates are contained within.

**get_inner_rect**()
 - Returns the rect inside the widget's padding.

**handle_click**(btn: *int*, x: *int*, y: *int*)
 - Called when widget is clicked on. Sets widget focused and calls widget's **on_click** if it is defined.

**handle_tick**()
 - Called every tick. Calls widget's **on_tick** if it is defined.

**handle_event**(event: *string*, ...)
 - Called when any OS event occurs. Calls the function in **event_handlers** for the given event type, if one is defined.


### Event Handlers

**on_focus**()
 - Called when a widget gains focus. This happens when it is clicked on, or set with **set_focused**.

**on_lose_focus**()
 - Called when a widget loses focus. This happens when another widget gains focus.

**on_tick**()
 - Called every game tick.

**on_click**(btn: *int*, x: *int*, y: *int*)
 - Called when the widget is clicked on. Note that x and y are *not* relative to the widget.


## Frame

**Extends Widget**

Most basic container type widget. Can contain a single widget.

### Fields
|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|child|Widget|nil|The contained widget|
|show_border|boolean|false|Display a border on the outside of the widget|
|border_chars|border_chars|diamonds|Border style, presets exist in the border_presets object|

### Functions

**new**(show_border: *boolean*)
 - Constructor. All fields optional.

**add_child**(widget: *Widget*)
 - Adds a child widget to the frame.

**remove_child**()
 - Removes the child widget from the frame.

**get_child**()
 - Gets the frame's child widget.


## Grid

**Extends Widget**

A container type widget that holds a grid of widgets. Automatically assigns space to each child widget based on configurable weights.

### Fields
|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|grid_size|table|*defined in constructor*|The size of the grid|
|weights|table|{rows={1,1,...},cols={1,1,...}}|The weights of each row and column|

### Internal Fields

|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|grid|table|{}|Contains all the grid's child widgets|

### Functions

**new**(w: *int*, h: *int*)
 - Constructor. You must specify the width and height of the grid.

**add_child**(widget: *Widget*, x: *int*, y: *int*)
 - Adds a child widget to the grid at (x,y).

**remove_child**(x: *int*, y: *int*)
 - Removes the child widget at (x,y) from the grid.

**get_child**(x: *int*, y: *int*)
 - Gets the child widget at (x,y) in the grid.


## Text

**Extends Widget**

Contains text. Obviously.

### Fields

|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|text|string|""|The text. Don't set this directly, use `set_text(text)`|
|text_align|"left" \| "center" \| "right"|"center"|The position of the text within the widget|
|wrapping|boolean|true|Whether the text should wrap when the widget runs out of horizontal space|

### Internal Fields

|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|text_changed|boolean|false|Whether the text was just changed|
|lines|array[string]|{}|The text separated by newlines|
|max_len|int|0|The length of the longest line in `lines`|
|wrapped_lines|array[string]|{}|The lines of text after wrapping|
|wrapped_max_len|int|0|The length of the longest line in `wrapped_lines`|


### Functions

**new**(text: *string*, text_align: "left"|"center"|"right")
 - Constructor. All fields optional.

**set_text**(text: *string*)
 - Sets the widget's text.


## Input

**Extends Widget**

Basic text input box. Fixed one-line height with horizontal scrolling.

### Fields

|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|text|string|""|The text|
|hint_text|string|""|The hint text, shown when text is empty|
|box_width|int|10|The fixed width of the input box|
|hint_color|color|light_gray|The color of the hint text|
|box_color|color|gray|The color of the input box|

### Internal Fields

|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|cursor_index|int|1|The index of the cursor in the text|
|scroll|int|1|The number of characters the text is currently scrolled to the right|

### Functions

**new**(text: *string*, hint_text: *string*, box_width: *int*, hint_color: *color*, box_color: *color*)
 - Constructor. All fields optional.

**set_cursor_index**(index: *int*)
 - Sets the cursor index in the text to the given index, scrolling the text if necessary.

**set_text**(text: *string*)
 - Sets the widget's text.

**set_hint_text**(hint_text: *string*)
 - Sets the widget's hint text.

**set_box_width**(box_width: *int*)
 - Sets the width of the input box.

**set_hint_color**(hint_color: *color*)
 - Sets the color of the hint text.

**set_box_color**(box_color: *color*)
 - Sets the color of the input box.


### Event Handlers

**on_change**(oldText: *string*)
 - Called when the text is changed by typing in the input box.

**on_enter**()
 - Called when the Enter key is pressed while the widget is focused.


## Scrollable

A container widget that can scroll its contents either vertically or horizontally.

### Fields
|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|child|Widget|nil|The contained widget|
|min_size|int|10|Minimum size of the widget on the scrolling axis|
|scroll_dir|"vertical" | "horizontal"|"vertical"|Which direction to scroll the contents|
|show_scrollbar|boolean|true|Whether to display a scrollbar on the side of the widget|
|flip_scrollbar_side|boolean|false|Displays the scrollbar on the left instead of right, or top instead of bottom|

### Internal Fields

|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|scroll|int|1|The number of rows/columns the content is currently scrolled|
|scroll_max|int|1|The number of rows/columns the content can be scrolled|

### Functions

**new**(min_size: *int*, scroll_dir: "vertical"|"horizontal", show_scrollbar: *boolean*, flip_scrollbar_side: *boolean*)
 - Constructor.  All fields optional.

**set_scroll**(scroll: *int*)
 - Sets the current scroll position.

**add_child**(widget: *Widget*)
 - Adds a child widget to the scrollable.

**remove_child**()
 - Removes the child widget from the scrollable.

**get_child**()
 - Gets the scrollable's child widget.
