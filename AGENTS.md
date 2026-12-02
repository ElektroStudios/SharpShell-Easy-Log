# SharpShell Easy Log

## Mandatory Project Skill

Use `sharpshell-easy-log` for all work on this repository: implementation, review, bug fixes, refactoring, tests, documentation, build and release preparation.

Select exactly one local copy, using the native skill mechanism where available:

- OpenAI Codex and compatible agents: `.agents/skills/sharpshell-easy-log/SKILL.md`.
- Claude Code: `.claude/skills/sharpshell-easy-log/SKILL.md`.
- Other agents: prefer their supported discovery mechanism; otherwise use the `.agents/skills/` copy.

If the preferred copy is unavailable, use the identical alternative if accessible. Do not load both copies or substitute a different project skill. Resolve all references relative to the selected skill directory. If no copy is accessible, report this limitation rather than inventing instructions.

## Non-negotiable requirements

- Preserve the net48 application, existing light/dark theme behavior, logging flags, registry views and unrelated registry data, byte-accurate incremental log reading and watcher lifecycle.
- Never write real HKLM logging configuration, restart Explorer, launch elevated tools or save real user settings as a test. Use isolated temporary files/keys and STA fixtures. Treat bundled and temporary executable paths as trust boundaries.
- Use actual checked-out source and project configuration; preserve classic project registrations and current resource/restore policy. Read relevant references and follow the Definition of Done.
- Respect explicit user instructions, including static-only work; preserve local changes. Never commit, push, publish or release without explicit authorization.
- Report only actual checks, build and test outcomes, including failed, skipped, inconclusive and blocked checks. Compilation or Linux substitutes do not verify native Windows behavior.
- Keep both technical skill copies byte-identical when updating either. `NOTES.md` is private local material, not a skill reference; never stage it or copy it to the other skill. Do not alter `.gitignore` to enforce this unless asked.
