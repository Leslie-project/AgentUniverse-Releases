# Agent 宇宙 · Agent Universe

[简体中文](README.md) · [English](README.en.md)

Agent 宇宙把本机多个 AI 编程工具的会话放进同一间 3D 办公室。谁在执行、谁在等回复、哪个会话出错，可以从工位或桌面胶囊里看见。

## 运行演示

https://github.com/user-attachments/assets/8a757697-7d54-4512-96ce-f14e946c13fc

这段 16 秒的演示使用示例会话。画面从 12 个工位全坐满开始，随后展示待回复的会话恢复执行，以及另一条会话完成后工位的变化。

<details>
<summary>查看 12 个工位的完整截图</summary>

![Agent 宇宙的 12 个工位全部坐满。10 个会话执行中，1 个等待回复，1 个出错。](docs/office-zh-CN.jpg)

</details>

## 下载并运行

1. 从 [Windows x64 公测版](https://github.com/Leslie-project/AgentUniverse-Releases/releases/tag/v1.0.1-beta.1) 下载 `AgentUniverse-1.0.1-beta.1-Windows-x64-Setup.exe`。发行页提供 SHA-256 校验文件。
2. 双击安装包，从开始菜单打开 **Agent Universe**。运行时已随安装包提供。
3. 打开已安装的编程 Agent 并运行一条会话。若看板上只有进程或暂时没有会话，打开 **更多 → 进程空间 → 接入检查** 查看信号来源和读取结果。
4. 在 **更多 → 界面语言** 选择简体中文或 English。桌面标题栏的 **网页版** 可在浏览器打开同一个本机办公室。

当前公测包未签名，建议从本发行页下载并核对校验值。若仍运行开发版的旧监测服务，请先退出旧窗口或在其终端按 Ctrl+C，再启动安装版。

## 可以做什么

- 从 **会话** 看当前状态、执行时长、项目和上下级关系。有条件时可跳到原 Codex 会话。
- 在迷你窗点 **收起** 进入胶囊。点 **待回复** 或 **异常** 可直达对应的会话列表。只有一条时直接展开详情。
- 在 **更多** 切换办公室风格、查看工作日报和活动图，或管理项目组。
- 点 **派发** 可调用已单独安装并登录的 Codex CLI 或 Claude Code。选好项目文件夹、填写任务，再确认提交。

看板结合本机日志、进程和可读的工具事件。各工具及版本提供的状态不同。遇到问题请提交 [Issue](https://github.com/Leslie-project/AgentUniverse-Releases/issues)，注明 Windows 版本、Agent 版本、预期状态和接入检查中可公开的结果。
