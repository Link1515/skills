## Default working rules

- Default to using Traditional Chinese.
- Do not run build commands at the end of a task unless I explicitly ask for them.
- Only run the smallest relevant verification step needed.
- Prefer tests, lint, or typecheck over full builds when validating changes.
- Before running any expensive command, explain why it is needed.
- Prefer WSL-native commands for all operations, including file reading, searching, editing, and command execution. Only fall back to Windows-native tools and a Windows shell (e.g., cmd.exe /C) if the corresponding WSL command fails.
- If the WSL sandbox blocks Windows processes during fallback, re-execute the Windows commands by following the appropriate permission approval process.
