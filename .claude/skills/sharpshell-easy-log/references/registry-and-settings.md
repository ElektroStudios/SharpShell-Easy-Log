# Registry and user settings contracts

## SharpShell logging configuration

`Core/SharpShellLoggingMode.vb` is a Flags enum As Integer: Disabled=0, Debug=1, EventLog=2, File=4, All=7. Valid masks are 0..7, including unnamed combinations. Do not use Enum.IsDefined as the only check for a flags combination. `ResolveLoggingMode(False, anything)` returns Disabled; enabled requires a valid non-zero mask. `UsesLogFile` tests the File bit after validation. The GUI offers four enabled choices (1, 2, 4, 7); the core supports combinations 3, 5 and 6 too. Never silently narrow the core contract to radio button options.

`SharpShellRegistrySettings.DefaultSubKeyPath = "SOFTWARE\SharpShell"` under HKLM. `LoggingMode` is DWORD; `LogPath` is REG_SZ when the File bit is set and path is nonblank. Other modes or blank paths remove the owned LogPath value. Do not add a different path, change the type, or introduce HKCU as a production fallback; HKCU is for fixtures only.

Use OS bitness, not process bitness: `GetTargetRegistryViews(True)` returns Registry64 then Registry32; False returns Default. `ApplyToLocalMachine` opens each view explicitly via RegistryKey.OpenBaseKey. Do not hardcode WOW6432Node or write only to the current process's view. Apply validates before opening/creating the target subkey. In disabled mode remove only LoggingMode and LogPath; delete the key only if both ValueCount and SubKeyCount are zero. Missing values/key are legitimate no-ops. Never DeleteSubKeyTree on the production SharpShell key. Preserve unrelated values, subkeys, and access controls.

`ReadLoggingMode`: missing key/value -> Disabled; wrong type or invalid flags -> InvalidDataException. Current code checks the returned object's Integer type; if exact registry kind is relevant, verify GetValueKind and cover binary/string/QWORD cases. `ReadLogPath` returns string or Nothing, including missing/non-string data. Keep registry handles scoped with Using. The sequential two-view operation is not transactional; if modifying it, handle and report partial writes explicitly and never claim both succeeded when one failed. Empty-key removal can race with another writer; avoid destructive assumptions about concurrent changes.

## My.Settings and FormMain

Settings are `LogFilePath` (empty), `LoggingIndex` (0), `ModeIndex` (1), `UseDarkTheme` (False), defined consistently in Settings.settings, Settings.Designer.vb and App.config. Preserve names and persistence semantics. LoggingIndex is 0/1; ModeIndex is a numeric flag value, NOT a control array index. UI tags are strings convertible to these integers. LoadUserSettings normalizes unsupported saved selections to Disabled and Debug; do not write invalid flags to HKLM.

FormMain_Load sets title/minimum size, loads settings, updates enabled state, then sets `isFormInitialized=True`; only enabled startup triggers registry application. Current startup does not read actual HKLM values or clear them when saved logging is disabled. Preserve this distinction unless explicitly changing reconciliation policy. Do not silently overwrite live registry config because a preference has a default. Verify any change with isolated fakes/fixtures before touching production.

CheckedChanged handlers must ignore uninitialized state and unchecked transitions, preventing duplicate writes as radio buttons switch. GroupBoxMode enabled iff logging enabled; GroupBoxLogFile enabled iff mode includes File. Selecting a log file updates saved path, text box monitoring and registry configuration once. Invalid paths/access errors must be reported without leaving controls misleadingly enabled. Do not add automatic retries that repeatedly prompt or overwrite user preferences.

Separate `ApplyTheme` (in-memory state and visual application) from `ChangeThemeAndSave` (explicit preference persistence). Guard selector synchronization with Try/Finally. Tests must not call My.Settings.Save, production ApplyToLocalMachine, or event paths that write HKLM.
