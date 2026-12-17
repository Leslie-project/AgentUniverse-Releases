# Agent 宇宙 · Agent Universe

[简体中文](README.md) · [English](README.en.md)  
[下载 Windows x64 公测版](https://github.com/Leslie-project/AgentUniverse-Releases/releases/tag/v1.0.1-beta.1) · [版本记录](https://github.com/Leslie-project/AgentUniverse-Releases/releases) · [反馈问题](https://github.com/Leslie-project/AgentUniverse-Releases/issues)

**给同时跑着的 AI 编程会话，安排一间 3D 办公室。**

一条会话在跑测试，另一条在等你确认，还有一条刚刚报错。不用挨个切回终端，打开 Agent 宇宙，先看哪个工位需要你。想专心写代码时，把办公室收成一枚桌面胶囊。

## 16 秒看懂这间办公室

https://github.com/user-attachments/assets/8a757697-7d54-4512-96ce-f14e946c13fc

演示使用的是**示例会话**。开场 12 个工位坐满：10 条执行中、1 条待回复、1 条异常。留意那条等回复的会话怎样恢复执行，以及另一条任务完成后工位的变化。

如果内嵌播放器没加载，可以[下载原演示视频（MP4）](https://github.com/Leslie-project/AgentUniverse-Releases/releases/download/v1.0.1-beta.1/AgentUniverse-Live-Demo.mp4)。

<details>
<summary>展开查看 12 个工位的完整截图</summary>

![Agent 宇宙的 12 个工位全部坐满。10 个会话执行中，1 个等待回复，1 个出错。](docs/office-zh-CN.jpg)

</details>

## 第一次运行

1. 打开 [v1.0.1-beta.1 发行页](https://github.com/Leslie-project/AgentUniverse-Releases/releases/tag/v1.0.1-beta.1)，在 **Assets** 下载 `AgentUniverse-1.0.1-beta.1-Windows-x64-Setup.exe` 和对应的 `.sha256` 校验文件。请选择安装包，不用下载 GitHub 自动生成的 `Source code` 压缩包。
2. 核对校验值后运行安装包，从 Windows 开始菜单打开 **Agent Universe**。安装包已包含本机监测服务和桌面运行时。
3. 在你平时用的编程 Agent 里启动一条任务，再打开 **会话**，看项目名和执行状态是否与刚才的任务对应。只看到进程？先看下方的「接入检查」。

> **公测说明**：当前安装包未签名。SHA-256 可用于比对文件是否与发行页提供的校验值一致，不能替代发布者签名。

<details>
<summary>如何在 Windows 上核对 SHA-256？</summary>

在安装包所在文件夹打开 PowerShell，运行：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\AgentUniverse-1.0.1-beta.1-Windows-x64-Setup.exe' | Select-Object -ExpandProperty Hash
```

将输出与发行页校验文件里的哈希值比对，字母大小写不影响结果。如果不一致，请不要运行该文件。

</details>

## 从全局看到具体会话

| 你想知道 | 去哪里看 |
| --- | --- |
| 哪些任务还在跑？ | 在 **3D 办公室** 看工位状态，再到 **会话** 查看执行时长、所属项目和父子会话关系。 |
| 谁在等我，哪里出错了？ | 在迷你窗点 **收起**，从胶囊点 **待回复** 或 **异常**。有多条时显示对应列表，只有一条时直接展开详情。 |
| 同一个工具开了好几条会话，该回哪一条？ | 在详情里核对项目和会话关系。符合跳转条件的本机 Codex 会话可以回到原会话。 |
| 今天主要忙了什么？ | 在 **更多** 查看工作日报和活动图，也可以在这里管理项目组、切换办公室风格。 |

**想把办公室放在副屏？** 点击桌面标题栏的 **网页版**，在浏览器里打开同一个本机办公室。中英文可在 **更多 → 界面语言** 中切换。

## 从办公室派发任务

如果已单独安装并登录 **Codex CLI** 或 **Claude Code**，可以在 **派发** 中选择工具和项目文件夹，填写任务，核对后再确认提交。

第一次可以选一个测试项目，试试这条任务：

> 请阅读这个项目的 README，列出本地启动步骤和所需的环境变量名称。不要读取密钥值，不要运行项目或修改文件。

提交后回到 **会话**，核对任务归属。编程工具和登录仍需单独准备。

## 接入检查：为什么看得到进程，却没有工位？

**进程说明工具正在运行；会话才说明它在做哪件事。** Agent 宇宙结合本机进程、日志和可读取的工具事件识别会话。不同工具和版本提供的信号不同，能检测到进程，不一定能读到具体任务或完整状态。

- **只有进程或没有会话**：确认工具中确实有一条正在运行的任务，打开 **更多 → 进程空间 → 接入检查**，查看信号来源和读取结果。
- **找不到跳转入口**：查看状态和打开原会话是两项能力，并非所有会话都支持跳转。
- **从开发版切到安装版**：如果旧监测服务仍在运行，先退出旧窗口，或在它所在的终端按 `Ctrl+C`，再启动安装版。

## 反馈问题

请先在 [Issues](https://github.com/Leslie-project/AgentUniverse-Releases/issues) 搜索相同现象。如果还没有记录，可以复制下面的模板：

```text
Windows 版本：
Agent Universe 版本：
编程工具名称和版本：
复现步骤：
预期状态 → 实际状态：
接入检查结果（已脱敏）：
```

Issue 是公开的。提交前请遮住用户名、本机路径、私有项目名和会话正文，不要上传密钥、令牌或整份原始日志。
