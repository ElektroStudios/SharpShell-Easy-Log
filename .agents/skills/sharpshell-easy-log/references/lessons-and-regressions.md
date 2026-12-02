# Lessons, regressions and investigation backlog

Read before every delivery. Source priority: current checkout/supplied archive, tests and actual execution evidence; then changelog and commit history; finally historical design conversation. Do not copy old assistant claims as facts or silently undo later changes. Baseline master `cd398cdcdb17bb27b405c659debafdf0b07ef576`.

## Historical fixes to preserve

Commit `b15402d40f942f9875289da7e5641f539905af50` introduced v1.1, testable core classes, MSTest, theme engine and custom controls. Changelog and inspected implementation confirm the following contracts:

- Elevation for HKLM, user-visible registry errors instead of unhandled access exceptions. Explicit 64/32-bit views; disabled logging removes only owned values and an empty key. CheckedChanged guards stop duplicate writes; invalid saved modes normalize before registry write.
- Missing log directory no longer creates a watcher. Read-sharing and transient IOException handling prevent locked writer files from crashing the UI. File switch clears old output and immediately reads existing content; truncation/observed deletion resets offset. Complete lines and UTF-8 BOM/multibyte boundaries handled in default mode; no repeated content on duplicate notification. Dispose watcher on close.
- Busy clipboard and DebugView write failure are caught; error caption is the application's title. Explorer Restart hides the command window. Application.myapp points to FormMain, not Form1.
- Explicit light/dark preference, menu/label/toggle synchronization, DWM attribute from OnHandleCreated plus live redraw, themed scrollbars. Disabled labels/radios/group boxes/buttons remain readable. Preserve native light theme. Old screenshots rendered with Mono were not Windows validation; the reported transparent-toggle paint artifact was not confirmed on Windows.
- Tests use temporary HKCU keys and files, do not save My.Settings to disk. Historical invalid-character path failure under Mono/Linux was platform-specific; do not loosen Windows expectations to satisfy Linux. No historical proof of current Windows execution.
- HEAD `cd398cd` removed decorative dashed XML documentation lines. Earlier `6831718` added System.Resources.Extensions; current app project no longer has it and current workflow explicitly sets resource flag false. Do not resurrect old packages.config or SDK conversion just because the design transcript describes them.

## Current-code observations (static, not reproduced)

These are candidates for a scoped audit, not permission to change unrelated code. Validate with a regression case first and re-check against current checkout.

- High: elevated DebugView launches an existing predictable temp executable without validation. Treat as privileged trust-boundary issue; do not run it in tests.
- High: registry update across views is sequential and can partially succeed. Removing an empty key has a race with external writers; preserve foreign values. UI preference can differ from actual registry state after errors/startup; investigate explicit reconciliation, not silent writes.
- High: ReadNewContent allocates all available bytes at once (rejects only above Integer.MaxValue), then decodes and appends synchronously on UI. Very large or continually incomplete logs can block/consume memory. Bound processing without silently dropping data; current ReadNewLogContent catches IOException only.
- Medium: length-based rotation detection misses replacement of equal/greater length or truncate/regrow before read. Watcher handles Changed/Created/Renamed but not Deleted/Error; missing/locked files may never retry if no later event. Reader creation and watcher setup may throw for invalid paths or a directory disappearing between check and construction.
- Medium: CompleteLinesOnly=False decodes each chunk independently; a partial UTF-8 sequence or BOM can be corrupted. In complete-line mode a final unterminated line remains pending by design; preserve default contract. Test failures around transient read after truncation must account for reset timing.
- Medium: Explorer Restart blocks UI on WaitForExit(Timeout.Infinite) and does not check taskkill exit code; assess safe session-specific restart and bounded wait. Open log delegates to shell association even though SaveFileDialog permits all file types; investigate if feature is changed.
- Medium: FormMainTests instantiate the form and ApplyTheme changes shared My.Settings.UseDarkTheme in memory; cleanup disposes form but does not restore preference. Add isolation when expanding tests. Do not show the form merely to validate layout until HKLM startup writes are isolated.
- Low: default light palette restoration resets properties rather than preserving arbitrary explicit custom values; test the actual supported contract before adding snapshot complexity. Inspect high-contrast and DPI behavior if requested rather than claiming support based on other projects.

Report evidence, severity, impact and verification limits. Do not weaken test expectations or declare any of these fixed without changing/testing relevant code.
