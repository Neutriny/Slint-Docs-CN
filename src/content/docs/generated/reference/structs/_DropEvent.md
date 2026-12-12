`DropEvent`

此结构体传递给 `DropArea` 元素的回调。

- `data` (data-transfer)：设置在源 `DragArea` 上的载荷。
- `position` (LogicalPosition)：光标在 `DropArea` 局部坐标系中的位置。
- `proposed-action` (DragAction)：根据当前修饰键状态协商得出的动作，已限制在允许的动作集合内；未按下任何修饰键时，取 move、copy、link 中第一个被允许的动作。每次 `DragMove` 时更新。目标的 `can-drop` 回调可以返回它来遵循用户的修饰键选择，也可以用其他任意被允许的动作覆盖。
