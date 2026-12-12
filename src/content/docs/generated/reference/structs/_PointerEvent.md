`PointerEvent`

表示由窗口系统发送的指针事件。
此结构体传递给 `TouchArea` 元素的 `pointer-event` 回调。

- `button` (PointerEventButton)：被按下或释放的按钮。
- `kind` (PointerEventKind)：事件类型。
- `modifiers` (KeyboardModifiers)：事件期间按下的键盘修饰键。
- `touch-finger-id` (int)：触摸点的唯一 ID，表示手指编号。0 表示这不是触摸事件（例如鼠标）。
