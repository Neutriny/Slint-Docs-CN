`CrossAxisAlignment`

控制布局中各项在交叉轴上的对齐方式。
用作 `HorizontalLayout`、`VerticalLayout` 和 `FlexboxLayout` 的 `cross-axis-alignment` 属性，以及它们的子元素的 `cross-axis-self-alignment` 属性；后者会为单个项覆盖容器的对齐方式。

- `auto`：默认值：对于 `cross-axis-self-alignment`，使用容器的 `cross-axis-alignment` 取值。对于未设置的 `cross-axis-alignment`，它等价于 `stretch`；在那里显式设置它是错误的。
- `stretch`：各项被拉伸以填满交叉轴。
- `start`：各项放置在交叉轴的起始端。
- `end`：各项放置在交叉轴的末端。
- `center`：各项沿交叉轴居中。
