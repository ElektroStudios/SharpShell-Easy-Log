# Repository and engineering standards

## Observed baseline (verify again before work)

Repository: https://github.com/ElektroStudios/SharpShell-Easy-Log. Reviewed master at `cd398cdcdb17bb27b405c659debafdf0b07ef576` (26 commit messages, supplied source archive; 11 key files matched Git blob hashes after CRLF-to-LF normalization). Version 1.1.0.0. The archive is authoritative for local edits. No application or Windows tests were executed while authoring this skill.

- `Source/SharpShell Easy Log.sln`: classic solution, two projects, Debug/Release Any CPU.
- `Source/SharpShell Easy Log/SharpShell Easy Log.vbproj`: classic VB WinExe, net48, AnyCPU, Prefer32Bit=false, empty RootNamespace, startup `My.MyApplication`. Explicit Compile entries and designer/resource metadata. No `packages.config`, no PackageReference items and no System.Resources.Extensions in the inspected app project. `GenerateResourceUsePreserializedResources=false`.
- `Source/SharpShell Easy Log.Tests/SharpShell Easy Log.Tests.vbproj`: SDK-style net48, AnyCPU, MSTest.TestAdapter and MSTest.TestFramework 4.5.2, Microsoft.NET.Test.Sdk 18.11.0, Microsoft.NETFramework.ReferenceAssemblies 1.0.3. ProjectReference to app, test assembly name `SharpShell Easy Log.Tests` matches InternalsVisibleTo. Its own resource flag is true; do not blindly unify project properties.
- `Readme.md` (actual capitalization) calls this a legacy project; preserve its lightweight purpose. `Docs/CHANGELOG.md` records v1.1. There is no SharpShell package dependency in the application: it configures the external framework's registry settings. Do not introduce it merely because of the name.
- `Core/`: LogFileTailReader, SharpShellLoggingMode, SharpShellLoggingModeExtensions, SharpShellRegistrySettings. Keep logic independently testable; FormMain coordinates user interaction.
- `Theming/`: AppTheme, IThemeableControl, ThemePalette, ThemeManager, ThemedToolStripRenderer, WindowThemeHelper, NativeMethods.
- `UserControls/`: ToggleSwitch, ToolStripToggleSwitch, ThemedTabControl, ThemedGroupBox, ThemedButton, ThemedRadioButton, ThemedLabel, ThemedPaintHelper.
- `FormMain.vb`, `FormMain.Designer.vb`, `FormMain.resx`, `My Project/` settings, application, assembly metadata and resources. `Resources/Dbgview.exe` and icons are existing bundled assets, not test executables.

## Standards

Use Option Strict On, Option Explicit On, Option Infer Off per handwritten VB file (the classic project's defaults differ; do not change them globally without assessing impact). Explicit types, explicit lambda parameters, English identifiers and XML documentation for new or changed members, including tests. Preserve existing #Region organization, blank lines, and XML comment style; no decorative dashed XML separators (HEAD commit). Preserve source encoding/BOM and CRLF in supplied files; honor .gitattributes. Avoid unrelated line-ending churn.

Use deterministic validation with ArgumentNullException/ArgumentException/ArgumentOutOfRangeException or documented domain exceptions; do not silently ignore invalid inputs. Normal expected no-op cases (missing log file, missing registry values, disabled input) are not programmer errors. Preserve existing public contracts unless intentionally changed and tested. Use ordinal comparisons for identifiers, invariant culture where specified and explicit numeric types. Use bit shifts for flag definitions, explicit typed loops for hot paths, iterative traversal instead of recursion. Do not remove LINQ indiscriminately from unrelated code.

Target .NET Framework 4.8 APIs; no Span/Memory or modern ThrowIf helpers, modern Process APIs, or APIs only available on later frameworks. Use ConfigureAwait(False) for background/library async where safe, preserve or marshal to UI/STA context for controls and clipboard. Use Using/Try-Finally for streams, registry keys, processes, graphics resources and state guards. Do not change project architecture, settings schema, application identity, designer, package format, or framework merely for sandbox convenience. Inspect actual Windows SDK definitions for interop changes.
