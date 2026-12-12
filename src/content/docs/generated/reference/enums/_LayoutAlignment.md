`LayoutAlignment`

表示 `HorizontalBox`、`VerticalBox`、`HorizontalLayout`、`VerticalLayout` 或 `FlexboxLayout` 的 `alignment` 属性，以及 `FlexboxLayout` 的 `cross-axis-line-alignment` 属性的枚举。

对于 `cross-axis-line-alignment`，下列取值应用于 flex 行而非元素。

- `stretch`：对于 `alignment`：使用布局中所有元素的最小尺寸，根据 `*-stretch` 在所有元素之间分配剩余空间。对于 `cross-axis-line-alignment`：flex 行没有拉伸因子，平均分享剩余空间。
- `center`：所有元素使用首选尺寸，将剩余空间平均分配到第一个元素之前和最后一个元素之后。
- `start`：所有元素使用首选尺寸，把剩余空间放在最后一个元素之后。
- `end`：所有元素使用首选尺寸，把剩余空间放在第一个元素之前。
- `space-between`：所有元素使用首选尺寸，在元素之间平均分配剩余空间。
- `space-around`：所有元素使用首选尺寸，在元素之间平均分配剩余空间，并在起始和结束处使用一半的空间。
- `space-evenly`：所有元素使用首选尺寸，在第一个元素之前、最后一个元素之后以及元素之间平均分配剩余空间。
