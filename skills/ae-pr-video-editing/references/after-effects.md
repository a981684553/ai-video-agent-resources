# After Effects 速查参考

## 1. 新手流程

1. Ctrl+N 新建合成：1920×1080、25 / 30 fps、时长按成片。
2. Ctrl+I 导入素材；Ctrl+T 文字、Q 形状、Ctrl+Y 纯色、Ctrl+Alt+Y 调整图层。
3. 统一版式：安全框、参考线、字体与主色。
4. 打关键帧：P / S / R / T；全选 F9 缓动；Shift+F3 图表编辑器。
5. 模块化：Ctrl+Shift+C 预合成；Ctrl+Alt+Shift+Y 空对象做父子级。
6. 加效果：Ctrl+5 效果和预设，高斯模糊、投影、发光、梯度渐变、湍流置换等。
7. 导出：Ctrl+Shift+/ 渲染队列，或 Ctrl+Alt+M 送 Media Encoder。

## 2. 快捷键（Windows；macOS：Ctrl→Cmd、Alt→Option）

### 合成与图层

| 快捷键 | 作用 |
| --- | --- |
| Ctrl+N / Ctrl+K | 新建合成 / 合成设置 |
| Ctrl+Y / Ctrl+Alt+Y / Ctrl+Alt+Shift+Y | 纯色 / 调整图层 / 空对象 |
| Ctrl+Shift+C | 预合成 |
| Ctrl+Shift+D | 在播放头拆分图层 |
| Ctrl+D / Enter | 复制图层 / 重命名 |
| Ctrl+I | 导入 |

### 属性与关键帧

| 快捷键 | 作用 |
| --- | --- |
| A / P / S / R / T | 锚点 / 位置 / 缩放 / 旋转 / 不透明度 |
| M / F | 蒙版路径 / 蒙版羽化 |
| U / UU | 带关键帧的属性 / 已修改属性 |
| E / EE | 效果 / 表达式 |
| Alt+Shift+P/S/R/T | 在当前时间添加或删除关键帧 |
| F9 / Shift+F9 / Ctrl+Shift+F9 | 缓动 / 缓入 / 缓出 |
| Ctrl+Alt+K | 关键帧插值 |
| Alt+← / Alt+→ | 关键帧移 1 帧（加 Shift 为 10 帧） |
| J / K | 上 / 下一个关键帧 |

### 时间、预览与导出

| 快捷键 | 作用 |
| --- | --- |
| [ / ] | 入点 / 出点移到当前时间 |
| Alt+[ / Alt+] | 修剪入点 / 出点到当前时间 |
| Alt+Home / Alt+End | 对齐合成开头 / 结尾 |
| Alt+PageUp / Alt+PageDown | 图层前后移 1 帧（加 Shift 10 帧） |
| Ctrl+Alt+B | 工作区设为所选图层时长 |
| Ctrl+Shift+X | 合成修剪到工作区 |
| Home / End / PageDown / PageUp | 首尾 / 逐帧 |
| Shift+F3 | 图表编辑器 / 图层条 |
| Ctrl+S / Ctrl+Alt+Shift+S | 保存 / 递增保存 |
| Ctrl+Shift+/ / Ctrl+Alt+M / Ctrl+Alt+S | 加渲染队列 / 加 AME 队列 / 当前帧入队 |
| Ctrl+Alt+/（小键盘） | 清理内存 |

## 3. 常用表达式

添加方式：按住 Alt 点击属性前的码表。

| 表达式 | 适用属性 | 效果 |
| --- | --- | --- |
| `wiggle(2, 30)` | 位置 / 旋转等 | 每秒抖动 2 次，最大 30 像素（或度） |
| `loopOut("cycle")` | 有关键帧的属性 | 循环 |
| `loopOut("pingpong")` | 有关键帧的属性 | 来回往返 |
| `time * 60` | 旋转 | 每秒转 60 度 |
| `Math.sin(time * 2) * 5` | 旋转 | 正弦摆动 ±5 度 |
| `linear(time, 0, 1, 0, 100)` | 不透明度 | 0~1 秒 0→100 |
| `thisComp.layer("控制").transform.position` | 位置 | 读取“控制”图层的位置 |

## 4. 实用技巧

- 预合成管理：片头 / 转场 / 字幕 / 背景分开，命名 `PRE_` 开头；改一处所有实例更新。
- 父子级：空对象做父级，Pick Whip 连接图层。
- 调整图层：调色、柔光、颗粒、暗角放调整图层，不破坏素材。
- 缓动：F9 起步，图表编辑器微调速度曲线。
- 常用内置效果：高斯模糊、投影、发光、梯度渐变、四色渐变、分形杂色、湍流置换、动态拼贴。
- 透明输出：渲染队列 → QuickTime → Apple ProRes 4444 → RGB + Alpha；或 PNG 序列。
- 性能：降预览分辨率 1/2 或 1/4；缓存到 SSD；重效果预渲染；关闭多余多帧渲染；卡顿清内存。
- 模板：缺插件 / 字体最常见；新版工程旧版打不开。

## 5. 官方链接

- 用户指南 <https://helpx.adobe.com/cn/after-effects/user-guide.html>
- 键盘快捷键参考 <https://helpx.adobe.com/cn/after-effects/using/keyboard-shortcuts-reference.html>
