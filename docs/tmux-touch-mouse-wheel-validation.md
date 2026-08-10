# ConnectBot 双指滚轮验收记录

## 1. 当前结论

双指滚轮的核心实现、自动测试和实体设备 tmux 核心场景已经通过验证：

- 双指向下产生 Wheel Up，tmux 查看更早历史。
- 双指向上产生 Wheel Down，tmux 返回较新内容。
- 事件坐标来自双指中心点，可以命中中心点所在的不同 pane。
- tmux 关闭鼠标模式后，同样手势不产生 SSH 鼠标输入。
- 明显 pinch 保持缩放路径，不产生滚轮输入。
- 长按文本选择仍可进入选择状态。

功能暂不满足正式发布完成条件，原因是 `termlib 0.1.1` 尚未发布到 Maven Central，纯 Shell 单指回滚和多会话横向切换也仍需真实手指完成最终人工回归。

## 2. 验收环境

- 验收日期：2026-08-10
- Android 设备：OPD2506
- Android 版本：16，API 36
- 物理分辨率：2120 × 3000；验收时使用横屏
- ConnectBot 分支：`test/mouse`
- ConnectBot 集成提交：`38737e57 build(deps): 升级 termlib 到 0.1.1`
- termlib 分支：`test/mouse`
- termlib 当前提交：`b70e70c docs(mouse): 补充双指滚轮使用说明`
- tmux 版本：3.2a
- SSH 链路：ConnectBot OSS Debug → adb reverse → 临时本机 SSH 服务 → 真实 tmux 会话
- 依赖来源：临时 Maven Local 中的 `org.connectbot:termlib:0.1.1`

临时 SSH 服务只监听本机回环地址，验收结束后会删除服务脚本、adb reverse 映射和 tmux 测试会话，不作为项目代码提交。

## 3. 自动验证

### 3.1 termlib

执行：

```text
./gradlew spotlessCheck build --no-configuration-cache
```

结果：`BUILD SUCCESSFUL`，224 个任务完成。验证范围包含 JVM/Compose 测试、Lint、Metalava/API 检查、四 ABI native Debug/Release 构建、AAR 和 test-app。

### 3.2 ConnectBot

执行：

```text
git diff --check
./gradlew spotlessCheck :app:assembleOssDebug lint check test
```

结果：`BUILD SUCCESSFUL in 12m 8s`，178 个任务完成。

依赖解析确认 `ossDebugRuntimeClasspath` 唯一使用：

```text
org.connectbot:termlib:0.1.1
```

## 4. 实体设备 tmux 验收

测试会话建立左右两个 pane，各生成 240 行输出，并执行：

```tmux
set -g mouse on
```

### 4.1 双指向下产生 Wheel Up

向下滑动时，SSH 服务捕获到由 libvterm 生成的 SGR 鼠标字节，例如：

```text
ESC [ < 64 ; 69 ; 28 M
ESC [ < 64 ; 69 ; 34 M
ESC [ < 64 ; 69 ; 43 M
```

其中按钮码 64 为 Wheel Up，行列坐标随双指中心点移动。tmux 目标 pane 进入 copy-mode，滚动位置由底部变为 25。

### 4.2 双指向上产生 Wheel Down

向上滑动时捕获到按钮码 65，例如：

```text
ESC [ < 65 ; 69 ; 40 M
ESC [ < 65 ; 69 ; 35 M
ESC [ < 65 ; 69 ; 26 M
```

目标 pane 的滚动位置回到底部并退出 copy-mode。

### 4.3 双指中心点选择目标 pane

使用相同的双指中心列 69，调整 tmux 左右 pane 边界后分别验证：

| pane 布局 | 中心点归属 | 验收结果 |
| --- | --- | --- |
| 左 pane 90 列，右 pane 45 列 | 左 pane | 仅左 pane 进入 copy-mode，滚动位置为 25 |
| 左 pane 45 列，右 pane 90 列 | 右 pane | 仅右 pane 进入 copy-mode，滚动位置为 25 |

结果证明事件不是固定发送到当前活动 pane，而是由双指中心点的终端坐标决定目标 pane。

### 4.4 鼠标关闭时不产生协议输出

执行：

```tmux
set -g mouse off
```

再次执行同样的双指垂直滑动后：

- SSH 服务没有收到任何客户端输入字节。
- 左右 pane 均未进入 copy-mode。
- tmux 滚动位置保持不变。

### 4.5 pinch 与文本选择回归

- tmux 鼠标开启时执行明显 pinch，手势保持期间终端内容按中心点放大；SSH 服务没有收到鼠标滚轮字节，松手后画面恢复原比例。
- 长按终端文本后正常显示选择手柄和复制按钮；SSH 服务没有收到输入字节。

## 5. 尚待完成

### 5.1 正式构件发布

截至 2026-08-10，以下地址返回 HTTP 404：

```text
https://repo.maven.apache.org/maven2/org/connectbot/termlib/0.1.1/termlib-0.1.1.pom
```

正式完成前仍需：

1. 将 termlib 功能分支合入发布分支。
2. 由具备签名密钥和 Maven Central 凭据的发布环境上传 `0.1.1`。
3. 在不使用 Maven Local 的干净环境重新解析依赖并构建 ConnectBot。

### 5.2 最终人工回归

自动测试已覆盖单指滑动、选择、pinch 和第二指宽限路径；实体设备验收还需使用真实手指补充：

1. 普通 Shell 的单指 scrollback，并确认上下方向和惯性正常。
2. 创建两个 ConnectBot 会话后验证单指横向切换。
3. 使用真实手指重复双指滚轮，记录 40ms 第二指宽限是否影响触发稳定性。

本次自动化触摸注入能够证明协议、方向、中心坐标、tmux pane 路由和手势仲裁，但不能替代对真实落指时间差和手感的人工判断。
