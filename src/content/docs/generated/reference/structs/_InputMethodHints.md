`InputMethodHints`

该结构体保存 `TextInput` 提供给平台输入法（例如软键盘）的提示，用于说明预期的输入内容。
输入法可能会参考这些提示，但也可能忽略它们。

- `capitalization` (CapitalizationMode)：输入法应采用的自动大写行为。默认为 `sentences`。
- `auto-correct` (bool)：提示输入法可以在用户输入时自动纠正拼写错误。默认为 `true`。
- `auto-complete` (bool)：提示输入法可以为已输入的文本提供自动补全建议。默认为 `true`。
