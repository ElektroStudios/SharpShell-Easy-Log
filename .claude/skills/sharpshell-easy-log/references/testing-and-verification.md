# Testing and verification

## Actual suite

Use existing MSTest 4.5.2 SDK-style net48 test project, not xUnit. Test files under `Source/SharpShell Easy Log.Tests/`: Core/LogFileTailReaderTests, SharpShellLoggingModeTests, SharpShellRegistrySettingsTests; FormMainTests; Theming/ThemeManagerTests, ThemePaletteTests, ThemedToolStripRendererTests, WindowThemeHelperTests; UserControls/ThemedControlsTests, ToggleSwitchTests; Helpers/TemporaryDirectory and TemporaryRegistryKey. Snapshot contains 155 TestMethod attributes (not runtime case count; DataRow expands cases). Historical 212 cases / 211 passed under Mono is a transcript claim, not a fresh verification. Keep names Method_Scenario_Expected, XML docs, explicit types, meaningful data rows and actual negative-path assertions.

- Core: all valid flag masks and invalid negative/unknown bits; disabled precedence; correct exception parameters; registry DWORD/string values and removal semantics, wrong types, preservation of unrelated values/subkeys, both OS view selections without HKLM writes. Use TemporaryRegistryKey under a unique HKCU test subtree and dispose only owned keys. Avoid parallel deletion races on shared parent. Never test ApplyToLocalMachine on the real machine. Test partial multi-view failure via injected boundary if modifying it.
- Reader: unique TemporaryDirectory; raw byte fixtures including BOM, partial BOM, UTF-8 multibyte split, LF/CRLF, empty/missing, partial line, multiple appends, truncate/recreate, lock/read-sharing, Reset/SeekToEnd and cursor accuracy. Assert exact content, byte offsets and handle release. Use controlled writes and deterministic synchronization rather than sleeps. Add same/larger replacement, missing notification, invalid UTF-8 and large-log cases when relevant; do not pretend existing tests cover them.
- UI: STATestClass for WinForms and native HWND work; preserve six STA test classes where relevant. FormMainTests currently instantiate without showing/loading the form, inspect designer tags, layout, selector sync, appearance and handle creation. Do not trigger FormMain_Load or initialized event handlers that call HKLM unless safely replaced by a test double. ApplyTheme changes My.Settings in memory: capture and restore any modified settings in Finally/cleanup, do not persist, and serialize tests that share settings or global state. Tests of real startup must isolate settings and registry effects first.
- Rendering: check native and custom drawing on bitmaps where useful, exact palette/contrast and actual focus/placement preconditions, light/dark transitions, disabled controls and supported/unsupported tab layouts. Dispose fixtures/handles/GDI; no SendKeys to real desktop. Verify actual Windows visually for DPI, menu placement, scrollbar and DWM changes. No tests launching bundled DebugView, restarting Explorer or opening real log files.

## Windows verification

Inspect actual checkout, installed .NET SDK, Visual Studio MSBuild and net48 targeting pack. Prefer Developer PowerShell / Command Prompt with full MSBuild for the classic app. From repository root (commands are examples based on inspected CI; adapt only when actual tooling requires):

```powershell
$sln = 'Source\SharpShell Easy Log.sln'
$tests = 'Source\SharpShell Easy Log.Tests\SharpShell Easy Log.Tests.vbproj'
& nuget restore $sln
if ($LASTEXITCODE -ne 0) { throw 'Restore failed.' }
& msbuild $sln /p:Configuration=Release /p:GenerateResourceUsePreserializedResources=false /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('SharpShellEasyLog-Tests-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
& dotnet test $tests -c Release --no-build --results-directory $results --logger 'trx;LogFileName=results.trx'
$testExitCode = $LASTEXITCODE
$trx = Join-Path $results 'results.trx'
if (-not (Test-Path -LiteralPath $trx -PathType Leaf)) { throw 'No TRX results.' }
[xml]$report = Get-Content -LiteralPath $trx -Raw
$counters = $report.SelectSingleNode("//*[local-name()='ResultSummary']/*[local-name()='Counters']")
if ($null -eq $counters) { throw 'Missing TRX counters.' }
$total = [int]$counters.GetAttribute('total')
$executed = [int]$counters.GetAttribute('executed')
$passed = [int]$counters.GetAttribute('passed')
$failed = [int]$counters.GetAttribute('failed')
$inconclusive = [int]$counters.GetAttribute('inconclusive')
$notExecuted = [int]$counters.GetAttribute('notExecuted')
Write-Host "Tests: total=$total executed=$executed passed=$passed failed=$failed inconclusive=$inconclusive notExecuted=$notExecuted; exit=$testExitCode"
if ($testExitCode -ne 0 -or $total -le 0 -or $executed -ne $total -or $passed -ne $total -or $failed -ne 0 -or $inconclusive -ne 0 -or $notExecuted -ne 0) { throw 'Test verification incomplete or failed.' }
```

Keep results/logs for reporting; use a fresh directory, no stale --no-build. Build Debug too when changing designer or conditional code. Report any warnings, exact command, platform and actual result. Filtered runs do not establish whole-suite success; inspect individual outcomes for skips/aborts/timeouts. If tooling differs, use its documented runner and equivalent evidence rather than inventing flags. Do not clear the user's NuGet caches just because CI does.

## Linux or restricted environment

Honor static-only/no-build requests. Detect installed tools and permissions; do not assume /opt/dotnet, Mono, network access or allowed installation. Reference assembly cross-compilation is possible in a disposable copy if toolchain supports it; preserve actual classic project/resource semantics, do not reintroduce System.Resources.Extensions or packages.config as a workaround. A temporary SDK-style project or framework substitution is only an auxiliary check, never the actual solution build or Windows runtime verification. Native DWM, WinForms layout, Windows registry views, sharing/locking, clipboard and path rules need Windows. Never claim a test passed because it compiled or because a surrogate implementation passed. Report missing prerequisites and leave real checks to a Windows host. Do not include sandbox-only project/targets/package edits in delivery.
