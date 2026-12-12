`PointerScrollEvent`

表示由窗口系统发送的指针滚动（或滚轮）事件。
此结构体传递给 `TouchArea` 元素的 `scroll-event` 回调。

- `delta-x` (length)：水平方向的像素量。
- `delta-y` (length)：垂直方向的像素量。
- `modifiers` (KeyboardModifiers)：事件期间按下的键盘修饰键。
