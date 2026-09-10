# Claude Code on Windows: Git Bash path (`CLAUDE_CODE_GIT_BASH_PATH`)

On native Windows, Claude Code runs its Bash tool through Git Bash (the
`bash.exe` that ships with Git for Windows). If Claude Code cannot find Git
Bash on its own, point it at the file with the `CLAUDE_CODE_GIT_BASH_PATH`
environment variable.

The value is a path on **your** machine, so it lives in your user-level Claude
Code settings (or a Windows user environment variable), not in this repository.
Nothing in this repository sets it. Project settings (`.claude/settings.json`)
apply their `env` values only after you trust the workspace, while user settings
apply at startup, which is when Claude Code picks its shell.

## When you need it

With the variable unset, Claude Code looks for `bash.exe` in this order:

1. The default install locations `C:\Program Files\Git` and
   `C:\Program Files (x86)\Git`.
2. The `git` on your `PATH`, using the `bin\bash.exe` from that installation
   (a `git` inside `node_modules`, `.venv`, or `env` under the launch folder is
   skipped on purpose).

Set the variable only when that lookup fails: Git is installed somewhere else
and is not on `PATH`, or you want to force a specific installation. If Git for
Windows is not installed at all, install it from
<https://git-scm.com/downloads/win> and select **Add to PATH** during setup.
Without Git for Windows, current versions of Claude Code fall back to the
PowerShell tool instead of failing.

## 1. Find your `bash.exe`

In PowerShell:

```powershell
where.exe git
```

Take the Git installation that command points to and use its `bin\bash.exe`.
Typical values:

| Install type            | Path                                                    |
| ----------------------- | ------------------------------------------------------- |
| System-wide (admin)     | `C:\Program Files\Git\bin\bash.exe`                     |
| Per-user (non-admin)    | `C:\Users\<you>\AppData\Local\Programs\Git\bin\bash.exe` |

Confirm the file exists:

```powershell
Test-Path "C:\Program Files\Git\bin\bash.exe"
```

## 2. Set it

**Option A: user settings file (the documented method).** Add to
`%USERPROFILE%\.claude\settings.json` (create the file if it does not exist;
it is strict JSON, and backslashes must be doubled):

```json
{
  "env": {
    "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe"
  }
}
```

**Option B: Windows user environment variable.** Persists across terminals
and works for every tool that reads the environment.

```powershell
[Environment]::SetEnvironmentVariable("CLAUDE_CODE_GIT_BASH_PATH", "C:\Program Files\Git\bin\bash.exe", "User")
```

```cmd
setx CLAUDE_CODE_GIT_BASH_PATH "C:\Program Files\Git\bin\bash.exe"
```

For a one-off test in the current PowerShell session only:

```powershell
$env:CLAUDE_CODE_GIT_BASH_PATH="C:\Program Files\Git\bin\bash.exe"
```

Replace the example path with the one you found in step 1. Open a **new**
terminal after changing an environment variable.

## 3. Verify

```powershell
claude doctor
```

Inside Claude Code, `/status` shows which settings files were loaded. If the
variable is being ignored, `claude --debug` prints the reason.

## Notes

- The path must point at the `bash.exe` file itself (or `sh.exe`), not at the
  Git folder and not at the `git-bash.exe` launcher.
- On Claude Code 2.1.219 and later, a path that does not exist or has the wrong
  file name is ignored with a `--debug` warning and auto-detection runs instead.
  Before 2.1.219, a missing path made Claude Code exit at startup with
  `Claude Code was unable to find CLAUDE_CODE_GIT_BASH_PATH path`.
- The variable is Windows-only. macOS, Linux, and WSL use the system shell and
  do not need Git for Windows.
- A settings-file value overrides the same variable exported in your shell.

## References

- Set up on Windows: <https://code.claude.com/docs/en/setup#set-up-on-windows>
- Troubleshooting installation: <https://code.claude.com/docs/en/troubleshoot-install>
- Environment variables reference: <https://code.claude.com/docs/en/env-vars>
- Settings `env` key: <https://code.claude.com/docs/en/settings-reference#env>
