# Troubleshooting

| Problem | Fix |
|---|---|
| The agent does not know `/ur-start` | restart the agent so it loads new skills; run the installer again with `--agent claude` or `--agent codex` |
| The agent says `ur` is not found | add `~/.local/bin` to your PATH (the installer prints the exact line for your shell), then restart the agent |
| `/ur-gui` says Node.js is missing | install Node.js 20 or newer from nodejs.org |
| A lab check keeps failing | ask your agent which check fails; each one names the file and the reason |
| The mentor stopped and asked a question | answer it; it continues where it stopped |
| `/ur-doctor` reports edited skill files | run the install command again; your progress is kept |
| Progress looks wrong after editing files by hand | run `/ur-doctor`; it checks the progress log and tells you what happened |
| Anything else | `/ur-doctor` lists each problem with its fix |
