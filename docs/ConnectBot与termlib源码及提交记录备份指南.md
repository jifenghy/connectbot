# ConnectBot 与 termlib 源码及提交记录备份指南

## 1. 文档目的

本文记录 tmux 触摸滚轮功能涉及的仓库关系、本地提交、GitHub 备份方式以及在新环境中恢复构建的步骤，避免只保存 ConnectBot 仓库而遗漏实际的终端手势源码。

记录日期：2026-08-10。

当前修改仅保存在本地 Git 仓库，尚未推送到任何个人 GitHub 仓库。

## 2. 为什么修改分布在两个目录

ConnectBot 已将终端模拟、终端渲染和触摸手势等能力拆分到独立的 termlib 项目中，因此本功能天然跨越两个 Git 仓库：

```text
ConnectBot 仓库
├── Android SSH 客户端源码
├── 集成文档
└── 引用 org.connectbot:termlib:0.1.1-SNAPSHOT
                         │
                         ▼
termlib 仓库
├── 终端手势状态机
├── 单指和双指鼠标滚轮实现
├── libvterm/JNI 鼠标输入接口
└── 单元测试与使用说明
```

对应的本地目录如下：

| 内容 | 本地目录 | Git 仓库 |
| --- | --- | --- |
| ConnectBot 应用与集成记录 | `/home/duqs/ai/github/connectbot` | `connectbot/connectbot` |
| 终端滚轮实现与测试 | `/home/duqs/ai/github/termlib` | `connectbot/termlib` |
| 本地构建后的 termlib 构件 | `/home/duqs/.m2/repository/org/connectbot/termlib` | 不是 Git 仓库 |

`~/.m2` 中的 AAR 只是根据 termlib 源码生成的本地构件，不包含完整提交历史，不应将它作为源码备份。

## 3. 当前本地分支和提交

两个仓库当前均使用 `test/mouse` 分支，工作区在本文创建前均为干净状态。

### 3.1 ConnectBot 仓库

当前分支：`test/mouse`。

相对于官方 `main` 增加的相关提交：

```text
1f62d9a8 docs: 添加 tmux 双指滚轮修改方案
e881b083 docs: 添加当前项目分析文档
4f308899 docs: 添加安全性与数据外传分析文档
38737e57 build(deps): 升级 termlib 到 0.1.1
6dbd09f2 docs(mouse): 记录双指滚轮真机验收
740a036e build(deps): 使用 termlib 本地快照
```

其中 `740a036e` 将 ConnectBot 的 termlib 依赖切换为 `0.1.1-SNAPSHOT`，使本地构建明确使用包含单指 tmux 滚轮功能的快照构件。

### 3.2 termlib 仓库

当前分支：`test/mouse`。

相对于官方 `main` 增加的功能提交：

```text
f2966ef test(terminal): 添加终端属性回归测试
b3b37cf fix(terminal): 修正终端属性并暴露鼠标模式
601a913 test(mouse): 添加滚轮协议失败测试
5d8af5d feat(mouse): 接通 libvterm 终端滚轮输入
70756b0 test(gesture): 添加双指分类失败测试
71d4f8a feat(gesture): 实现双指滚轮手势分类器
e6e6609 feat(gesture): 双指滑动发送终端鼠标滚轮
b70e70c docs(mouse): 补充双指滚轮使用说明
a7eb5ff fix(gesture): tmux 鼠标模式支持单指滚轮
```

实际的单指滚轮源码位于 termlib 的 `a7eb5ff` 提交中。ConnectBot 仓库只记录依赖版本，不会重复保存 termlib 内部源码。

## 4. 推荐的 GitHub 保存方式

推荐在个人 GitHub 账号下保存两个独立仓库：

```text
<GitHub 用户名>/connectbot
<GitHub 用户名>/termlib
```

这样可以完整保留两个上游项目各自的 Git 历史，也方便以后分别同步官方更新。

### 4.1 在 GitHub 准备仓库

可选择以下任一方式：

1. 在 GitHub 上分别 fork `connectbot/connectbot` 和 `connectbot/termlib`。
2. 在个人账号下创建两个空仓库，再将本地完整历史推送过去。

优先推荐 fork，方便以后从官方仓库同步更新。

### 4.2 为 ConnectBot 添加个人远程

当前 `origin` 指向官方仓库：

```text
https://github.com/connectbot/connectbot.git
```

保留 `origin` 用于跟踪官方更新，另加名为 `personal` 的个人远程：

```bash
git -C /home/duqs/ai/github/connectbot remote add personal \
  git@github.com:<GitHub 用户名>/connectbot.git
```

如果已经存在 `personal`，先检查地址，不要重复添加：

```bash
git -C /home/duqs/ai/github/connectbot remote -v
```

推送当前功能分支：

```bash
git -C /home/duqs/ai/github/connectbot push -u personal test/mouse
```

### 4.3 为 termlib 添加个人远程

当前 `origin` 指向官方仓库：

```text
https://github.com/connectbot/termlib.git
```

添加个人远程：

```bash
git -C /home/duqs/ai/github/termlib remote add personal \
  git@github.com:<GitHub 用户名>/termlib.git
```

检查地址并推送当前功能分支：

```bash
git -C /home/duqs/ai/github/termlib remote -v
git -C /home/duqs/ai/github/termlib push -u personal test/mouse
```

### 4.4 上传后检查

在两个 GitHub 仓库页面分别确认：

1. `test/mouse` 分支存在。
2. ConnectBot 分支最新提交为 `740a036e` 或其后续提交。
3. termlib 分支包含 `a7eb5ff`。
4. termlib 中可以直接查看 `Terminal.kt`、`TerminalGestureTest.kt` 和相关鼠标输入源码。
5. GitHub 上没有意外上传密钥、签名文件、Gradle 用户目录或其他本地隐私文件。

## 5. 在新机器恢复源码和构建

恢复时必须先准备 termlib，再构建 ConnectBot。

### 5.1 克隆并发布 termlib 本地快照

```bash
git clone --branch test/mouse \
  git@github.com:<GitHub 用户名>/termlib.git

cd termlib
./gradlew :lib:publishToMavenLocal
```

termlib 当前默认版本为 `0.1.1-SNAPSHOT`。快照发布到 Maven Local 时不需要正式发布使用的 GPG 签名。

发布后应存在类似文件：

```text
~/.m2/repository/org/connectbot/termlib/0.1.1-SNAPSHOT/
├── termlib-0.1.1-SNAPSHOT.aar
├── termlib-0.1.1-SNAPSHOT.pom
└── termlib-0.1.1-SNAPSHOT.module
```

### 5.2 克隆并构建 ConnectBot

```bash
git clone --branch test/mouse \
  git@github.com:<GitHub 用户名>/connectbot.git

cd connectbot
./gradlew :app:assembleOssDebug --refresh-dependencies
```

生成的 APK 位于：

```text
app/build/outputs/apk/oss/debug/app-oss-debug.apk
```

### 5.3 常见恢复问题

如果 Gradle 报告找不到 `org.connectbot:termlib:0.1.1-SNAPSHOT`：

1. 确认已在 termlib 仓库执行 `./gradlew :lib:publishToMavenLocal`。
2. 确认 ConnectBot 根构建配置仍包含 `mavenLocal()`。
3. 确认 `gradle/libs.versions.toml` 中的 termlib 版本为 `0.1.1-SNAPSHOT`。
4. 使用 `--refresh-dependencies` 清除旧依赖解析结果后重试。

## 6. 哪些内容需要上传

必须保存：

- 两个仓库的完整 Git 历史。
- 两个仓库的 `test/mouse` 分支。
- ConnectBot 中的依赖版本和验收文档。
- termlib 中的 Kotlin、C++、JNI、测试和 README 修改。

通常不需要上传：

- `/home/duqs/.m2` 中的 Maven Local 缓存。
- `.gradle` 和各模块的 `build` 目录。
- 生成的 APK、AAR、测试报告和 Lint 报告。
- Android SDK、NDK 或本机 Gradle 缓存。
- SSH 私钥、GitHub Token、Maven Central 密钥和 GPG 私钥。

APK 或 AAR 如需长期归档，可作为 GitHub Release 附件保存，但不应代替源代码仓库。

## 7. 单仓库管理的可选方案

如果以后希望从 ConnectBot 一个入口获取全部源码，可考虑将个人 termlib 仓库作为 Git submodule 加入 ConnectBot，并进一步配置 Gradle composite build。

这种方案的优点是 ConnectBot 可以固定到某个 termlib 提交；缺点是克隆时必须使用 `--recurse-submodules`，同时还需要额外调整 Gradle 依赖替换配置。

在目前只要求本地开发和保存记录的情况下，保留两个独立 GitHub 仓库并通过 Maven Local 构建，改动最小，也最容易与官方上游同步。

不建议直接把 termlib 目录复制进 ConnectBot 后删除其 `.git`，因为这种方式容易丢失 termlib 的独立提交历史。

## 8. 后续同步官方更新

保留官方仓库为 `origin`，个人仓库为 `personal`。同步前先确认工作区干净：

```bash
git status --short --branch
git fetch origin
```

不要直接在未检查冲突的情况下把官方 `main` 强制覆盖到功能分支。可根据需要选择 merge 或 rebase，并在操作前为当前分支创建备份分支。

## 9. 备份完成检查清单

- [ ] 个人 GitHub 中存在 ConnectBot 仓库。
- [ ] 个人 GitHub 中存在 termlib 仓库。
- [ ] 两个仓库均已推送 `test/mouse` 分支。
- [ ] ConnectBot 能看到 `740a036e` 及后续提交。
- [ ] termlib 能看到 `a7eb5ff` 及之前的滚轮实现提交。
- [ ] 新环境能从 termlib 生成 `0.1.1-SNAPSHOT` 本地构件。
- [ ] ConnectBot 能使用该快照构件生成 OSS Debug APK。
- [ ] 未上传密钥、Token、Gradle 缓存或 Maven Local 缓存。
