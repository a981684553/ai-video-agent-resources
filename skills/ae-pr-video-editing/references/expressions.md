# AE 表达式速查

## 1. 基础规则

- **添加**：选中图层 → 按属性快捷键（P / S / R / T 等）→ 按住 Alt 点击码表；再 Alt 点击码表可关闭。
- 表达式是 JavaScript 语法，返回结果要匹配属性维度：数值属性返回数字；位置 / 缩放返回数组，如 `[x, y]`。
- 常用内置值：
  - `time`：当前时间（秒）
  - `value`：属性原本的值（有关键帧时是当前关键帧值）
  - `inPoint` / `outPoint`：图层入点 / 出点时间
  - `thisComp`：当前合成；`thisLayer`：当前图层；`index`：图层序号
- 按 `E` 显示效果、按 `EE` 显示表达式；表达式区域变红 / 黄时点开看报错原因。
- 不确定属性怎么写时，用拾取鞭（Pick Whip）拖到目标属性，AE 会自动生成引用。

## 2. 常用表达式清单

| 场景 | 表达式 | 用在 | 说明 |
| --- | --- | --- | --- |
| 随机抖动 | `wiggle(2, 30)` | 位置 / 旋转 / 缩放 | 每秒 2 次，最大 30 像素（或度） |
| 匀速旋转 | `time * 60` | 旋转 | 每秒转 60° |
| 循环关键帧 | `loopOut("cycle")` | 有关键帧的属性 | 从最后一个关键帧开始循环 |
| 乒乓循环 | `loopOut("pingpong")` | 有关键帧的属性 | 正放倒放来回循环 |
| 累加循环 | `loopOut("offset")` | 有关键帧的属性 | 循环并把每次差值累加 |
| 正弦轻摆 | `Math.sin(time * 2) * 5` | 旋转 | ±5° 摆动 |
| 淡入 0.5 秒 | `ease(time, inPoint, inPoint + 0.5, 0, 100)` | 不透明度 | 图层开始时淡入 |
| 淡出 0.5 秒 | `ease(time, outPoint - 0.5, outPoint, 100, 0)` | 不透明度 | 图层结束前淡出 |
| 线性变化 | `linear(time, 0, 1, 0, 100)` | 数值属性 | 0~1 秒内 0 → 100 |
| 跟随图层 | `thisComp.layer("控制").transform.position` | 位置 | 跟随名为“控制”的图层 |
| 仅上下浮动 | `[value[0], value[1] + Math.sin(time * 2) * 10]` | 2D 位置 | X 不变，Y 上下浮动 10 像素 |
| 延迟跟随 | `thisComp.layer("A").transform.position.valueAtTime(time - 0.1)` | 位置 | 滞后 0.1 秒跟随图层 A |
| 读取控件 | `effect("Wiggle Amount")("Slider")` | 数值属性 | 读取滑块控件，名称以拾取鞭生成结果为准 |

## 3. 官方示例：用滑块控制抖动

1. 给图层加 效果 → 表达式控制 → 滑块控制，命名为 `Wiggle Amount`。
2. 在位置属性加表达式：

```javascript
var wiggleAmount = effect("Wiggle Amount")("Slider");
wiggle(4, wiggleAmount);
```

拖动滑块就能实时改抖动幅度。

## 4. 官方示例：只在 2~4 秒抖动

```javascript
var timeToStart = 2;
var timeToStop = 4;
if (time > timeToStart && time < timeToStop) {
  wiggle(3, 25);
} else {
  value;
}
```

## 5. 常见报错与排查

- **找不到图层 / 属性**：图层被改名或删除；重新用拾取鞭连接，或恢复图层名。
- **结果是数值但属性需要数组**：位置是 2D / 3D 时要写成 `[x, y]` 或 `[x, y, z]`。
- **表达式太卡**：减少高 octaves 的 wiggle，复杂计算只放一层，其余层引用结果。
- **关键帧动画失效**：表达式会覆盖原关键帧效果；用 `value` 把原值带回来。

## 6. 官方参考

- 表达式基础知识 <https://helpx.adobe.com/cn/after-effects/desktop/work-with-expressions/expression-basics/expression-basics.html>
- 表达式示例 <https://helpx.adobe.com/cn/after-effects/desktop/work-with-expressions/expression-examples/expression-examples.html>
- 表达式语言参考 <https://helpx.adobe.com/cn/after-effects/desktop/work-with-expressions/expression-language-reference/expression-language-reference.html>
