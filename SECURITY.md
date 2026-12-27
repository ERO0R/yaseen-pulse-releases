# Privacy and security

## Private reports

Email **[info@yaseenlabs.com](mailto:info@yaseenlabs.com)** with the subject “Pulse security report”. Include the affected version, the impact and a minimal example that uses invented data. Keep sensitive details out of public issues. Never include passwords, API tokens, private project files or original session logs.

للإبلاغ عن مشكلة أمنية، راسلنا على البريد أعلاه مع رقم الإصدار ومثال ببيانات وهمية. تجنّب نشر تفاصيل المشكلة أو أي بيانات حساسة في البلاغات العامة.

## What stays on your device

Pulse reads the current user's local Claude Code and Codex session logs. It may read Git status, the branch and recent commit titles when preparing a handoff. Local history, settings, integration backups and checkpoints live under `%LOCALAPPDATA%\YaseenLabs\Pulse`.

- History defaults to 90 days. You can change retention, export it or clear it.
- Automatic checkpoints default to 20 per project. Change or disable them in Settings and delete saved checkpoints from Handoff.
- Checkpoints can include prompt excerpts, commands, paths and errors. Pattern-based filtering can miss unfamiliar secrets. Review text before sharing.
- The optional Claude Code connection adds hooks and a status line after making a backup. Protect the backup as you would your original settings.

## When data can leave your device

Pulse has no telemetry. Codex may contact OpenAI for usage readings. When you send a continuation prompt, the destination agent can read the handoff document and share its contents with its provider. The update action opens the Pulse website in your browser.

[Privacy policy](https://pulse.yaseenlabs.com/privacy/) · [سياسة الخصوصية](https://pulse.yaseenlabs.com/ar/privacy/) · [Verify a download](SUPPORT.md#verify-your-download)
