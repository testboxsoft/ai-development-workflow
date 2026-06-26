# Troubleshooting Guide

This document records issues encountered during the AI development workflow setup and the steps taken to resolve them.

---

## Claude Code Webview ServiceWorker Error

### Symptom

When opening the Claude Code extension in Cursor, the webview tab stays blank and a toast notification appears:

```
Error loading webview: Error: Could not register service worker: InvalidStateError: Failed to register a ServiceWorker: The document is in an invalid state..
```

![Claude Code webview error](evidence/05-claude-webview-error.png)

This occurs even with no workspace folder open, so it is **not caused by repository configuration**.

### Root Cause

Cursor (like VS Code) uses Electron webviews that register an internal Chromium Service Worker. The error means that registration failed, usually due to one of:

- Stale or corrupted Service Worker cache in Cursor's app data
- Orphaned Cursor background processes from a previous session
- Cursor-specific webview tab restore issues with the Claude Code extension

This is a Cursor/Electron infrastructure issue, not a problem with your project files.

### Environment When Observed

| Component | Value |
| --------- | ----- |
| OS | Windows 11 Home 25H2 |
| Cursor | v3.9.8 (Stable) |
| Extension | Claude Code for VS Code (Anthropic) |

---

## Fix Procedure

Work through these stages in order. Stop and verify after each stage before escalating.

### Stage 1 — Clean process restart

1. Close all Cursor windows.
2. Open **Task Manager** and end every process named `Cursor`, `cursor`, or `Cursor Helper`.
3. Reopen Cursor **without** "Run as administrator".
4. Close any auto-restored Claude Code tabs with `Ctrl+W`.
5. Open Claude Code fresh via **Command Palette** (`Ctrl+Shift+P`) → `Claude Code: Open`.

**Verify:** The Claude Code panel loads without the ServiceWorker toast error.

### Stage 2 — Clear Cursor webview cache (most common fix on Windows)

With Cursor fully closed and no background processes running, delete these folders under `%APPDATA%\Cursor\`:

| Folder | Purpose |
| ------ | ------- |
| `Service Worker` | Stale service worker registrations (primary fix) |
| `Cache` | General renderer cache |
| `CachedData` | V8/Electron compiled cache |
| `Code Cache` | JS bytecode cache |
| `GPUCache` | GPU rendering cache |

PowerShell (run after confirming Cursor is closed):

```powershell
$cursorData = "$env:APPDATA\Cursor"
@('Service Worker', 'Cache', 'CachedData', 'Code Cache', 'GPUCache') | ForEach-Object {
  $path = Join-Path $cursorData $_
  if (Test-Path $path) { Remove-Item -Recurse -Force $path; Write-Host "Deleted: $_" }
}
```

Then reopen Cursor and retry Claude Code.

**Applied on this machine (2026-06-26):** All five folders were deleted successfully (~12.8 MB total). Restart Cursor and open Claude Code to confirm the fix.

### Stage 3 — Extension and tab state reset

If the error persists or Cursor hangs on startup when restoring Claude Code tabs:

1. **Prevent tab restore:** Close all Claude Code tabs before quitting Cursor.
2. **Reinstall the extension:** Extensions → `Claude Code for VS Code` (publisher: **Anthropic**) → Uninstall → Restart Cursor → Reinstall.
3. **Clear corrupted workspace state** (only if tabs auto-restore and hang):
   - Path: `%APPDATA%\Cursor\User\workspaceStorage\<hash>\state.vscdb`
   - Remove `claudeVSCodePanel` entries from `memento/workbench.parts.editor`, or delete that workspace's `state.vscdb`.
   - Claude session history in `~/.claude/projects/` is **not** affected.

### Stage 4 — Deeper diagnostics

If the error still occurs after Stages 1–3:

1. Open **Help → Toggle Developer Tools → Console** while opening Claude Code.
2. Look for:
   - `Found unexpected service worker controller`
   - `No Connect transport provider registered`
   - Extension host exit messages
3. Confirm **Help → About** shows a current Cursor version.
4. Ensure **Microsoft Edge WebView2 Runtime** is installed (Settings → Apps → search "WebView2").
5. Try Claude Code in the **sidebar panel** instead of an editor tab.
6. Fallback options:
   - Use **Claude Code CLI** (`claude` in terminal)
   - Use the same extension in **VS Code** (does not hit Cursor's tab-restore bug)

---

## Prevention

- Close Claude Code tabs before exiting Cursor to avoid webview restore issues.
- Do not run Cursor as administrator.
- After Cursor updates, if webviews fail, clear the Service Worker cache (Stage 2).

---

## External References

- [VS Code #247035 — ServiceWorker InvalidStateError](https://github.com/microsoft/vscode/issues/247035)
- [Claude Code #24142 — Webview ServiceWorker error](https://github.com/anthropics/claude-code/issues/24142)
- [Cursor forum — Claude Code tabs cause freeze on startup](https://forum.cursor.com/t/claude-code-tabs-cause-cursor-to-freeze-on-startup-stuck-loading/155722)

---

## Risk Notes

- Deleting `%APPDATA%\Cursor\Service Worker` and cache folders is **safe** — Cursor recreates them on next launch. Settings and extensions are preserved.
- Deleting `state.vscdb` only affects editor tab restore state for that workspace, not Claude session history.
- Full deletion of `%APPDATA%\Cursor` is a last resort and will reset all Cursor settings and extension configuration.
