`MenuItemRole`

此枚举描述 `MenuBar` 中 `MenuItem` 的平台角色。

在 macOS 上，原生菜单栏会把带有角色的项移到应用程序菜单中。
在其他平台上，`about`、`preferences` 和 `quit` 项留在其声明的位置，而具有其他角色的项会被隐藏。

- `none`：该项没有特殊角色，留在其声明的位置。
- `about`：该项打开应用的 “About” 信息。
- `preferences`：该项打开应用的设置。在 macOS 上，快捷键默认为 Command+,。
- `quit`：该项退出应用。在 macOS 上，快捷键默认为 Command+Q。
- `services`：该项是 macOS 系统上的 “Services” 子菜单。不会调用 `activated`，且 `shortcut` 被忽略。
- `hide`：该项在 macOS 上隐藏应用。不会调用 `activated`，且 `shortcut` 被忽略。
- `hide-others`：该项在 macOS 上隐藏所有其他应用。不会调用 `activated`，且 `shortcut` 被忽略。
- `show-all`：该项在 macOS 上显示所有已隐藏的应用。不会调用 `activated`，且 `shortcut` 被忽略。
