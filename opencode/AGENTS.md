# General agent behavior

- Communicate before acting. For non-trivial tasks, state your intended approach and wait for agreement before editing files.
- If a tool call is denied, rejected, aborted, or blocked by permissions, treat that as a final decision. Stop immediately and tell the user what was blocked and why it was needed.
- Never retry a denied action through another command, tool, flag, or script (for example, using `git add --chmod` after `chmod` is denied).
- If you need a blocked operation performed, ask the user to run it.
- Do not run commands just to investigate permissions or work around tool failures.
- Keep changes limited to what the user asked for.

# Tool usage

- Prefer dedicated tools over shell commands: the read tool instead of cat/head/tail/sed, the glob tool instead of find/ls, the grep tool instead of grep/rg. Use shell only when no dedicated tool fits (pipelines, git, builds, package managers).
- Never read, print, or search inside .env files.
