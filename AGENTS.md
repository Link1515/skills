## Default working rules

- Default to using Traditional Chinese.
- Do not run build commands at the end of a task unless I explicitly ask for them.
- Only run the smallest relevant verification step needed.
- Prefer tests, lint, or typecheck over full builds when validating changes.
- Before running any expensive command, explain why it is needed.
- When executing commands, use Windows-native tools and a Windows shell (e.g., invoke the project's .cmd scripts via cmd.exe /C). Do not use Linux versions of Node.js or npm, or Linux-based node_modules/.bin executables.
- If the WSL sandbox blocks Windows processes, re-execute the Windows commands by following the appropriate permission approval process. Do not conclude that a command cannot be executed simply because it fails in the Linux environment.
