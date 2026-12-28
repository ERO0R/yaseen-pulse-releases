# Pulse support

[Quick start](README.md) · [الدليل العربي](README.ar.md) · [Full troubleshooting guide](https://pulse.yaseenlabs.com/docs/troubleshooting/)

## Microsoft Store edition

[Install from Microsoft Store](https://apps.microsoft.com/detail/9NGZK0TQ2CF5). The Store manages updates. The checksum instructions below apply to the direct installer and portable downloads.

Use one edition at a time. Before switching, disconnect Claude Code in the old edition and exit Pulse from its tray icon. Each edition keeps separate settings and history; these do not migrate automatically.

Before uninstalling the Store edition, choose **Disconnect** in Pulse Settings to restore Claude Code's settings. If you already uninstalled it, reinstall Pulse and choose Disconnect. If Claude cannot start Pulse, enable Yaseen Pulse in Windows **App execution aliases**.

### نسخة Microsoft Store

[التثبيت من المتجر](https://apps.microsoft.com/detail/9NGZK0TQ2CF5). يتولى المتجر التحديثات. تعليمات البصمات أدناه تخص التحميل المباشر فقط.

استخدم نسخة واحدة في كل مرة. قبل التبديل افصل ربط Claude Code من النسخة القديمة واخرج من أيقونة Pulse بجانب الساعة. لكل نسخة إعداداتها وسجلها، ولا ينتقلان تلقائيًا.

قبل إزالة نسخة المتجر اختر **فصل** من إعدادات Pulse لاستعادة إعدادات Claude Code. إذا أزلتها بالفعل، أعد تثبيتها ثم اختر فصل. وإذا تعذّر تشغيل Pulse من Claude، فعّله ضمن **الأسماء المستعارة لتنفيذ التطبيقات** في إعدادات Windows.

## Verify your download

Get the [Windows installer or portable app](https://github.com/ERO0R/yaseen-pulse-releases/releases/tag/v1.2.0). In PowerShell, switch to your download folder and run the line for the file you chose.

```powershell
Get-FileHash .\YaseenPulse-Setup.exe -Algorithm SHA256
Get-FileHash .\YaseenPulse.exe -Algorithm SHA256
```

Compare the full result with the corresponding entry in [SHA256SUMS.txt](https://github.com/ERO0R/yaseen-pulse-releases/releases/download/v1.2.0/SHA256SUMS.txt). If they differ, do not run the file. The 1.2.0 binaries are unsigned.

## Common questions

| Symptom | What to check |
| --- | --- |
| I cannot click the overlay | Press Ctrl + Alt + C to turn off click-through. If shortcuts are disabled, use the Pulse tray menu. |
| The window disappeared | Press Ctrl + Alt + P or check whether a fullscreen app is hiding it. |
| A session is missing | Open Intelligence → Check connections. Start the agent locally under the same Windows account. Remote, cloud and WSL sessions are outside the current scope. |
| Claude limits are missing or stale | In Settings, check the Claude Code connection. The limit depends on the agent refreshing its status line and reporting usage. |
| Progress is missing | Look for an agent plan. Without readable steps Pulse shows the current activity and elapsed time. |
| The time estimate is missing | Work estimates require three finished plan steps or six comparable past turns. Limit forecasts need five minutes of rising readings. |
| A handoff opens a regular chat | Select Codex mode in the ChatGPT desktop app. Copy the continuation prompt into the correct session if needed. |
| I see a silence alert during a build | Check the last operation and the build output. Pulse does not terminate jobs. |
| I want to update | Open [Releases](https://github.com/ERO0R/yaseen-pulse-releases/releases) and select a version. Preview builds are listed separately from the latest stable release. |

## Report a problem

[Open an issue](https://github.com/ERO0R/yaseen-pulse-releases/issues/new) in English or Arabic. Include the Pulse version, Windows version, agent and version, steps to reproduce, expected result and actual result. Use a small demo project when possible.

Issues are public. Remove private paths, project names, credentials and prompts from screenshots. Do not attach your session history, settings or handoff files. Read the [security guide](SECURITY.md) for private reports.

يمكنك كتابة البلاغ بالعربية. اذكر إصدار البرنامج ونظام التشغيل وخطوات تكرار المشكلة والنتيجة التي توقعتها وما حدث فعلاً. احذف أي بيانات خاصة قبل نشر الصور.
