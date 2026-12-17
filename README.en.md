# Agent Universe

[简体中文](README.md) · [English](README.en.md)

Agent Universe brings your local coding Agents into one 3D office. See which sessions are running, which need a reply, and which have failed. Keep the desktop capsule nearby for quick checks.

## See it in action

https://github.com/user-attachments/assets/8a757697-7d54-4512-96ce-f14e946c13fc

This 16-second demo starts with all 12 desks occupied, then shows one session resuming and another finishing. It uses sample sessions in the Chinese interface.

<details>
<summary>View the full 12-desk office screenshot</summary>

![All 12 Agent Universe desks are occupied. Ten sessions are running, one is waiting for a reply, and one has failed.](docs/office-en.jpg)

</details>

## Download and run

1. Get `AgentUniverse-1.0.1-beta.1-Windows-x64-Setup.exe` from the [Windows x64 beta release](https://github.com/Leslie-project/AgentUniverse-Releases/releases/tag/v1.0.1-beta.1). The release also includes a SHA-256 checksum.
2. Run the installer and open **Agent Universe** from the Start menu. The installer includes the runtime.
3. Start a session in a coding Agent. If the office only shows a process, or you see no session yet, open **More → Agent processes → Connection diagnostics** to see which signals it can read.
4. Choose **More → Language** to switch between English and Simplified Chinese. Select **Web** in the desktop title bar to open the same local office in your browser.

This beta installer is unsigned. Download it here and verify its checksum. If an older development monitor is running, exit its window or press Ctrl+C in its terminal before you start the installed app.

## What you can do

- Open **Sessions** to see current state, execution time, projects, and parent and child sessions. Eligible local Codex sessions can open in Codex.
- Select **Collapse** in the mini window to show the capsule. **Waiting** and **Issues** open the matching sessions, with details expanded when there is one match.
- Use **More** to change the office decor, view the daily report and activity charts, or manage project groups.
- Select **Dispatch** to run a task through your installed, signed-in Codex CLI or Claude Code. Choose a project folder, enter the prompt, and confirm the task.

The office uses local logs, processes, and readable tool events. Available states vary by Agent and version. To report a problem, open an [issue](https://github.com/Leslie-project/AgentUniverse-Releases/issues) with your Windows and Agent versions, the expected state, and diagnostics you can share.
