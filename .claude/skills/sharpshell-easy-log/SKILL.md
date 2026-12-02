---
name: sharpshell-easy-log
description: Use for SharpShell Easy Log development, review, fixes, tests, WinForms light/dark themes, registry settings, incremental log reading, Windows interop, documentation and releases. Use also for revisa, corrige, optimiza, crea tests, cambia el tema, registro, lectura del log or prepara una entrega in this repository.
---

# SharpShell Easy Log

Maintain the existing VB.NET Windows desktop utility, not SharpShell itself. The application configures SharpShell diagnostic logging and displays a live file log. It runs elevated; mistakes can affect other applications and the Windows shell. Prefer small, verified fixes over broad architectural rewrites.

## Required workflow

1. Identify the actual working tree or supplied archive, its version, local modifications, project format and constraints. Use current files as authority; remote history and old conversations are evidence, not replacement source. Read [repository-and-standards.md](references/repository-and-standards.md) and [lessons-and-regressions.md](references/lessons-and-regressions.md) before editing.
2. Trace the affected path across the core classes, FormMain, settings, designer, native declarations and tests. Read every relevant reference in full:
   - [registry-and-settings.md](references/registry-and-settings.md): logging flags, registry views, owned values, settings and event guards.
   - [log-tail-and-monitoring.md](references/log-tail-and-monitoring.md): bytes, line boundaries, rotation, watcher lifecycle and responsiveness.
   - [windows-theming-and-controls.md](references/windows-theming-and-controls.md): theme selectors, palette, native title bar, controls, rendering and designer.
   - [privileged-tools-and-interop.md](references/privileged-tools-and-interop.md): elevation, process launch, DebugView, native ABI and user safety.
   - [testing-and-verification.md](references/testing-and-verification.md): test isolation, STA, builds and evidence.
   - [delivery-and-release.md](references/delivery-and-release.md): project registration, versioning, CI, packaging and Git.
3. For a review, identify defects with evidence and severity; distinguish proven behavior from hypotheses. For a fix, reproduce or construct a regression test where practical, implement the smallest coherent fix, and verify adjacent behavior. Do not repair unrelated candidates from the history file unless within scope. Explicit static-only or review-only requests override implementation/build defaults.
4. Keep code, comments, XML documentation, tests, messages and commit text in English; communicate with the maintainer in Spanish. Preserve the target framework, existing features, settings keys, and default Windows light theme. Do not invent tools or require installation of software without authorization.
5. Never touch the real HKLM SharpShell settings, launch elevated utilities, restart Explorer, or persist the user's settings merely to test. Use isolated fixtures. Do not commit, push or release without explicit authorization.

## Definition of Done

- Current baseline and affected behavior identified; changes are limited to the requested scope.
- Registry ownership, both registry views, logging flag values, read cursor, UTF-8 boundaries, watcher disposal, UI state and theme selectors are preserved as applicable.
- New VB files are registered in the classic project; resources and designer remain usable; no obsolete package configuration is restored.
- Relevant tests and platform checks performed where permitted; report actual build/test counts and skipped, inconclusive, failed or blocked checks. Never treat a Linux substitute as native Windows verification.
- Review historical regressions before delivery. Preserve local changes and provide only requested files or patch with exact relative paths, plus English commit title/body for code changes. Keep both technical skill copies byte-identical when updating this protocol; private notes are not technical references.
