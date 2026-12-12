`KeyEvent`

此结构体由 `FocusScope` 元素生成，并传递给它的按键按下与按键释放回调。

- `text` (string)：所按键的 Unicode 表示。
- `modifiers` (KeyboardModifiers)：按键事件发生时处于激活状态的键盘修饰键。
- `repeat` (bool)：对于重复的按键按下事件（即按键被一直按住）该字段为 true。对于按键释放事件，它始终为 false。
