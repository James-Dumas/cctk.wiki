## Widget

Base widget class. Can't be used as is but can be extended to create custom widgets.

|Field|Type/Values|Default|Description|
|:--|:--|:--|:--|
|visible|boolean|true|if true, the widget will be drawn|
|fill_mode|"none" \| "horizontal" \| "vertical" \| "full"|"none"|which directions a widget should fill all available space|
|h_align|"left" \| "center" \| "right"|"center"|horizontal position of widget within available space|
|v_align|"top" \| "center" \| "bottom"|"center"|vertical position of widget within available space|
|fg_color|colors|white|foreground color (text color)|
|bg_color|colors|*inherit from parent*|background color|
|event_handlers|table|{}|table for adding event handlers to widgets|