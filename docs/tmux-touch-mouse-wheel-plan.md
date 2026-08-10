# ConnectBot 双指滑动模拟 tmux 鼠标滚轮修改方案

## 1. 方案状态

- 状态：核心实现与实体设备 tmux 验收完成，等待正式发布及最终人工回归
- 目标仓库：ConnectBot 与 `org.connectbot:termlib`
- 当前 ConnectBot 功能分支依赖：`termlib 0.1.1`
- 当前 termlib 功能分支版本：`0.1.1-SNAPSHOT`
- 预期发布版本：`0.1.1`；若该版本在实施前已被占用，则使用下一个正式版本
- 目标场景：在 Android 终端中使用双指上下滑动，向启用了鼠标模式的 tmux 发送鼠标滚轮事件
- 本文范围：实现设计、任务拆分、验证和发布流程；实施结果见 `tmux-touch-mouse-wheel-validation.md`

### 1.1 当前实施进度

- termlib 的属性修正、鼠标 JNI/API、手势分类、Compose 接入、测试和文档已在 `test/mouse` 分支完成。
- ConnectBot 已在 `test/mouse` 分支升级到 `termlib 0.1.1`，完整自动验证通过。
- OPD2506、Android 16 实体设备上的真实 SSH/tmux 双 pane 核心验收通过。
- `org.connectbot:termlib:0.1.1` 尚未发布到 Maven Central；当前 ConnectBot 构建使用临时 Maven Local 构件完成验证。
- 纯 Shell 单指回滚和多会话横向切换仍需使用真实手指完成最终人工回归。

## 2. 目标与验收结果

完成后，以下行为必须成立：

1. 用户在 tmux 中执行 `set -g mouse on` 后，可以在目标 pane 上双指上下滑动并滚动 tmux 历史。
2. 双指中心点用于计算终端行列坐标；tmux 存在多个 pane 时，事件发送到手指所在的 pane。
3. 双指向下滑动产生 Wheel Up，查看更早内容；双指向上滑动产生 Wheel Down，返回较新内容。
4. 远端程序未启用终端鼠标模式时，不产生鼠标协议输出，现有双指缩放行为保持可用。
5. 在远端鼠标模式启用时，两指同向垂直移动识别为滚轮，明显改变两指间距仍识别为缩放。
6. 单指终端回滚、文本选择、超链接点击、输入法和会话横向切换不发生行为回归。
7. 鼠标协议字节由 libvterm 根据当前协议模式生成，不在 ConnectBot App 层手工拼接 SGR/X10 转义序列。

## 3. 当前实现分析

### 3.1 ConnectBot 边界

ConnectBot 在 `ConsoleScreen.kt` 中直接使用 `termlib` 提供的 `Terminal` Composable。终端内容、坐标计算和主要触摸手势均在 `termlib` 内部实现。ConnectBot 负责把 `TerminalEmulator` 产生的键盘输出写入 SSH 传输通道。

相关文件：

- `app/src/main/java/org/connectbot/ui/screens/console/ConsoleScreen.kt`
- `app/src/main/java/org/connectbot/service/TerminalBridge.kt`
- `gradle/libs.versions.toml`

ConnectBot 的默认终端类型为 `xterm-256color`，满足 tmux 鼠标协议的常见使用条件。

### 3.2 termlib 现状

`termlib 0.1.0` 当前行为：

- 单指垂直拖动用于本地 scrollback。
- 第二根手指在多点触控判定窗口内按下后，手势直接进入 Zoom。
- Zoom 循环同时计算缩放和两指平移，但不会生成终端鼠标事件。
- `TerminalEmulator` 与 `TerminalNative` 没有暴露鼠标移动或鼠标按钮方法。
- `VTERM_PROP_MOUSE` 会从 native 回调到 Kotlin，但 Kotlin 状态层目前忽略该属性。

### 3.3 libvterm 已有能力

`termlib` 内置的 libvterm 已经具备所需底层能力：

- 解析 `DECSET 1000/1002/1003` 鼠标跟踪模式。
- 解析 `DECSET 1005/1006/1015` 鼠标编码协议。
- 提供 `vterm_mouse_move()`。
- 提供 `vterm_mouse_button()`。
- 使用按钮 4 表示 Wheel Up，按钮 5 表示 Wheel Down。
- 鼠标模式未启用时，libvterm 会抑制鼠标按钮输出。

因此不需要自行实现 xterm 鼠标编码，只需要补齐 JNI、Kotlin API、状态跟踪和手势映射。

### 3.4 需要同时处理的属性编号问题

`termlib` 的 Kotlin 属性处理中存在硬编码的 VTerm 属性编号，部分判断与内置 `vterm.h` 的枚举顺序不一致。实施鼠标状态跟踪时，应使用具名常量替换 magic number，并为以下属性补充回归测试：

- `VTERM_PROP_TITLE = 4`
- `VTERM_PROP_CURSORSHAPE = 7`
- `VTERM_PROP_MOUSE = 8`

这项修正应限制在终端属性映射层，不扩展为无关重构。

## 4. 设计决策

### 4.1 功能放在 termlib 中

推荐在 `termlib` 内完成完整能力，ConnectBot 仅升级依赖版本。

原因：

- `termlib` 掌握准确的字符宽高、终端行列数和触摸坐标。
- `termlib` 可以读取远端启用的鼠标模式。
- libvterm 可以根据当前 X10、UTF-8、SGR 或 RXVT 模式生成正确字节。
- 可以在同一手势状态机中解决滚轮和缩放冲突。

不采用以下方案：

- 不在 `ConsoleScreen` 外层拦截触摸后调用 `TerminalBridge.sendBytes()` 拼接固定转义序列。
- 不假设远端始终使用 SGR 1006。
- 不以固定屏幕坐标发送滚轮事件。

### 4.2 自动启用，不新增 ConnectBot 设置项

当远端程序通过终端控制序列启用鼠标跟踪时，双指同向垂直手势自动作为滚轮候选；鼠标跟踪关闭时保持现有缩放行为。

这样 tmux 用户只需配置：

```tmux
set -g mouse on
```

首个版本不增加 ConnectBot 设置项和翻译字符串。若后续用户反馈需要强制关闭，可再增加独立偏好设置。

### 4.3 输入链路

```text
双指触摸
  -> Terminal 手势分类
  -> TerminalEmulator.dispatchMouseWheel
  -> TerminalNative JNI
  -> vterm_mouse_move/vterm_mouse_button
  -> libvterm 按当前协议生成字节
  -> onKeyboardInput
  -> TerminalBridge 串行写入通道
  -> SSH
  -> tmux
```

### 4.4 鼠标状态模型

在 `termlib` 中增加鼠标跟踪模式模型：

```text
NONE  = 0
CLICK = 1
DRAG  = 2
MOVE  = 3
```

收到 `VTERM_PROP_MOUSE` 时更新状态并触发终端快照更新。Compose 手势层通过快照读取当前模式，避免读取 native 私有状态或依赖非响应式字段。

建议将状态添加到内部 `TerminalSnapshot`，并为新字段提供 `NONE` 默认值，以减少现有测试构造快照时的修改范围。

### 4.5 鼠标 API

JNI 和 `TerminalNative` 内部增加通用鼠标移动、按钮派发能力；公开的 `TerminalEmulator` API 只暴露本功能所需的类型安全滚轮操作：

```kotlin
val mouseTrackingMode: MouseTrackingMode

fun dispatchMouseWheel(
    row: Int,
    col: Int,
    direction: MouseWheelDirection,
): Boolean
```

实现要求：

- `MouseTrackingMode` 表示 `None`、`Click`、`Drag`、`Move`。
- `MouseWheelDirection` 表示 `Up`、`Down`。
- 鼠标模式为 `None` 时返回 `false`，不调用 native，也不产生输出。
- Kotlin 层将 `row`、`col` 限制到当前终端尺寸内。
- 有效模式下，先更新鼠标位置，再由 native 层调用按钮 4 或 5。
- native 层沿用键盘派发的互斥锁；内部保留 modifier 位映射能力，但首个触摸滚轮版本传入无 modifier。
- 滚轮只发送按下事件；libvterm 已针对滚轮无 release 的常见行为处理。
- 不向公开 API 暴露未经约束的鼠标按钮整数。
- 不直接从 terminal property 回调中再次调用 native 方法，避免重入死锁。

### 4.6 双指手势仲裁

双指开始后先进入 `TwoFingerPending`，在达到阈值前不立即锁定为 Zoom。

状态转换规则：

```text
TwoFingerPending
  |-- 鼠标模式关闭 --------------------------> Zoom
  |-- 累计缩放变化达到 5% -------------------> Zoom
  |-- 垂直位移超过 touchSlop
  |   且 |Y| > |X| * 1.5
  |   且两指间距变化未达到缩放阈值
  |   且鼠标模式开启 ------------------------> MouseWheel
  `-- 手势结束且未达到阈值 -------------------> 结束，不发送事件
```

一旦锁定为 Zoom 或 MouseWheel，本次手势结束前不再切换，避免滚动过程中误触发缩放。

需要保留现有第二指触摸宽限逻辑，并评估当前 40ms 是否对双指滚轮过于严格。首轮实现可保留 40ms 以降低单指滚动回归风险；设备验证若发现双指难以触发，再单独调整并补充测试。

### 4.7 滚轮事件生成

- 使用当前两根已按下手指的中心点作为事件坐标。
- `col = centroid.x / baseCharWidth`。
- `row = centroid.y / baseCharHeight`。
- 行列值限制在当前 `rows`、`cols` 范围内。
- 累计两指平均垂直位移，建议初始每 `24.dp` 生成一个滚轮刻度。
- 每个 pointer event 最多发送 3 个刻度，剩余距离保留到后续 event，防止单帧突发大量 SSH 写入。
- 两指向下时发送按钮 4；两指向上时发送按钮 5，采用移动端自然滚动方向。
- MouseWheel 状态下不改变 ConnectBot 本地 scrollback 位置。

阈值应定义为具名常量，并通过真机 tmux 验证后再决定是否调整。

## 5. 影响文件

### 5.1 termlib 仓库

预计修改：

- `lib/src/main/cpp/Terminal.h`
- `lib/src/main/cpp/Terminal.cpp`
- `lib/src/main/java/org/connectbot/terminal/TerminalNative.kt`
- `lib/src/main/java/org/connectbot/terminal/TerminalEmulator.kt`
- `lib/src/main/java/org/connectbot/terminal/TerminalSnapshot.kt`
- `lib/src/main/java/org/connectbot/terminal/Terminal.kt`
- 新建 `lib/src/main/java/org/connectbot/terminal/MouseTrackingMode.kt`
- 新建 `lib/src/main/java/org/connectbot/terminal/MouseWheelDirection.kt`
- `lib/api.txt`
- `lib/src/test/java/org/connectbot/terminal/TerminalGestureTest.kt`
- 新建 `lib/src/test/java/org/connectbot/terminal/MouseInputTest.kt`
- 新建 `lib/src/main/java/org/connectbot/terminal/TwoFingerGestureClassifier.kt`
- 新建 `lib/src/test/java/org/connectbot/terminal/TwoFingerGestureClassifierTest.kt`
- `lib/README.md`
- `gradle.properties`

### 5.2 ConnectBot 仓库

预计修改：

- `gradle/libs.versions.toml`
- `CHANGELOG.md`

正常情况下不需要修改 `ConsoleScreen.kt` 或 `TerminalBridge.kt`。若最终 API 需要由 App 显式启用双指滚轮，才在 `ConsoleScreen.kt` 传入布尔参数；默认方案不需要该参数。

## 6. 执行波次与任务

### Wave 1A：补齐 libvterm 鼠标桥接

该计划与 Wave 1B 可并行，文件所有权不重叠。

#### 任务 1：先增加鼠标协议输出测试

- 类型：TDD
- 文件：
  - 新建 `lib/src/test/java/org/connectbot/terminal/MouseInputTest.kt`
- 动作：
  - 创建带 `onKeyboardInput` 捕获器的 `TerminalEmulator`。
  - 输入 `DECSET 1002` 与 `DECSET 1006`，派发鼠标位置和按钮 4/5。
  - 断言生成 SGR Wheel Up/Down 字节，包含正确的 1-based 行列坐标。
  - 输入 `DECRST 1002` 后再次派发，断言不生成字节。
  - 增加边界坐标 clamp 测试。
- 验证：测试在 API 尚未实现时先失败。
- 完成标准：测试明确覆盖开启、关闭、方向、坐标和协议输出。

#### 任务 2：实现 JNI 与类型安全的滚轮 API

- 类型：自动
- 文件：
  - `lib/src/main/cpp/Terminal.h`
  - `lib/src/main/cpp/Terminal.cpp`
  - `lib/src/main/java/org/connectbot/terminal/TerminalNative.kt`
  - `lib/src/main/java/org/connectbot/terminal/TerminalEmulator.kt`
  - 新建 `lib/src/main/java/org/connectbot/terminal/MouseTrackingMode.kt`
  - 新建 `lib/src/main/java/org/connectbot/terminal/MouseWheelDirection.kt`
  - `lib/api.txt`
- 动作：
  - 增加 native mouse move/button 方法和 JNI exports。
  - 调用 libvterm 的 `vterm_mouse_move()` 与 `vterm_mouse_button()`。
  - 复用现有键盘输入 modifier 映射和 native mutex。
  - 在公开 `TerminalEmulator` 接口增加只读 `mouseTrackingMode` 和类型安全的 `dispatchMouseWheel()`，并更新 Metalava API 签名。
  - `dispatchMouseWheel()` 在模式关闭时返回 `false`；有效模式下校验坐标、派发 mouse move，再派发按钮 4/5。
  - 不向公开 API 暴露原始鼠标按钮整数。
- 验证：运行 `MouseInputTest`，确认开启 1006 时字节正确、关闭时无输出。
- 完成标准：鼠标事件完整走 libvterm 输出回调，公开 API 类型安全，不存在 App 层协议拼接。

#### 任务 3：跟踪远端鼠标模式并修正属性常量

- 类型：自动
- 文件：
  - `lib/src/main/java/org/connectbot/terminal/TerminalEmulator.kt`
  - `lib/src/main/java/org/connectbot/terminal/TerminalSnapshot.kt`
  - `lib/src/test/java/org/connectbot/terminal/CursorAndModeEscapeTest.kt`
- 动作：
  - 定义具名 VTerm property 常量。
  - 正确处理 title、cursor shape 和 mouse property。
  - 在快照中保存 `MouseTrackingMode`，默认值为 `NONE`。
  - 确保模式改变会产生可观察的快照更新。
- 验证：输入相应控制序列，断言 title、cursor shape 和 mouse mode 状态正确。
- 完成标准：Compose 层可以可靠判断远端是否启用了鼠标报告，现有属性映射没有回归。

### Wave 1B：建立可测试的双指分类和滚轮量化逻辑

该计划不依赖 native API，可以与 Wave 1A 并行。

#### 任务 1：提取纯手势判定逻辑

- 类型：TDD
- 文件：
  - 新建 `lib/src/main/java/org/connectbot/terminal/TwoFingerGestureClassifier.kt`
  - 新建 `lib/src/test/java/org/connectbot/terminal/TwoFingerGestureClassifierTest.kt`
- 动作：
  - 将双指手势候选、方向锁定和滚轮距离累计提取为无 Compose 状态依赖的内部逻辑。
  - 输入包括“是否启用鼠标报告”的布尔值、累计 pan、累计 zoom、touch slop、滚轮步长和剩余距离；分类器不直接依赖 `MouseTrackingMode`，保证 Wave 1A 与 Wave 1B 可以独立开发。
  - 输出包括 `Pending`、`Zoom`、`MouseWheel` 和待派发滚轮刻度。
- 验证：先写失败测试，再实现最小逻辑使其通过。
- 完成标准：方向和阈值可用普通 JVM 测试稳定验证。

#### 任务 2：覆盖手势边界条件

- 类型：TDD
- 文件：
  - `lib/src/test/java/org/connectbot/terminal/TwoFingerGestureClassifierTest.kt`
- 动作：
  - 覆盖鼠标关闭时进入 Zoom。
  - 覆盖明显 pinch 优先于垂直 pan。
  - 覆盖垂直同向移动进入 MouseWheel。
  - 覆盖水平移动和阈值附近抖动不发送滚轮。
  - 覆盖方向反转后正确保留和消费累计余量。
  - 覆盖单次 pointer event 的滚轮刻度上限。
- 验证：运行该测试类。
- 完成标准：分类逻辑不会因为小幅手指抖动在缩放和滚轮之间切换。

### Wave 2：接入 Terminal Compose 手势状态机

依赖 Wave 1A 与 Wave 1B。

#### 任务 1：将 TwoFingerPending 接入 Terminal

- 类型：自动
- 文件：
  - `lib/src/main/java/org/connectbot/terminal/Terminal.kt`
  - `lib/src/main/java/org/connectbot/terminal/TwoFingerGestureClassifier.kt`
- 动作：
  - 将当前“检测到第二指即 Zoom”改为 Pending 后分类。
  - 鼠标模式关闭时保持现有 Zoom 路径。
  - MouseWheel 路径使用两指中心点计算 row/col，并调用 `dispatchMouseWheel()`。
  - Zoom 和 MouseWheel 状态均消费对应 pointer changes，避免父子 Modifier 重复处理。
  - 手势结束时复位累计量和临时状态。
  - 保持单指 scrollback、长按选择和 selection handle 的优先级。
- 验证：现有 `TerminalGestureTest` 全部通过。
- 完成标准：同一次双指手势只会进入一种稳定的终态。

#### 任务 2：增加 Compose 级双指滚轮测试

- 类型：TDD
- 文件：
  - `lib/src/test/java/org/connectbot/terminal/TerminalGestureTest.kt`
- 动作：
  - 模拟两指同时向下，断言产生 Wheel Up。
  - 模拟两指同时向上，断言产生 Wheel Down。
  - 在不同屏幕位置滑动，断言行列坐标随中心点变化。
  - 鼠标关闭时执行同样手势，断言无鼠标输出并保持缩放路径。
  - 模拟 pinch，断言无滚轮输出。
  - 覆盖第二指超过 40ms 到达时的现有行为，防止改变单指手势语义。
- 验证：运行 `TerminalGestureTest` 和 `MouseInputTest`。
- 完成标准：端到端 Compose 手势能够生成 libvterm 鼠标字节，且现有手势测试无回归。

#### 任务 3：更新 termlib 文档与 API 说明

- 类型：自动
- 文件：
  - `lib/README.md`
  - `lib/api.txt`
- 动作：
  - 将终端鼠标滚轮和双指交互列入功能说明。
  - 说明鼠标滚轮只在远端启用鼠标报告时生效。
  - 说明两指同向垂直移动与 pinch 的优先规则。
- 验证：Metalava API 检查和文档构建通过。
- 完成标准：对外 API 和用户交互文档与实现一致。

### Wave 3：termlib 完整验证与发布

依赖 Wave 2。

#### 任务 1：运行 termlib 验证集

- 类型：自动
- 文件：无新增文件
- 动作：
  - 运行 `./gradlew spotlessCheck build --no-configuration-cache`。
  - 如需单独定位失败，再分别运行 `./gradlew :lib:testDebugUnitTest`、`./gradlew :lib:lintDebug` 和 `./gradlew :lib:assembleRelease`。
  - 运行仓库配置的 Metalava/API 兼容性检查。
  - 运行 `git diff --check` 和格式检查。
- 验证：所有任务成功，无 JNI 崩溃、API 检查失败或格式问题。
- 完成标准：termlib 的 JVM、Compose、native 和发布构建全部通过。

#### 任务 2：使用 termlib test-app 做设备验证

- 类型：人工验证检查点
- 文件：如需演示入口，可修改 `test-app` 对应屏幕；不得将临时代码带入发布。
- 动作：
  - 在 Android 模拟器或真机验证双指滚轮方向、阈值和连续性。
  - 验证 pinch、单指 scrollback 和选择行为。
  - 检查快速滑动是否产生过量滚轮事件。
- 验证：记录设备、Android 版本和测试结果。
- 完成标准：手势可稳定触发，不需要异常同步按下两根手指，缩放无明显回归。

#### 任务 3：发布 termlib 新版本

- 类型：发布检查点
- 文件：
  - `gradle.properties`
- 动作：
  - 使用仓库现有 Gradle Release Plugin，将当前 `0.1.1-SNAPSHOT` 发布为 `0.1.1`；若该版本已被其他变更占用，则使用下一个可发布版本。
  - 完成 Maven Central 签名和发布。
  - 确认新构件及 Gradle Module Metadata 可解析。
- 验证：在干净 Gradle 缓存或独立示例工程解析实际发布的 `org.connectbot:termlib` 版本。
- 完成标准：ConnectBot 无需本地 AAR 或临时仓库即可下载新版本。

### Wave 4：ConnectBot 集成与 tmux 验收

依赖 Wave 3 发布完成。

#### 任务 1：升级依赖并记录变更

- 类型：自动
- 文件：
  - `gradle/libs.versions.toml`
  - `CHANGELOG.md`
- 动作：
  - 将 termlib 版本从 `0.1.0` 升级到已发布版本，预期为 `0.1.1`。
  - 在 Change Log 的 Added 或 Dependencies 中记录 tmux 双指鼠标滚轮支持。
  - 不修改 TerminalBridge 的串行写入设计。
- 验证：执行 Gradle dependency resolution 并确认解析到目标版本。
- 完成标准：ConnectBot 使用正式发布的 termlib 构件。

#### 任务 2：运行 ConnectBot 自动验证

- 类型：自动
- 文件：无新增文件
- 动作：
  - 运行 `git diff --check`。
  - 运行 `./gradlew spotlessCheck`。
  - 运行 `./gradlew :app:assembleOssDebug`。
  - 运行 `./gradlew lint`。
  - 运行 `./gradlew check test`。
- 验证：全部命令成功。
- 完成标准：依赖升级未导致编译、Lint、格式或现有测试回归。

#### 任务 3：在真实 tmux 会话中验收

- 类型：人工验证检查点
- 文件：无
- 动作：
  - 连接 SSH 后启动 tmux。
  - 执行 `tmux set -g mouse on`。
  - 创建水平和垂直分屏，在各 pane 生成足够多的输出。
  - 在不同 pane 上分别双指向下和向上滑动。
  - 关闭鼠标模式，验证不再发送滚轮并能继续使用缩放。
  - 退出 tmux，验证普通 Shell 单指 scrollback、选择、粘贴和输入正常。
- 验证：目标 pane 正确滚动，方向符合自然滚动预期，无跨 pane 误滚动。
- 完成标准：所有目标行为与第 2 节一致。

## 7. 依赖关系

```text
Wave 1A：native/Kotlin 鼠标桥接 ---------\
                                        -> Wave 2：Compose 手势接入
Wave 1B：手势分类与量化逻辑 -----------/              |
                                                       v
                                              Wave 3：termlib 发布
                                                       |
                                                       v
                                              Wave 4：ConnectBot 集成
```

Wave 1A 和 Wave 1B 可以并行执行。Wave 2 同时依赖两者；ConnectBot 依赖升级必须等待正式 termlib 构件可用。

## 8. 测试矩阵

| 场景 | 预期结果 |
| --- | --- |
| 普通 Shell，鼠标模式关闭，双指 pinch | 保持现有缩放行为，不发送鼠标字节 |
| 普通 Shell，鼠标模式关闭，双指垂直平移 | 不发送鼠标字节，不影响单指 scrollback |
| tmux `mouse on`，双指向下 | 发送 Wheel Up，查看更早历史 |
| tmux `mouse on`，双指向上 | 发送 Wheel Down，返回较新历史 |
| tmux `mouse on`，明显 pinch | 缩放，不发送滚轮 |
| tmux 多 pane，在左/右 pane 滑动 | 事件坐标落在对应 pane |
| 快速长距离滑动 | 连续滚动但没有单帧事件洪泛 |
| 手指轻微抖动、位移不足阈值 | 不发送滚轮 |
| 中途反向滑动 | 方向正确切换，累计余量不导致额外事件 |
| 文本选择激活后操作 selection handle | 保持选择拖动，不触发滚轮 |
| 会话横向切换开启 | 单指横向切换保持不变，双指垂直滚轮不切换会话 |
| `DECRST 1002/1003` 后滑动 | libvterm 不产生鼠标协议输出 |

## 9. 风险与缓解措施

### 9.1 双指缩放冲突

风险：当前双指立即进入 Zoom，新逻辑可能导致缩放误判为滚轮。

缓解：增加 Pending 状态、缩放阈值和方向锁定；一旦分类后不允许切换；同时保留 Compose 级 pinch 回归测试。

### 9.2 两指触摸时间窗口过短

风险：当前第二指宽限时间为 40ms，真实用户可能难以同时落指。

缓解：首版先保持现状控制回归范围；设备测试单独记录触发成功率。如果需要调整，必须同时覆盖“晚到第二指不打断单指滚动/点击”的测试。

### 9.3 滚轮过快或过慢

风险：tmux 默认每个 Wheel event 可能滚动多行，过密事件会造成跳动。

缓解：使用 dp 阈值、每帧事件上限和累计余量；在 test-app 与真实 tmux 中调校，避免依赖字体像素高度作为唯一阈值。

### 9.4 native 死锁或重入

风险：libvterm 鼠标函数会同步产生输出回调。

缓解：沿用键盘派发的锁与回调路径；属性回调只更新 Kotlin 状态，不从回调中反调 native；增加连续滚轮压力测试。

### 9.5 协议兼容性

风险：手工生成 SGR 序列会忽略远端选择的协议。

缓解：所有鼠标字节都由 libvterm 生成；测试至少覆盖 SGR 与禁用模式，并保留 libvterm 现有 X10/UTF-8/RXVT 支持。

### 9.6 跨仓库发布依赖

风险：ConnectBot 不能在 Maven Central 发布前引用正式版本。

缓解：先在 termlib 完成测试、设备验证和发布，再提交 ConnectBot 依赖升级；不提交本地 AAR、临时 Maven 仓库或 composite build 配置。

## 10. 完成定义

只有同时满足以下条件，功能才视为完成：

- termlib 鼠标 JNI/API、属性状态和手势分类全部有自动测试。
- termlib 完整测试、Lint、native 构建和 API 检查通过。
- 新 termlib 版本已发布并可从 Maven Central 解析。
- ConnectBot 依赖已升级，标准验证集通过。
- 真机或模拟器中的真实 tmux 多 pane 验收通过。
- 鼠标模式关闭时没有鼠标字节泄漏。
- pinch、单指 scrollback、文本选择和会话切换无回归。
- 未在 ConnectBot App 层新增固定鼠标转义序列实现。
