`StandardButtonKind`

使用此枚举向 `Dialog` 添加标准按钮。这些 `StandardButton` 的外观和位置取决于应用运行的环境（操作系统、UI 环境等）。

- `ok`：一个 “OK” 按钮，接受 `Dialog`，点击时关闭它。
- `cancel`：一个 “Cancel” 按钮，拒绝 `Dialog`，点击时关闭它。
- `apply`：一个 “Apply” 按钮，应接受 `Dialog` 中的值但不关闭它。
- `close`：一个 “Close” 按钮，应在不查看值的情况下关闭 `Dialog`。
- `reset`：一个 “Reset” 按钮，应将 `Dialog` 重置为其初始状态。
- `help`：一个 “Help” 按钮，点击时应显示与上下文相关的文档。
- `yes`：一个 “Yes” 按钮，用于确认某个操作。
- `no`：一个 “No” 按钮，用于拒绝某个操作。
- `abort`：一个 “Abort” 按钮，用于中止某个操作。
- `retry`：一个 “Retry” 按钮，用于重试失败的操作。
- `ignore`：一个 “Ignore” 按钮，用于忽略失败的操作。
