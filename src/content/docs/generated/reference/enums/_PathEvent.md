`PathEvent`

PathEvent 是描述路径构成方式的底层数据结构。通常它在编译期由更高层的描述（例如 SVG 命令）生成。

- `begin`：路径的起点。
- `line`：路径上的一条直线。
- `quadratic`：路径上的一段二次贝塞尔曲线。
- `cubic`：路径上的一段三次贝塞尔曲线。
- `end-open`：保持开放的路径终点。
- `end-closed`：闭合路径的终点。
