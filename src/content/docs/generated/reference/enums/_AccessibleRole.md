`AccessibleRole`

此枚举表示 `accessible-role` 属性的各个取值，用于描述元素在屏幕阅读器等辅助技术的语境中所扮演的角色。

除了控件角色外，此枚举还包含地标区域角色（`banner`、`complementary`、`content-info`、`form`、`main`、`navigation`、`region`、`search`）。
地标区域标识出大块内容区域，屏幕阅读器用户可以在其间跳转，从而让应用拥有类似文档中标题的可导航结构。
关于何时以及如何使用它们，请参见 [WAI-ARIA Landmark Regions ↗](https://www.w3.org/WAI/ARIA/apg/patterns/landmarks/external-links/)。

- `none`：该元素不可访问。
- `button`：该元素是一个 `Button` 或行为类似按钮。
- `checkbox`：该元素是一个 `CheckBox` 或行为类似复选框。
- `combobox`：该元素是一个 `ComboBox` 或行为类似组合框。
- `groupbox`：该元素是一个 `GroupBox` 或行为类似分组框。
- `image`：该元素是一个 `Image` 或行为类似图像。此角色会自动应用于 `Image` 元素。
- `list`：该元素是一个 `ListView` 或行为类似列表。
- `slider`：该元素是一个 `Slider` 或行为类似滑块。
- `spinbox`：该元素是一个 `SpinBox` 或行为类似数值调节框。请在其内部的 `TextInput` 上设置 `accessible-role: none`，因为此角色描述的是该 `TextInput` 的文本。
- `tab`：该元素是一个 `Tab` 或行为类似标签页。
- `tab-list`：该元素类似于 `TabWidget` 中的标签栏。
- `tab-panel`：该元素是标签内容的容器。
- `text`：`Text` 元素的角色。此角色会自动应用于 `Text` 元素。
- `table`：`TableView` 的角色，或行为类似表格。
- `tree`：TreeView 的角色，或行为类似树。（尚未提供）
- `progress-indicator`：该元素是一个 `ProgressIndicator` 或行为类似进度指示器。
- `text-input`：适用于带可编辑文本的控件，例如 `LineEdit` 或 `TextEdit`。此角色会自动应用于 `TextInput` 元素。对于采用此角色的元素，请将其内部的 `TextInput` 的 `accessible-role` 设置为 `none`，因为此角色描述的是该 `TextInput` 的文本。
- `switch`：该元素是一个 `Switch` 或行为类似开关。
- `list-item`：该元素是 `ListView` 中的一项。
- `radio-button`：该元素是一个 `RadioButton` 或行为类似单选按钮。
- `radio-group`：该元素是将相关 `RadioButton` 分组的容器。
- `window-title-bar`：该元素是窗口标题栏，通常包含窗口标题以及最小化、最大化和关闭等控件。
- `banner`：地标区域：应用的页眉区域，通常包含标志、标题或全局导航。
- `complementary`：地标区域：对主要内容起补充作用的辅助区块，例如侧边栏。
- `content-info`：地标区域：关于应用或其内容的信息，通常位于底部（例如状态栏、版权信息）。
- `form`：地标区域：包含输入字段和用于提交信息的控件的区域。
- `main`：地标区域：应用的主要内容。每个视图应恰好有一个 `main` 地标区域。
- `navigation`：地标区域：用于在应用中导航的一组链接或控件。
- `region`：地标区域：足够重要、值得列入摘要的通用区块。若有更具体的地标角色适用，请使用它。
- `search`：地标区域：包含用于搜索或筛选内容的控件的区域。
