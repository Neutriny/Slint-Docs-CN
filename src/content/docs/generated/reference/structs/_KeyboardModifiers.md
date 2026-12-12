`KeyboardModifiers`

`KeyboardModifiers` 结构体提供若干布尔值，用于指示键盘上可能存在的修饰键，例如 Shift、Control 等。
它作为 `KeyEvent` 的 `modifiers` 字段的一部分提供。

Apple 平台上的键盘快捷键通常使用 Command 键（⌘），例如用 Command+C 表示「拷贝」。在其他平台上，
同一快捷键通常用 Control+C 表示。为便于开发跨平台应用，在 macOS 上
Slint 将 Command 键映射为 control 修饰键，将 Control 键映射为 meta 修饰键。

在 Windows 上，Windows 键映射为 meta 修饰键。

- `alt` (bool)：指示键盘上的 Alt 键。
- `control` (bool)：指示键盘上的 Control 键；在 macOS 上则是 Command 键（⌘）。
- `shift` (bool)：指示键盘上的 Shift 键。
- `meta` (bool)：在 macOS 上指示 Control 键，在 Windows 上指示 Windows 键。
