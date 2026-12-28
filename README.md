<p align="center">
  <a href="https://pulse.yaseenlabs.com/demo/"><img src="images/Pulse-Handoff-en.gif" width="100%" alt="An 18-second demo. Find Claude Code running tests, review the project handoff, then continue in Codex."></a>
</p>

<p align="center">
  <a href="https://github.com/ERO0R/yaseen-pulse-releases/releases/tag/v1.2.0"><img alt="Preview 1.2.0" src="https://img.shields.io/badge/preview-1.2.0-de9471?style=flat-square"></a>
  <a href="https://github.com/ERO0R/yaseen-pulse-releases/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ERO0R/yaseen-pulse-releases?style=flat-square&amp;color=b9f65a&amp;label=stars"></a>
  <a href="https://github.com/ERO0R/yaseen-pulse-releases/releases"><img alt="GitHub release asset downloads across all versions" src="https://img.shields.io/github/downloads/ERO0R/yaseen-pulse-releases/total?style=flat-square&amp;color=b9f65a&amp;label=GitHub%20downloads"></a>
</p>

<p align="center">
  <strong>Windows x64 &nbsp; · &nbsp; English & العربية</strong> &nbsp; · &nbsp; <a href="https://raw.githubusercontent.com/ERO0R/yaseen-pulse-releases/main/images/Pulse-Handoff-en.mp4">18-second video</a><br>
  <a href="README.ar.md" dir="rtl"><b>الدليل العربي</b></a> &nbsp; · &nbsp; <a href="https://pulse.yaseenlabs.com/demo/">Interactive demo</a> &nbsp; · &nbsp; <a href="https://pulse.yaseenlabs.com/docs/">Docs</a> &nbsp; · &nbsp; <a href="CHANGELOG.md">Release history</a>
</p>

# Yaseen Pulse

Watch **Claude Code** and **Codex** work side by side on Windows. Pulse compares the time left on a task with the time left before a usage limit. If the limit looks closer, you can prepare a handoff while the first agent is still working.

**[Get Yaseen Pulse from Microsoft Store](https://apps.microsoft.com/detail/9NGZK0TQ2CF5)** — now available for Windows x64. Microsoft Store manages installation and updates.

The direct installer and portable downloads remain available below. Their unsigned-file warning applies to those downloads.

**[Download the installer](https://github.com/ERO0R/yaseen-pulse-releases/releases/download/v1.2.0/YaseenPulse-Setup.exe)** &nbsp; · &nbsp; [Portable app](https://github.com/ERO0R/yaseen-pulse-releases/releases/download/v1.2.0/YaseenPulse.exe) &nbsp; · &nbsp; [Release notes and checksums](https://github.com/ERO0R/yaseen-pulse-releases/releases/tag/v1.2.0)

> This preview was tested on Windows 11 x64. Windows 10 22H2 x64 remains unverified. The files are unsigned, so Windows SmartScreen may display a warning. [Verify your download](SUPPORT.md#verify-your-download) before running it.

## Get started

1. Run the installer for your Windows account, or open the portable app. Pulse uses .NET Framework 4.8.
2. Start a local Claude Code or Codex CLI session. For Claude usage limits, enable **Connect Claude Code**. Pulse backs up your Claude settings before adding hooks and a status line.
3. Press **Ctrl + Alt + D** to open Mission Control. Select your project and choose **Pin** to keep it in view.

Want to explore with sample sessions first? Run `.\YaseenPulse.exe --demo --mission` from the portable app's folder. Add `--ar` to try the Arabic interface.

## Read the timeline

![Mission Control showing Claude Code running tests and Codex building a second project](images/dashboard.png)

In this example, Claude has **30–105 minutes** of work left and may reach its limit in **50–65 minutes**. The ranges overlap, so Pulse calls it too close to tell. Without a plan, you see activity and elapsed time instead of a completion percentage.

**Nano mode** keeps both sessions visible in one line. Switch with **Ctrl + Alt + M**.

![Nano overlay with two projects, plan steps, usage and reset timers](images/mini-mode.png)

## Hand off a project

1. Choose a session and open **Handoff**. Pick **Compact** or **Detailed**.
2. Review the objective, completed steps, errors and next actions. Evidence labels distinguish what Pulse verified, what the agent reported and what Pulse inferred.
3. Edit sensitive or outdated details. Select **Continue with Codex** or **Continue with Claude**, then review the prompt in the destination app and press Enter yourself.

![The editable Handoff document with evidence labels, agent choices and checkpoint history](images/handoff.png)

Switch the ChatGPT desktop app to **Codex mode** first. If the link opens the wrong mode, use **Copy continuation prompt**. You can also export Markdown or JSON. Restoring a checkpoint restores the document only. Your project files stay unchanged.

## Find the session that needs you

![Intelligence view with four local projects, connection status and the selected session’s latest steps](images/intelligence.png)

**Intelligence** groups sessions by project. See which agent is waiting for an answer, which command keeps failing and when each connection last reported activity. A long pause is a reason to check in. Pulse never stops the process for you.

<details>
<summary><strong>Overlay controls and keyboard shortcuts</strong></summary>

| Shortcut | Action |
| --- | --- |
| Ctrl + Alt + P | Show or hide Pulse |
| Ctrl + Alt + M | Switch between the full overlay and Nano |
| Ctrl + Alt + D | Open Mission Control |
| Ctrl + Alt + C | Let clicks pass through the overlay, or restore interaction |

![Settings for opacity, window placement, click-through and alerts](images/settings.png)

</details>

<details>
<summary><strong>Arabic interface and more screenshots</strong></summary>

![Arabic Mission Control with right-to-left navigation and the activity timeline](images/ar-dashboard.png)

[Arabic guide](README.ar.md) · [Screenshot gallery](images/README.md)

</details>

## Privacy and support

Pulse reads local session logs for the current Windows user. It has no Pulse account or telemetry. Automatic checkpoints are enabled by default and retain up to 20 per project. They can include excerpts of prompts, commands and errors. Review every handoff before sharing it with another provider.

[Privacy and security](SECURITY.md) · [Troubleshooting](SUPPORT.md) · [Report a bug](https://github.com/ERO0R/yaseen-pulse-releases/issues/new) · [Website](https://pulse.yaseenlabs.com/)

---

Built by **[Yaseen Labs](https://yaseenlabs.com/)**. This repository hosts Windows releases and documentation. The application source is maintained separately. All screenshots use demonstration data.

[MIT license](LICENSE) · [Font licenses](FONT_LICENSES.txt)
