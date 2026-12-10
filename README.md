# 0AI - Windows Hardening Kit

### Windows 11 Privacy, AI Disablement & Security Hardening
**Version:** `v2.15.4`

**Supported baselines:** Windows 11 25H2 (OS Build **26200.10248+**) and
26H2 (OS Build **26300.10248+**), through the **December 8 2026 Patch
Tuesday KB5135566**. 24H2 still works, but **24H2 Home and Pro reached end
of support on October 13 2026** (KB5127648 was their last update); 24H2
Enterprise and Education get KB5135566 as 26100.10248 and keep receiving
fixes until October 12 2027.
Earlier builds still work but the 25H2-specific switches (e.g. File Explorer
AI Actions, IsoEnvBroker, RemoveMicrosoftCopilotApp) are no-ops.
Also reviewed: the October 26 out-of-band **KB5134133** (.9725), the
October 28 preview **KB5127936** (.9818) and the November 19 preview
**KB5132057** (.10075). There is no December 2026 preview; previews resume
in January 2027.

**Edition note.** Microsoft's WindowsAI policy reference marks several
policies the kit writes as **not applying to Pro** — `DisableSettingsAgent`,
`DisableRecallDataProviders`, `AllowRecallExport`, and (per its edition table)
`RemoveMicrosoftCopilotApp`. On Pro those writes are harmless no-ops, not
failures; they take effect on Enterprise / Education.

**Runs correctly on every Windows display language.** All string matching is
pinned to the invariant culture — see *Localization* below for why that
matters.

> **v2.2 users**: the legacy `.bat` scripts are preserved under `legacy/` and
> still work. v2.3 is a PowerShell-first rewrite with the same effective
> policies — see `docs/ARCHITECTURE.md`.

---

## Quick Start (v2.5)

### Apply
1. **Right-click** `0AI_Apply.cmd`
2. Select **Run as Administrator**
3. An interactive picker appears — use `Up/Down` to move, `SPACE` to
   toggle a category, `D` to toggle dry-run, `U` to also cover every other
   user profile (see *All users*), `ENTER` to run, `Q` to quit
4. Wait for the console progress to finish
5. **Reboot** when done

By default the picker pre-selects `AI`, `PRIV`, `HARD`, and `AUDIT`. It
leaves `DEBLOAT` (destructive Appx removal) **off** — toggle it on with
`SPACE` if you want it.

The picker is skipped if you pass any parameters on the command line, so
automation and CI still work unchanged:

```cmd
REM Include Widgets + Phone Link removal (not reinstallable via revert):
0AI_Apply.cmd -Categories AI,PRIV,HARD,DEBLOAT,AUDIT

REM Dry-run: show the plan and exit without changes:
0AI_Apply.cmd -WhatIf

REM Run only specific policies by ID:
0AI_Apply.cmd -Select AI.WindowsAI.AllowRecallEnablement,HARD.Defender.PUAProtection
```

If any `-Select` Id is unknown or retired, Apply prints an error (for a
retired Id, naming its replacement) and exits with code `2` without applying
anything, also under `-WhatIf`.

Run Apply while signed in as the person whose settings you want changed,
with an admin account of their own. If you approve the UAC prompt with a
*different* admin account, per-user (HKCU) policies land in that account's
profile; the kit warns when this happens. To cover everyone, use
`-AllUsers` (below).

### All users (v2.15.0+)

```cmd
0AI_Apply.cmd -AllUsers
0AI_Verify.cmd -AllUsers
```

Per-user (HKCU) policies normally reach only the account running the kit.
With `-AllUsers` (or `U` in the picker) they also go to **every other local
profile** and to the **Default profile**, which Windows copies for accounts
created later. Machine-wide (HKLM) policies already cover everyone.

- Signed-in users are written directly. Signed-out users' registry hives
  (`NTUSER.DAT`) are loaded for the run with `reg load` and always unloaded
  afterwards. If an unload ever fails, the kit says so in red: restart
  Windows before that person signs in, or they may get a temporary profile.
- Each copy shows as `<Id>@<SID>` or `<Id>@Default` in logs and Verify, and
  is backed up per user. Revert undoes them whether or not that user is
  signed in at the time; it needs no `-AllUsers`.
- Verify needs an elevated PowerShell for `-AllUsers`.

### Revert
1. **Right-click** `0AI_Revert.cmd`
2. Select **Run as Administrator**
3. **Reboot**

Revert finds the most recent trusted backup under
`%ProgramData%\0AI_Backups\<account SID>` (v2.14.2+; older backups in
`%USERPROFILE%\0AI_Backups` need a typed `YES`), reads `run.json`, and walks each action
backwards through the same dispatcher. It does **not** reinstall removed
Appx packages (matches v2.2 behaviour).

### Verify (read-only)
```cmd
0AI_Verify.cmd
```
Prints a table of `Id | Expected | Current | Status` for every policy in
the manifest. No changes.

---

## The 5 categories

| Code      | Name                               | Default? | What it does                                                                 |
|-----------|------------------------------------|----------|------------------------------------------------------------------------------|
| `AI`      | Disable AI across the OS           | yes      | Copilot (disable + remove app), Recall, Click-to-Do, IsoEnvBroker (agentic framework), Paint AI (Cocreator, Generative Fill, Image Creator), Notepad AI, Edge AI, `systemAIModels=Deny`. No Photos AI policy (the earlier ones were not real; removed in v2.5) |
| `PRIV`    | Privacy & telemetry                | yes      | DiagTrack/dmwappush off, AllowTelemetry, Advertising ID, WER, Activity History, sync banners, online speech recognition, Cloud Content / Spotlight / consumer features, Tailored Experiences, online tips, Find My Device, feedback notifications |
| `HARD`    | Security hardening                 | yes      | RDP off, Restricted Admin, Defender PUA + ASR subset, Exploit Protection, batch file locking |
| `DEBLOAT` | Remove bundled apps (destructive)  | **no**   | Widgets / WebExperience, Phone Link / YourPhone / CrossDevice                |
| `AUDIT`   | Read-only state report             | yes      | OS build, SKU, AI component snapshot, effective telemetry level              |

`DEBLOAT` is excluded by default because removed Appx packages are **not**
reinstalled by `Revert.ps1`. Opt in only if you're comfortable with that.

---

## What's new in v2.15.4

**Checked the December 8 2026 Patch Tuesday,
[KB5135566](https://support.microsoft.com/help/5135566)** (26200/26300.10248,
and 26100.10248 for 24H2 Enterprise/Education). It is the new baseline. It
carries the November 19 preview's changes (including the new Windows Search,
covered in v2.15.3) and changes **no policy the kit uses**. There was no
out-of-band release and there is no December preview.

- **Copilot key:** Microsoft fixed the key opening Settings instead of
  Microsoft 365 Copilot for new users. The kit's `SetCopilotHardwareKey`
  policy, which strips the key's AI action, is unaffected.
- **Five-digit build revisions** (.10248 and up). Microsoft warns that
  "scripts, or third-party tools that use 9999 as the maximum build revision
  might not work as expected". The kit's build gates compare only the main
  build number (26200 / 26300), and the revision (UBR) is only displayed in
  reports, so the kit is unaffected.
- **Constrained PowerShell remoting** (JEA or App Control/WDAC endpoints) may
  now fail with "Creation of nested pipelines is not supported". The kit
  does not use remoting and already refuses to run outside FullLanguage mode,
  so this does not affect it.
- **Known issue, not caused by the kit:** after KB5135566, Bluetooth
  hands-free calling can fail, including Phone Link calls ("We couldn't
  connect to your mobile device"). Microsoft is fixing it in Windows and in
  Phone Link. If DEBLOAT removed Phone Link, that is unrelated to this bug.
- **Resolved by KB5135566:** the PxHlpa64.sys boot loop with VBS on, and SQL
  Server linked-server connections staying open.
- **AI components** (Copilot+ PCs): the KB says 1.2611.1231.0, while
  Microsoft's AI components page lists 1.2611.1232.0 from November 19. They
  stay covered by the existing WindowsAI policies either way.
- **Watching:**
  - the WindowsAI agent-connector, Settings-agent, Recall-export and Click to
    Do policies, all still marked Windows Insider Preview;
  - a documented control for the new Search's web "quick answers";
  - the January 2027 releases.

## What's new in v2.15.3

**Reviewed the November 19 preview
[KB5132057](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/11/kb5132057-windows-11-25h2-26h2-update)**
(26200/26300.10075, optional). The baseline stays the November 10 security
update KB5132061 (.9974). There is no December preview; servicing resumes in
January 2027 (the KB page says "January 2026", a typo).

- **New Windows Search** (gradual rollout, English first): a single result
  list, inline actions, file previews, and "quick answers about weather,
  stocks, and facts", which come from the web.
  - **New policy `AI.Search.EnableDynamicContentInWSB = 0`** (*Allow search
    highlights*, Search CSP `AllowSearchHighlights`). It turns off the
    web-fed highlights in the Start search box and search home, and unlike
    v2.15.2's `ConnectedSearchUseWeb`, Microsoft lists it for **Pro** as
    well as Enterprise and Education.
  - Microsoft does not say whether either policy also hides the new quick
    answers. If you have .10075 with the new Search, tell us whether they
    still appear after Apply.
- **Phone Link inline actions in Search** (call, text, "Find my phone"):
  DEBLOAT already removes Phone Link.
- **Widgets now notify you when an app adds a widget:** already off with
  `AllowWidgets = 0`, and DEBLOAT removes the Widgets app.
- **"Discover your account benefits" in Settings** (Microsoft account
  services): no documented policy yet, so it is on the watch list.
- **AI components** (Copilot+ PCs) moved to 1.2611.1231.0. They are still
  governed by the existing WindowsAI policies.
- **Nothing else** in this preview touches the kit. The WindowsAI
  agent-connector policies are still Insider-only. The one known issue
  (SQL Server linked-server connections) affects servers only.

## What's new in v2.15.2

**Checked the November 2026 updates.** New baseline: **KB5132061** (November
10 Patch Tuesday; 26200/26300.9974, and 26100.9974 for 24H2
Enterprise/Education). Also reviewed the October 28 preview **KB5127936**
(.9818). No existing kit policy, service, task or app removal is affected.

- **New policy `AI.Search.ConnectedSearchUseWeb = 0`** (*Don't search the web
  or display web results in Search*, Search CSP `DoNotUseWebResults`). A
  Release Preview build adds web-backed "quick answers" to Windows Search,
  and this is the documented switch for web results. Microsoft lists it for
  **Enterprise and Education only**; on Home and Pro it is harmless, and the
  existing `BingSearchEnabled` / search-suggestion settings still apply.
- **Resolved:**
  - Remote Desktop to PCs with Administrator protection (0xC000000D), fixed
    in .9818 / 24H2 .9974.
  - Smart App Control being stuck off, fixed in .9818.
  - .9818's own RDP certificate-mismatch regression, fixed in .9974.

  The README's Administrator Protection and *Known Windows issues* sections
  are updated to match.
- **Memory integrity (HVCI)** may now be turned on automatically during
  updates, respecting existing choices; see *Known Windows issues*. The kit
  neither sets it nor conflicts with it.
- **NTLM signing:**
  - Clients sign by default since KB5132061.
  - Servers will require signing from May 2027.
  - The README documents how to require it early (`ServerRequireNtlmSign`).
    The kit does not apply it, because it can lock out old network devices.
- **Other changes in these updates:**
  - **PowerShell script signing** now rejects invalid UTF-8. The kit's
    scripts are unsigned and valid UTF-8, so no effect.
  - **Edge "accelerated app launch":** Windows hands links to an
    already-running Edge. There is no policy for it.
  - **WinRE reuses saved Wi-Fi profiles** for recovery by default; admins
    can turn this off.
  - **AI components on Copilot+ PCs** were updated to 1.2610.x. They are
    still governed by the existing WindowsAI policies.
- **Still not shipped:** the WindowsAI agent-connector policies
  (`ConfigureAgentConnectors` and others) are still marked Windows Insider
  Preview, with no documented registry value.
- **Watching:**
  - the next preview (Release Preview .10066: Search quick answers, "account
    benefits" in Settings, Widgets notifications);
  - whether the "Ask Copilot" block still hides that entry in the new File
    Explorer context menu from .9818;
  - the agent-connector policies;
  - NTLM phase 2 (May 2027);
  - DPAPI prompt retirement (April 2027).

## What's new in v2.15.1

**Checked the updates released after KB5127648. No policy changes are
needed; two known Windows issues are now documented.**

- **KB5134133 (October 26 2026, out-of-band, builds .9725).** This is a
  cumulative update offered only through the Microsoft Update Catalog. It
  ships an updated trusted root certificate payload for PCs that cannot
  reach Microsoft's certificate-update service or have automatic
  certificate trust list updates turned off, following the compromised
  eMudhra CA keys. The kit sets no certificate-update policy, so it does
  not interact.
  - Microsoft notes that hotpatch-enrolled devices that install it get no
    hotpatches until the January 2027 baseline.
  - It updates the Copilot+ AI components (Image Search, Content
    Extraction, Semantic Analysis, Settings Model) to 1.2608.951.0. These
    stay covered by the existing WindowsAI policies, e.g.
    `DisableSettingsAgent`.
- **There was no October non-security preview.** The next one, KB5127936
  (builds .9807), is still in the Release Preview Channel and is expected
  as the November 2026 update. It will get its own review.
- **Documented, not applied by the kit:**
  - Remote Desktop to PCs with Administrator protection fails for
    non-admin users (0xC000000D), see *Administrator Protection*.
  - Smart App Control cannot be turned back on, see *Known Windows issues*.
- **Still not shipped:** the WindowsAI `ConfigureAgentConnectors` policy
  (agent connectors). It is still marked Windows Insider Preview, with no
  documented registry value.
- **Watching:**
  - KB5127936's final notes (AI and Start changes, HVCI expansion, and the
    Smart App Control and RDP fixes);
  - `ConfigureAgentConnectors` leaving Insider;
  - the April 2027 retirement of DPAPI prompt-based protection.

## What's new in v2.15.0

**Lessons from Win11Debloat.** We compared the kit with
[Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat) (release
2026.08.24) and adopted what fits this kit's rules. Every new setting was
checked on Microsoft Learn first; see *Compared with Win11Debloat* for what
we deliberately did not copy.

- **`-AllUsers`:** per-user policies for every profile and for new
  accounts (Default profile). See *All users* in Quick Start.
- **New AI policies (Microsoft Edge, documented):**
  - `CopilotPageContext`, `EdgeEntraCopilotPageContext`,
    `Microsoft365CopilotChatIconEnabled` and `ComposeInlineEnabled`. These
    four only affect work/school (Entra ID) Edge profiles.
  - `EdgeHistoryAISearchEnabled`, `NewTabPageBingChatEnabled`, and
    `GenAILocalFoundationalModelSettings = 1`, which stops Edge downloading
    its on-device AI model and deletes any copy.
- **Recall and Click to Do at user scope:** `DisableAIDataAnalysis` and
  `DisableClickToDo` under HKCU, which the WindowsAI CSP documents alongside
  the machine-wide ones.
- **New privacy policies:**
  - Edge `DiagnosticData = 0`, `PersonalizationReportingEnabled`,
    `ShowRecommendationsEnabled`, `EdgeShoppingAssistantEnabled`,
    `SpotlightExperiencesAndRecommendationsEnabled`.
  - Desktop Spotlight (`DisableSpotlightCollectionOnDesktop`).
  - `Start_IrisRecommendations = 0` (Start recommendations).
- **Ads and suggestions on Home and Pro.** Microsoft honours the
  `CloudContent` policies (`DisableWindowsConsumerFeatures`,
  `DisableSoftLanding`, desktop Spotlight and others) on **Enterprise and
  Education only**. On Home and Pro, the per-user `ContentDeliveryManager`
  preferences are what actually turn Start, Settings and tips suggestions
  off, so the kit now sets those too. They are labelled `Community`:
  Microsoft uses them in its VDI optimisation sample but documents no
  values.
- **Telemetry scheduled tasks (new policy kind `ScheduledTask`):** CEIP
  `Consolidator` and `DiskDiagnosticDataCollector` (BestEffort: Microsoft's
  VDI guide describes them) and `UsbCeip` (Community). Revert re-enables a
  task only if it was enabled before. A task that does not exist on the PC
  shows as `n/a`.
- **DEBLOAT:** removes the AI Hub app (`Microsoft.Windows.AIHub`;
  Community). This only happens when DEBLOAT is selected.
- **Restore points are checked, not assumed.** Windows silently skips a new
  restore point when one exists from the last 24 hours, and the kit used to
  log "created" anyway. Apply and Revert now compare the restore points
  before and after and say which happened.
- **Other changes:**
  - On domain-joined PCs, Apply and Verify warn that your organisation's
    Group Policy can override these settings.
  - Every script stops cleanly with a clear message under Constrained
    Language Mode (WDAC/AppLocker), instead of failing partway.
  - Build-gated policies say exactly why they are `n/a`. A new `MaxBuild`
    manifest field lets a policy stop applying on newer builds.
- **Checked but not shipped:**
  - `CopilotCDPPageContext`: obsolete since Edge 132.
  - `TurnOffSavingSnapshots`: only the Group Policy display name of
    `DisableAIDataAnalysis`, not a registry value.
  - Paint `DisableGenerativeErase` and `DisableRemoveBackground`: still not
    in Microsoft's docs.
  - The `WSAIFabricSvc` service: undocumented, and treated as a core OS
    component.
  - The Microsoft Compatibility Appraiser task: it also feeds Windows
    Update's upgrade-compatibility checks.
  - The `ProgramDataUpdater` task: no source.
- New modules `OAi.System.psm1` and `OAi.Users.psm1`, and new tests
  `System.Tests.ps1` and `Users.Tests.ps1`.

## What's new in v2.14.6

**Verify's two "missing" entries explained, and no longer counted as missing.**

- **`DEBLOAT.Dsh.AllowNewsAndInterests` is blocked by Windows, not by key
  permissions.** Windows 11's *UserChoice Protection Driver* (UCPD,
  `ucpd.sys`) refuses scripted writes to this one value, elevated or not.
  `AllowWidgets` in the same key goes through, which is how we know: registry
  permissions are per key, not per value. Group Policy can still set it:
  **Computer Configuration > Administrative Templates > Windows Components >
  Widgets > Allow widgets = Disabled** (Pro, Enterprise and Education; Home
  has no Group Policy editor).
  - When UCPD is running and the value isn't set, Apply now skips this policy
    with that explanation instead of attempting the write and warning
    "access denied".
  - Verify reports it as `n/a`. Once Group Policy sets it, Verify shows
    `match`.
  - The kit does not turn UCPD off: it is a Windows protection component,
    and disabling it is the kind of security tampering this kit avoids.
  - Widgets themselves stay off anyway when DEBLOAT removed the Widgets app
    and `AllowWidgets = 0` is set.
- **`AI.Service.IsoEnvBroker`: the service isn't installed.** It only ships
  with Windows' experimental agentic features, which many 25H2/26H2 PCs don't
  have. Apply already skipped it, but Verify reported `(missing)`.
  - Apply now says *"service IsoEnvBroker is not installed on this PC"*.
  - Verify reports `n/a` and lists every `n/a` with its reason under the
    summary, which now has an `n/a` count.
- **`AI.IsoEnvBroker.Enabled` is only written where the service exists**
  (new manifest field `RequiresService`). Before, it created
  `HKLM\SYSTEM\CurrentControlSet\Services\IsoEnvBroker` holding just
  `Enabled = 0` on PCs without the service. Windows ignores such a key, but
  it shouldn't be there; see *Locked registry keys* for a safe way to remove
  it.
- New manifest fields `RequiresService`, `UcpdProtected` and `GroupPolicy`,
  with schema checks. The reasons are tested in `tests/NotApplicable.Tests.ps1`
  (72 tests in total).

## What's new in v2.14.5

**Revert finds "before" values in older backups.** Apply skips a policy
that is already in place and takes no snapshot of it. After a second Apply,
the newest backup therefore had no "before" value for most policies:
Revert deleted those registry values, even Windows' own settings such as
`fDenyTSConnections`, and left disabled services disabled.

Now, for each Registry or Service policy without a snapshot, Revert walks
older backups (newest first) and uses the newest one that recorded a
snapshot for it, which holds the value from before the kit last changed it.
- The search stops at an older run whose own Revert already restored that
  policy (an `ok` line in its `revert.log`), because that value was already
  put back then.
- Backups from v2.14.1 or earlier are not protected, so Revert lists them and
  asks for `YES` once (or `-AllowUnlockedBackup`). It then reads them only
  from admin-only copies. If you say no, it behaves as before.
- Only policies Apply *skipped* get this. A policy that failed in Apply never
  changed anything and is left alone.
- "Before" means before the kit last changed the setting. If an older kit
  version wrote a different value in between, that run's snapshot is what
  gets restored, just as reverting that run would.
- Only protected backups (or ones you confirmed) can end the search, so no
  other program can block a restore by planting a `revert.log`.
- `-AllowUnlockedBackup` covers older unprotected backups only when the backup
  you are reverting is itself an unprotected one.
- A service snapshot for a different service is refused.
- Lines restored this way say `from older backup <timestamp>:`.
- Backups are now ordered by their timestamp name, not by when the folder
  was last written; a Revert writes into the folder it reverts.
- Working copies of untrusted backups record where they came from
  (`source.txt`), so later Reverts know what was already reverted.
- New module `src/module/OAi.BackupHistory.psm1`, with tests in
  `tests/BackupHistory.Tests.ps1` (64 tests in total).

## What's new in v2.14.4

**Hotfix: no restore point and no `verification.txt`.** Apply logged
*"The term 'Get-OAiVersion' is not recognized"* for both. The console, plan
and launcher modules re-imported the version module with `-Force`, which
unloads the copy Apply had loaded. The `verification.txt` failure dates back
to v2.12.0; the restore point was hit once v2.14.0 moved it after the menu.
A new test (`tests/Modules.Tests.ps1`) rejects `Import-Module -Force` inside
modules.

## What's new in v2.14.3

**Hotfix: Apply stopped on Windows PowerShell 5.1** with *"Could not prepare
the backup folder : Specified cast is not valid."* Reading back a folder's
permissions used a bitwise test on a byte-sized flag type, which Windows
PowerShell 5.1 cannot do (PowerShell 7 can). The values are now converted to
plain integers first. Nothing was applied by the failed runs; the
`C:\ProgramData\0AI_Backups` folder they created already has the right
permissions and is reused. That error message now also names the failing
line.

## What's new in v2.14.2

**Backups are admin-only, and Revert checks them.** This closes the known
limitation from v2.14.0. Revert runs with admin rights and restores whatever
"previous" values a backup holds. Backups used to live in
`%USERPROFILE%\0AI_Backups`, where any program you run can write. Locking the
folder alone would not have been enough: in your own profile a program can
rename a locked folder away and put a forged one in its place.

- **New location: `%ProgramData%\0AI_Backups\<your account SID>\<timestamp>`**
  (usually `C:\ProgramData\…`, a hidden folder). Standard users can create
  folders under ProgramData but cannot rename or delete anyone else's.
  Each backup folder is owned by Administrators, with full control for SYSTEM
  and Administrators and **read-only for you**, and it is created that way in
  one step, so it is never open to other programs, even briefly. At the end of
  the run Apply makes sure Administrators own every file and re-checks the
  folder.
- **Revert trusts a backup only if** the folder, every file in it and every
  folder above it are protected against changes by programs without admin
  rights.
  - With no `-BackupDir`, it uses the newest trusted backup (new location
    first, then the old `%USERPROFILE%\0AI_Backups`) and lists any newer
    backups it skipped.
  - Older backups (v2.14.1 and earlier) aren't trusted. Revert explains why and
    asks you to type `YES` (non-interactive runs need `-AllowUnlockedBackup`).
    It then copies the backup into a new admin-only folder and works only from
    the copy, so nothing can swap files while it runs.
  - A backup that is or contains a junction or symbolic link is never used.
- **`-BackupRoot`** still works. If Apply can't create an admin-only folder
  there (FAT / exFAT drives, some network shares) it stops before changing
  anything, unless you pass `-AllowUnlockedBackup`. It also stops if the chosen
  location lets other programs rename backups away, again unless you pass
  `-AllowUnlockedBackup`. Neither switch skips the interactive menu.
- If a policy makes new files belong to your account rather than
  Administrators ("Default owner for objects created by members of the
  Administrators group"), an inherited *Owner Rights* read-only entry still
  stops your account from changing them.
- New module `src/module/OAi.BackupAcl.psm1`; the permission rules have their
  own Pester tests (`tests/BackupAcl.Tests.ps1`, 46 tests in total).

## What's new in v2.14.1

**Seven AI entries with no working source are retired.** v2.14.0 listed them
"under review"; on a 25H2 test PC (Edge 155) `edge://policy` reports both
Edge values as **Unknown policy**, and none of the seven has a Microsoft
source.

| Retired Id | Why | Still covered by |
|---|---|---|
| `AI.Edge.DiscoverEnabled` | Edge: "Unknown policy" | `AI.Edge.HubsSidebarEnabled` |
| `AI.Edge.EdgeCopilotEnabled` | Edge for Windows: "Unknown policy" (Android / iOS only) | `AI.Edge.HubsSidebarEnabled` |
| `AI.SmartActions.SmartActionsState` | no source found | — |
| `AI.Narrator.ImageDescriptionsEnabled` | no source found | — |
| `AI.Search.DisableSearchBoxSuggestions.Search` | documented under `…\Explorer` only | `AI.Search.DisableSearchBoxSuggestions.Explorer` |
| `AI.Notepad.DisableAIFeatures.Notepad` | no source uses `Microsoft\Notepad` | `AI.Notepad.DisableAIFeatures.WindowsNotepad` |
| `AI.Recall.PurgeDataFolder` | deleted an undocumented folder | `AI.WindowsAI.AllowRecallEnablement` (documented snapshot deletion) |

- All seven are in `src/retired/retired.psd1`. Revert of an older backup
  removes the six inert registry values; the folder purge was never
  reversible and is only reported. `-Select` with one of these Ids explains
  the retirement and names the replacement.
- `Snapshot-AIShellVerbs.ps1` lists any of the six values still present.
- AI manifest labels are now 17 `Documented`, 4 `BestEffort`, 10 `Community`.

## What's new in v2.14.0

No new Windows release to cover. This release fixes the findings of a code
review of v2.13.0, plus what fixing them uncovered.

### Security: Revert no longer runs `reg import`

Backups live in `%USERPROFILE%\0AI_Backups`, which unelevated programs can
write, and Revert runs elevated. Earlier versions handed the backup file named
in `run.json` straight to `reg.exe import`, so Revert trusted more of that
folder than it needed to. Now:

- **Legacy `.reg` backups** (v2.9.3 and earlier) are read once into memory,
  and only the one policy value is taken: under exactly the policy's key, as
  a dword or plain string, then written to the location the manifest names.
  Anything else in the file is refused.
- **Backup files are located by file name inside the backup folder only.**
  The path recorded in `run.json` is not followed.
- **JSON snapshot restores** take the value name from the manifest, check
  that the snapshot is for that key, and accept only real registry types
  (`String`, `ExpandString`, `DWord`, `QWord`, `Binary`, `MultiString`).

**Known limitation, not fixed:** a program that can write your backup folder
can still change the recorded *previous* value of a setting the kit manages,
for example so that Revert switches RDP back on. Keep the kit folder and its
backups somewhere only you control. Locking the backup folder down to
Administrators is a candidate for a future release. (Fixed in v2.14.2:
backups moved to an admin-only location and Revert checks them.)

### Revert

- **Revert can undo policies the kit no longer ships.** New
  `src/retired/retired.psd1` lists Ids an older version applied but the
  manifest has since dropped:
  - `AI.WindowsAI.DisableSettingsAgenticSearch` (removed in v2.13.0)
  - the five non-existent image-AI policies removed in v2.5:
    `AI.Paint.DisableRemoveBackground`, `AI.Paint.DisableGenerativeErase`,
    `AI.Photos.DisableAIEditing`, `AI.Photos.DisableBlurBackground`,
    `AI.Photos.DisableEraseObjects`
  - `AI.WindowsAI.DisableRecallDataProviders`, renamed in this release to
    `AI.WindowsAI.DisableRecallDataProviders.HKLM`

  Revert takes the registry location for these from the list, never from the
  backup. For inert values (`Cleanup = $true` in the list) it also removes
  the leftover value when no JSON snapshot shows it existed before Apply.
- **Deliberately not listed:** `AI.Explorer.BlockAskCopilotShellExt.HKLM`
  (removed in v2.9.1). Reverting it means touching the
  `Shell Extensions\Blocked` key that Bitdefender blocked, so it stays
  skipped.
- **Unknown Ids are visible.** An Id in `run.json` that is neither live nor
  retired now prints a `[warn] … skipped` line on the console, not only in
  `revert.log`.
- **Plain Revert skips folders without a `run.json`.** A `-WhatIf` dry run or
  a rejected `-Select` list leaves a backup folder holding only `apply.log`;
  Revert used to pick that folder as the newest and stop. It now uses the
  newest folder that has a `run.json`.
- **Legacy `.reg` backups that hold the kit's own value are not trusted.**
  v2.9.3 and earlier wrote one file per registry key and overwrote it for
  each policy on that key, so for every policy but the last on a shared key
  the file already held the value the kit set. Revert used to "restore" that
  value. It now spots the case, deletes the value best-effort and warns, the
  same as when no backup exists.
- **`ExpandString` values are backed up unexpanded**, so a restore writes
  back `%SystemRoot%`-style text and not the expanded path.

### Apply

- **`-Select A,B` works from `0AI_Apply.cmd`.** `powershell -File` passes a
  comma list as one string; Apply now splits it, so the Quick Start example
  runs both Ids.
- **`-Select` fails fast.** Unknown Ids make Apply print an error and
  `exit 2` without applying anything, also under `-WhatIf`. A retired Id's
  error names its replacement.
- **Warning when elevated as a different account.** If the account running
  Apply or Verify isn't the one signed in at the desktop (e.g. a standard
  user approving UAC with a separate admin account), per-user (HKCU) policies
  land in the admin's profile, not the user's. The kit now warns; it does
  not redirect the writes. To cover that user, run the kit while signed in
  as them, with an admin account of their own.
- **Registry keys are created without deleting anything.** `New-Item -Force`
  on an existing registry key deletes and recreates it; on the parallel
  (PowerShell 7 ThreadJob) path that could wipe a sibling policy's value.
  Keys are now created with `RegistryKey.CreateSubKey`, which opens or
  creates and never deletes.
- **No System Restore point for dry runs or aborted runs.** The restore
  point is now created just before changes are made, after the `-WhatIf`
  exit and the `-Select` check.

### Tests

**The Pester schema tests actually run now.** They never passed on Pester 5
or later: helpers were defined at script top level, which Pester only runs
during discovery, so every test failed with `Get-AllPolicies is not
recognized`. Fixed. New checks enforce:

- `Confidence` is `Documented`, `BestEffort` or `Community`;
- `DocUrl` is https (a `Community` entry may leave it empty, meaning no
  source was found);
- `Hive` is `HKLM` / `HKCU` and `Type` is a real registry type;
- no two policies write the same Hive + Key + Value;
- the retired list's schema (required fields, no duplicates, no Id both
  retired and live, every `ReplacedBy` exists);
- no registry value name, live or retired, contains wildcard characters
  (`*`, `?`, `[`, `]`).

29 tests pass under Pester 6.2.0 / pwsh 7.6.7.

### Provenance audit of every AI entry

The `Confidence` labels were re-checked against Microsoft documentation.
v2.13.0 labelled 29 of the 38 AI entries `Documented` (v2.12.0: 33); 17
actually are. The `src/manifest/ai.psd1` header defines what each label
means, and each entry's `Description` / `DocUrl` says what was found for it.

`HideAIActionsMenu` no longer claims any build range: no source documents
which builds honour it. The "works from 26220" idea came from release notes
about a different, Settings-driven change (the AI Actions section hides when
every action is turned off under Settings > Apps > Actions).

### Under review, kept for now

These entries have no working source and may do nothing. They stay in this
release pending the maintainer's decision (all seven retired in v2.14.1):

- `AI.Edge.DiscoverEnabled`: not an Edge policy name; the real
  `EdgeDiscoverEnabled` has been obsolete since Edge 105.
- `AI.Edge.EdgeCopilotEnabled`: documented for Android / iOS only.
- `AI.SmartActions.SmartActionsState`: no source found.
- `AI.Narrator.ImageDescriptionsEnabled`: no source found.
- `AI.Search.DisableSearchBoxSuggestions.Search`: Microsoft documents this
  value under `…\Explorer` only.
- `AI.Recall.PurgeDataFolder`: destructive, and deletes a folder Microsoft
  doesn't document. `AllowRecallEnablement = 0`, which the kit already sets,
  is Microsoft's documented way to delete snapshots.
- `AI.Notepad.DisableAIFeatures.Notepad`: no source uses the
  `Microsoft\Notepad` key.

### Smaller items

- `Snapshot-AIShellVerbs.ps1` builds its list of kit-managed keys from the
  manifest and reports leftover values from retired policies.
- A shared loader, `src/module/OAi.Manifest.psm1`, replaces three copied
  ones.
- `Snapshot-CrashEvidence.ps1` prints `unknown` rather than a stale version
  if the version module fails to load.

## What's new in v2.13.0

Covers **KB5127648** (October 13 2026 Patch Tuesday — builds 26100.9711 /
26200.9711 / 26300.9711) and the arrival of **Windows 11 26H2**.

- **Baseline bumped** to 25H2 26200.9711 and **26H2 26300.9711**. 26H2 is an
  enablement package on the same servicing branch as 25H2, so every
  `MinBuild = 26200` gate already applies on 26300 — nothing needed changing
  to support it.
- **24H2 Home / Pro end of support** (October 13 2026) noted in the baseline.
  KB5127648 is their final update. Upgrade to 25H2 or 26H2.
- **Manifest audited against Microsoft's WindowsAI Policy CSP reference.**
  Every WindowsAI entry was checked for the documented registry name *and*
  the documented scope (Device = HKLM, User = HKCU). Corrections:
  - **Removed `AI.WindowsAI.DisableSettingsAgenticSearch`.** No such policy
    exists. It was carried over from the v2.2 batch file and labelled
    `Documented` the whole time; the real control for "Disable Settings
    agentic search experience" is `DisableSettingsAgent`, which the kit
    already writes. Older backups that recorded it will show one harmless
    `[warn] policy not in current manifest` on Revert, and the inert value
    may remain in the registry — nothing reads it. (Corrected in v2.14.0:
    it is now a retired Id, which Revert reverts and cleans up — no warning.)
  - **`AI.WindowsCopilot.SetCopilotHardwareKey` relabelled `Community`.**
    The policy is documented, but its documented value is an app AUMID (the
    app the key should open). `"0"` is a community-reported value, not a
    Microsoft one. v2.12.0 labelled it `Documented` — that was wrong.
  - **New `AI.WindowsAI.DisableRecallDataProviders.HKCU`.** Microsoft
    documents this policy at **User scope only**; the kit only ever wrote
    HKLM. Same class of scope gap as the v2.8 and v2.11.0 fixes. The HKLM
    entry stays as a `BestEffort` mirror.
  - **`AI.WindowsCopilot.TurnOffWindowsCopilot.HKLM` → `BestEffort`.**
    Documented at User scope only, and Microsoft now marks the policy
    **deprecated**. The old description's claim that "Pro SKUs ignore HKCU on
    24H2+" had no source and is gone.
  - **`AI.WindowsCopilot.RemoveMicrosoftCopilotApp.HKLM` → `Documented`.**
    Microsoft now documents Device scope for it, so the HKLM entry is no
    longer a guess.
  - **`AI.IsoEnvBroker.Enabled` / `AI.Service.IsoEnvBroker` → `Community`.**
    Microsoft documents the *Experimental agentic features* toggle but not
    this service or its `Enabled` value; both came from third-party guides.
- **`Snapshot-AIShellVerbs.ps1`** no longer reports five Paint / Photos
  values (`DisableRemoveBackground`, `DisableGenerativeErase`,
  `DisableAIEditing`, `DisableBlurBackground`, `DisableEraseObjects`) as
  "kit-managed keys" — those were the non-existent policies removed in v2.5.
- **Manifest header** now defines what each `Confidence` label means, so the
  labels are checkable rather than decorative.

### Reviewed and deliberately *not* added

- **`DisableCopilotPinScreen`** (suppresses the Microsoft 365 Copilot setup
  guide at sign-in) and **`ConfigureAgentConnectors = 2`** (force-disable AI
  agent connectors). Both are real, documented controls — but Enterprise /
  Education only, still marked *Windows Insider Preview*, and Microsoft has
  not published a registry key for the first. Revisit when they reach GA.
- **`EnableWindowsBackup`.** 26H2 turns Windows settings backup on by default
  for commercial devices. The disable policy is documented, under
  `HKLM\Software\Policies\Microsoft\Windows\SettingSync`, but it is
  ADMX-backed and the registry data written for "Disabled" isn't published,
  so there is no verified value to write.
- **26H2 security features** — Administrator protection (see *Optional
  hardening*), built-in Sysmon, Smart App Control toggle: all off by default
  and all deliberate choices for the user, not a kit default.

## What's new in v2.12.0

Covers **KB5124010** (September 22 preview, builds 26100.9550 / 26200.9550,
final 24H2 preview) building on **KB5124008** (September 8 Patch Tuesday
security update).

- **New policy: `AI.WindowsCopilot.SetCopilotHardwareKey`.** KB5124010 lets
  newer keyboards' dedicated Copilot key be repurposed (Right Ctrl, Context
  Menu, etc.) via Settings or Group Policy. The documented registry value,
  `SetCopilotHardwareKey` under
  `HKCU\Software\Policies\Microsoft\Windows\CopilotKey`, set to `"0"`,
  stops the key from launching *any* app - it becomes a dead key rather than
  an AI shortcut. User Configuration only; Microsoft has not published an
  HKLM/device-wide equivalent for this one.
- **Baseline bumped** to 26100.9550 / 26200.9550 (KB5124010).

### Reviewed and deliberately *not* added

- **Machine Identity Isolation (KB5124008).** A domain/Credential Guard
  security feature Windows now begins enforcing on its own if already
  provisioned via policy - it is not something this kit turns on, and there
  is currently a live regression: Credential Guard-protected machines below
  Windows Server 2025's Domain Functional Level can lose their AD secure
  channel and get locked out of interactive domain sign-in. Out of scope for
  a single-machine privacy/hardening kit either way, and actively risky to
  touch while the regression is open. If you hit the lockout, Microsoft's
  documented workaround is setting `MachineIdentityIsolation` to `0` via
  registry/GPO/Intune, restarting, and repairing the secure channel.
- **Camera roll backup (KB5124010).** New opt-in OneDrive photo-backup
  toggle in Settings, set up via QR code from a phone - not something that
  turns itself on during an update. No documented policy or registry value
  has been published for it yet. This kit only ships registry names Microsoft
  (or another primary source) documents - guessing at one that turns out not
  to exist has burned a release before - so there is nothing safe to add. The
  existing `PRIV.Explorer.ShowSyncProviderNotifications` already suppresses
  OneDrive's sync-banner nagging. (Corrected in v2.14.0: the kit does ship
  some entries only third parties document; they are labelled `Community` in
  the manifest.)

## What's new in v2.11.0

Covers two Windows releases: **KB5121003** (August 11 Patch Tuesday, builds
26100.9168 / 26200.9168 — 236 CVEs including an actively-exploited privilege
escalation) and **KB5120998** (August 27 preview, builds 26100.9278 /
26200.9278).

- **New policy: `AI.Search.DisableSearchBoxSuggestions.Explorer.HKCU`.**
  KB5120998 gives everyone a Settings toggle to turn Bing web results **and
  Microsoft Store suggestions** out of Search (Settings → Privacy & security →
  Search), extending an EU-only change worldwide. Its documented registry
  equivalent is `DisableSearchBoxSuggestions` under
  **`HKCU\Software\Policies\Microsoft\Windows\Explorer`** — and the kit
  only ever wrote the **HKLM** twin. Same class of scope gap as the
  `RemoveMicrosoftCopilotApp` bug fixed in v2.8, so the per-user value is now
  written too.
- **Baseline bumped** to 26100.9278 / 26200.9278 (KB5120998).
- **WMIC removal — kit unaffected.** KB5120998 removes the `wmic` command-line
  tool. The kit has always used `Get-CimInstance`, so nothing breaks; noted
  here so nobody reintroduces `wmic` in a future policy or diagnostic.

### Reviewed and deliberately *not* added

- **"Uninstall AI components" (KB5121003).** Copilot+ PCs get
  Settings → System → AI components → uninstall for the local **Image
  Generation** model. Real, and worth doing — but it is a **Settings-only**
  action with no documented policy or registry equivalent, so there is nothing
  for the manifest to write. Also note the scope: Windows ships roughly nine AI
  components and only image generation was split into a removable package (on
  28 July 2026); the rest stay. See *Manual steps* below.
- **Administrator Protection (KB5120998, gradual rollout).** Genuine hardening
  — every elevation requires Windows Hello, which kills silent background
  elevation and token theft. It is **not** enabled by default here, on purpose:
  it requires Windows Hello to be enrolled, and **if no PIN or biometric is set
  up you cannot complete elevation prompts at all** — a lockout risk on a
  machine where the kit itself needs to elevate. Microsoft also ships it off by
  default and the rollout is staged. Documented under *Optional hardening* so
  you can make that call deliberately.

## What's new in v2.10.0

### Revert no longer leaves the machine weaker than stock Windows

`Revert.ps1` undid `HARD.Mitigation.System` by running:

```powershell
Set-ProcessMitigation -System -Disable DEP,BottomUp,HighEntropy,SEHOP
```

That is not an undo. Windows 11 enables those mitigations **by default**, so
force-disabling them meant an Apply → Revert cycle left the machine
*measurably weaker than if the kit had never run* — the exact opposite of what
a hardening tool should do on rollback.

Microsoft's documentation is explicit: once `Set-ProcessMitigation` has written
a system value, the only way back to the original `NOTSET` state is to **delete
the `MitigationOptions` value**. Revert now does that, and reports that a
reboot is required. Note this clears *all* system mitigation overrides, not
only the ones the kit set — Windows stores them in a single packed bitfield,
so per-mitigation reset is not possible.

If you previously ran Apply → Revert, re-run Revert (or delete
`MitigationOptions` under
`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\kernel`) and reboot to
get Windows' defaults back.

### New diagnostic: `src/Snapshot-CrashEvidence.ps1`

Read-only, same pattern as `Snapshot-AIShellVerbs.ps1`. One command that
collects everything needed to attribute a bugcheck or a crashing service:

- minidump inventory with timestamps
- bugcheck events and unexpected service terminations from the System log
- registered antivirus products (two active AV kernel stacks is a known
  bugcheck source)
- loaded third-party kernel drivers grouped by risk category — overclock /
  direct hardware-I/O, anti-cheat, security filters, encryption, VPN, display
- current system exploit-mitigation state
- 0AI backup folder dates, so crash timing can be correlated against runs

```cmd
powershell -NoProfile -File src\Snapshot-CrashEvidence.ps1 > crash_evidence.txt
```

It deliberately does **not** parse dumps (that needs symbols and a debugger) —
it inventories the evidence and points at `!analyze -v` and `verifier.exe`.

Written after a real investigation: a user reported random BSODs plus two
crashing licensing services and asked whether this kit caused them. Answering
it took a manual minidump parse, a driver inventory, an event-log sweep and a
mitigation check. The dump showed a null-pointer read inside `ntoskrnl.exe`
with **no third-party driver anywhere on a 151-frame stack** — and the root
cause turned out to be an **EXPO memory overclock** enabled in BIOS, which also
explained both user-mode service crashes. This script makes that a one-liner.

For the record: **this kit installs no kernel drivers and its exploit
mitigations are user-mode, so it cannot itself produce a kernel bugcheck.**

## What's new in v2.9.5

**Confirmed: v2.9.4 fixed the antivirus problem.** A follow-up run on the
same machine completed with Bitdefender fully enabled and no block, no
detection and no deleted backup. Removing the `.reg` export was the fix.

That left one honest failure behind. `DEBLOAT.Dsh.AllowNewsAndInterests`
still reports `[WARN] ... unauthorized operation` **with antivirus out of
the picture**, so it is a real permission denial on
`HKLM\SOFTWARE\Policies\Microsoft\Dsh` — not AV, and not the value-type
mismatch that v2.9.2 added a retry for. (Corrected in v2.14.6: it is not
the key's permissions either. Windows' UserChoice Protection Driver (UCPD)
blocks scripted writes to that one value; `AllowWidgets` in the same key
writes fine. Group Policy can set it; see the v2.14.6 notes.)

- **Access-denied warnings now explain themselves.** For registry policies
  the message gains a `| key ACL: ...` suffix reporting the key's **owner**,
  any explicit **DENY** entries, and whether Administrators actually hold a
  write right. That turns "unauthorized operation" into something you can
  act on. Identities are matched by **well-known SID** (`S-1-5-32-544`,
  `S-1-5-18`) rather than by name, because `BUILTIN\Administrators` is
  localized on non-English Windows — the same class of bug fixed in v2.9.3.
- **The kit still will not seize ownership of a locked key.** Taking
  ownership to force a policy write is a defense-evasion technique; adopting
  it would undo the antivirus work of v2.9.1 and v2.9.4. The kit reports the
  situation and leaves the decision to you — see *Locked registry keys*.
- `AllowNewsAndInterests` is **kept**: despite the Windows 10-era name, it
  is still the documented policy value that governs the Widgets feed on
  Windows 11, so it is not obsolete on 25H2.

## What's new in v2.9.4

**Root cause of the Bitdefender block, found and removed.** A user's log
plus Bitdefender's own report pinned it exactly:

```
Antivirus            The item ...\0AI_Backups\...\HKLM_SOFTWARE_Policies_Microsoft_Dsh.reg
                     was deleted at user request.
Advanced Threat      Bitdefender detected potentially malicious behavior and
Defense              blocked all applications involved.
```

The file Bitdefender killed was **our own backup**, not a Windows key. The
chain was:

1. Policies already applied are **skipped**, and skipped policies are never
   backed up — so `DEBLOAT.Dsh.AllowNewsAndInterests`, the only registry
   policy still needing work, was the *only* one to reach the backup step.
2. Backup ran `reg.exe export` and wrote
   `HKLM_SOFTWARE_Policies_Microsoft_Dsh.reg`.
3. Bitdefender deleted that `.reg` file and ATD "blocked all applications
   involved".
4. The registry write that followed therefore failed with *"Attempted to
   perform an unauthorized operation"* — surfacing as the `[WARN]` added in
   v2.9.1. It was never an ACL problem or a value-type problem.

**Fix: registry backups are now per-value JSON snapshots, not `.reg`
exports.** No `.reg` files are written and `reg.exe` is no longer spawned.
This is also strictly more correct:

- `reg export`/`import` round-trips the **whole key**, so a revert could
  resurrect unrelated values or clobber changes made after apply. A
  per-value snapshot reverts exactly what the kit touched.
- It can represent *"this value did not exist before"* (revert = delete it),
  which `reg import` cannot express at all.
- It matches the JSON format already used for service, Appx and Defender
  backups.

Backup folders written by v2.9.3 and earlier still contain `.reg` files;
`Revert.ps1` detects those and keeps using `reg import` for them, so old
backups remain restorable. (Corrected in v2.14.0: Revert no longer runs
`reg import` at all; it reads the one policy value from a legacy `.reg` in
memory. See the v2.14.0 notes.)

> This removes the one trigger Bitdefender named a file for. Advanced Threat
> Defense may still score the process on its other behaviour (changing
> Defender settings, disabling services, bulk policy writes) — the exclusion
> guidance under *Antivirus false positives* still applies.

## What's new in v2.9.3

- **Universal locale fix.** v2.9.2 patched the two *known* Turkish-locale
  failures individually. That was whack-a-mole: the same trap exists at
  every `-match` / `-replace` / `-like` in the codebase (Appx name matching
  in `Verify.ps1` and `OAi.Engine.psm1`, the `-like` filters in
  `audit.psd1`), and at every one added in future. All four entry points now
  pin the thread to **`InvariantCulture`** before doing any work, so string
  handling is identical on every Windows display language. See
  *Localization*. The targeted `-creplace` / `CultureInvariant` fixes from
  v2.9.2 are kept as defence in depth for anyone importing the modules
  directly.
- **Baseline bumped to KB5121767** (July 18 2026 out-of-band, builds
  26100.8894 / 26200.8894). Out-of-band fix for an Intel Innovation Platform
  Framework driver issue; it also unblocks Dell devices that were held back
  from KB5101650. **No new AI or privacy surfaces**, so no new policies.
- **Antivirus behaviour documented honestly.** New *Antivirus false
  positives* section explains why behaviour-based AV flags this kit (unsigned
  script + Defender changes + service disabling + bulk policy writes is
  indistinguishable from system-tampering malware to a heuristic), what was
  already removed in v2.9.1 to reduce it, and how to add a Bitdefender
  exclusion that covers **Advanced Threat Defense** and not just the
  on-access scanner. The kit will not add evasion techniques to dodge
  detection.

## What's new in v2.9.2 (hotfix)

Found by reading a real apply log from a Turkish-locale machine.

- **Report filenames were mangled on Turkish/Azeri locales.**
  `AUDIT.AI.ComponentSnapshot` was written out as
  `report_AUD_T.A_.ComponentSnapshot.json` — every capital **I** became `_`.
  Cause: PowerShell's `-replace` is case-**insensitive** and folds case using
  the *current culture*. Under Turkish rules `I` (U+0049) folds to dotless
  `ı` (U+0131), which falls outside the `a-z` range, so the "invalid
  character" class `[^A-Za-z0-9._-]` matched every `I`. Fixed by using the
  case-**sensitive** `-creplace`, which does no case folding at all.
- **The same bug class silently weakened the diagnostic.**
  `Snapshot-AIShellVerbs.ps1` flagged AI candidates with `-match '(?i)ai|…'`;
  on a Turkish locale that fails to match a key literally named **AI** — the
  exact thing it exists to find. All its matches now go through a
  `CultureInvariant` helper so results are identical on every locale.
- **Seven scary `WARNING:` lines on every run, gone.** `Start-ThreadJob`
  ships with PowerShell 7+, not stock 5.1, so the sequential path is the
  *normal* case on Windows 11 — but the runner warned once per exec group.
  Now it prints a single `[i]` informational line, and the README no longer
  overpromises parallelism (see v2.3 notes).
- **Registry writes retry once on a type mismatch.** `-Force` can't always
  overwrite a value that already exists with a different registry type. The
  engine now deletes the stale value and retries; if that fails too it
  rethrows the *original* error, so a genuine ACL / AV-tamper denial is
  still reported as the `[WARN]` added in v2.9.1.
- **The tool no longer calls itself v2.3.** Version lived hardcoded in eight
  places, so logs said `0AI v2.3 Apply starting` while running v2.9.1
  policies. New `src/module/OAi.Version.psm1` is the single source of truth
  for every banner, log header and restore-point name.

## What's new in v2.9.1 (hotfix)

- **Backed out the machine-wide "Ask Copilot" block that tripped
  antivirus.** v2.9 wrote the Copilot shell-extension CLSID into
  `HKLM\...\Shell Extensions\Blocked`. Writing a CLSID into the
  *machine-wide* Blocked list is a recognized defense-evasion technique
  (MITRE T1112 — disabling shell/security extensions), so Bitdefender's
  tamper/registry-guard module intercepted it: the HKLM write was denied
  ("unauthorized operation") **and the whole apply run was flagged as
  malware**. The kit now keeps **only the per-user HKCU block**, which is
  not guarded that way, still hides "Ask Copilot" for the signed-in user,
  and matches the kit's threat model (no aggressive/undocumented
  machine-wide techniques). `RemoveMicrosoftCopilotApp` (v2.8) remains the
  documented path that removes Copilot at its source.
- **Access-denied writes now report as `[WARN]`, not `[ERROR]`.** When a
  third-party AV tamper-guard or a TrustedInstaller-protected key denies
  an otherwise-valid elevated write (e.g. the `DEBLOAT.Dsh.*` Widgets/News
  policies under some Bitdefender configs), the engine now classifies it
  as a warning with a clear cause — *"access denied (AV tamper-protection
  or protected key)"* — instead of a hard error that looks like a kit bug.
  Genuine failures still surface as errors.

## What's new in v2.9

- **Baseline bumped to KB5101650** (July 14 2026 Patch Tuesday, builds
  26100.8875 / 26200.8875) — Microsoft's largest security release to
  date (570 CVEs fixed).
- **Block the "Ask Copilot" File Explorer shell extension** (2 new AI
  policies). KB5101650 surfaced "Ask Copilot" as a File Explorer Home
  **hover action**; the same Copilot packaged-COM handler also owns the
  right-click "Ask Copilot" verb. The kit now adds the extension's
  CLSID `{CB3B0003-8088-4EDE-8769-8B354AB2FF8C}` to the Shell Extensions
  **Blocked** list (HKLM + HKCU), removing the entry without uninstalling
  Copilot. Community-identified CLSID (confirmed across multiple
  independent sources), fully reversible.
- **Reviewed, no action needed**: KB5101650's other changes (Point-in-Time
  Restore, Bluetooth/AirPods fixes, faster File Explorer, Secure Boot
  cert rollout) are not AI/privacy surfaces. The File Explorer Home hover
  action is Copilot-app driven, so `RemoveMicrosoftCopilotApp` (v2.8) plus
  this CLSID block cover it.

## What's new in v2.8

- **Baseline bumped to June 2026** — KB5094126 (June 9 Patch Tuesday)
  and KB5095093 (June 23 preview), builds 26100.8737 / 26200.8737.
- **`RemoveMicrosoftCopilotApp` scope fix**. v2.7 wrote this policy to
  HKLM only, but Microsoft defined it as a **User Configuration** policy
  that reads from `HKCU\Software\Policies\Microsoft\Windows\WindowsAI` —
  so it likely never took effect. v2.8 adds the documented HKCU entry
  and keeps the HKLM twin as a best-effort mirror. This policy also
  blocks the **dockable Copilot sidebar** Microsoft started rolling out
  in late May 2026 (the sidebar ships inside the Copilot app; removing
  the app removes the sidebar).
- **Reviewed, no action needed**: KB5095093's NPU standby profile lets
  AI tasks (Studio Effects, Live Captions, on-device Copilot) keep
  running during Modern Standby. Microsoft ships **no dedicated policy**
  to disable NPU-standby processing; the kit's existing
  `systemAIModels=Deny` + Copilot disables are the effective mitigation.
  Similarly, `AgentConnectorMinimumPolicy` (agent connectors CSP) still
  has no documented allowed values, so it stays out of the manifest —
  the kit only ships registry values Microsoft actually documents.
  (Corrected in v2.14.0: not every shipped entry is Microsoft-documented;
  the ones that aren't are labelled `Community` in the manifest.)

## What's new in v2.7

- **Baseline bumped to KB5089549** (May 12 2026 Patch Tuesday, builds
  26100.8457 / 26200.8457). This is the mandatory security update that
  rolls up KB5083631's preview features into GA.
- **`RemoveMicrosoftCopilotApp`** (1 new AI policy). Official Microsoft
  GP/CSP that uninstalls the Copilot app binary from the device if it
  hasn't been launched in 28 days. Stronger than `TurnOffWindowsCopilot`
  which only hides the UI. Works on 25H2 Pro/Enterprise/Education.
- **`LockBatchFilesWhenInUse`** (1 new HARD policy). Enables batch file
  secure mode: the command processor locks `.bat`/`.cmd` files during
  execution, preventing runtime tampering or command-substitution
  attacks. No reboot required.

## What's new in v2.6

- **Baseline bumped to KB5083631** (April 30 2026 preview, builds
  26100.8328 / 26200.8328).
- **IsoEnvBroker disabled** (2 new policies). KB5083631 introduces
  taskbar-based AI agent monitoring and a system-level "experimental
  agentic features" broker service (`IsoEnvBroker`). The kit now
  disables the broker via its `Enabled` registry value **and**
  stops + disables the service, preventing background AI agents
  (including third-party ones) from running through the Windows
  agentic framework.
- **Mandatory ASLR removed** from `HARD.Mitigation.System`.
  `ForceRelocateImages` broke Cygwin/MSYS2-based tools (Git for
  Windows, etc.) by randomizing DLL load addresses that `fork()`
  requires to be fixed. The remaining mitigations (DEP, BottomUp,
  HighEntropy, SEHOP) are unaffected.

## What's new in v2.5

- **Honest labelling of the AI actions menu gap**. The
  `HideAIActionsMenu=1` policy that was supposed to hide the
  right-click "AI actions" submenu on images is confirmed **not
  effective on build 26200**. Microsoft only wired it starting at
  build 26220.7344+. There is **no working registry fix** on 26200 —
  the menu and its actions (Generative erase, Remove background, Blur
  background, Erase objects) remain functional. The existing
  `HideAIActionsMenu` entries are retained (they'll work once your
  build updates to 26220+) and re-labelled to say "best-effort;
  bypassed on 26200+". (Corrected in v2.14.0: no source documents which
  builds honour `HideAIActionsMenu`, so the kit no longer claims any build
  range. The 26220 figure came from release notes about a different,
  Settings-driven change.)
- **New diagnostic `src/Snapshot-AIShellVerbs.ps1`**. Read-only.
  Enumerates the shell verbs registered under
  `HKLM\SOFTWARE\Classes\SystemFileAssociations\image\Shell` (and
  related), plus the current state of the kit-managed AI-action keys,
  so we can target specific shell registrations if a workaround is
  found. Run it with
  `powershell -NoProfile -File src\Snapshot-AIShellVerbs.ps1`.

## What's new in v2.4

- **Interactive launcher picker**. Double-clicking `0AI_Apply.cmd` no
  longer runs straight to the engine — it opens an arrow-key / SPACE
  checkbox picker so you can choose which categories to apply without
  typing a command line. `DEBLOAT` is still off by default and flagged
  in red. Passing any CLI parameter (`-Categories`, `-Select`,
  `-WhatIf`) skips the picker, so automation is unaffected. Defined in
  `src/module/OAi.UI.Launcher.psm1`.
- **Codepage fix in the launcher**: `0AI_Apply.cmd` now sets
  `chcp 65001` before spawning PowerShell so the box-drawing characters
  in the picker render cleanly on default conhost.

## What's new in v2.3

- **New architecture** — layered, manifest-driven, PowerShell-first. Each
  policy is a data record in `src/manifest/*.psd1`, dispatched by
  `src/module/OAi.Engine.psm1`, orchestrated with real parallelism by
  `src/module/OAi.Runner.psm1`. See `docs/ARCHITECTURE.md`.
- **5-category model** replaces the v2.2 A/B/C menu.
- **Parallel execution** — registry writes and service toggles run in
  parallel with per-group caps (reg-safe=16, sc-safe=8, appx=1, defender=1,
  mitigation=1, report=4). Slow Appx removals in `DEBLOAT` no longer block
  fast reg writes in `PRIV`/`HARD`. **Requires PowerShell 7+** (or the
  `ThreadJob` module installed on 5.1). Stock Windows 11 ships Windows
  PowerShell 5.1 *without* `ThreadJob`, so the launchers normally take the
  **sequential** path and print one `[i]` note saying so — that is the
  expected case, and a full run still finishes in a few seconds.
- **Symmetric revert** via `run.json` — every action recorded at apply time
  is reversed through the same dispatcher, not a hand-maintained list.
- **`-WhatIf` dry-run** prints the plan grouped by Confidence and exits
  without making changes.
- **`Verify.ps1`** is a first-class read-only command that diffs expected
  vs current state for every policy.
- **Pester schema tests** in `tests/Manifest.Tests.ps1` run anywhere with
  `pwsh` installed (no Windows cmdlets required). (Corrected in v2.14.0:
  they never passed on Pester 5 or later — every test failed with
  `Get-AllPolicies is not recognized`. Fixed in v2.14.0.)

No v2.2 policy was dropped. The `HideAIActionsMenu` entry is labelled
`Community` and the Narrator `ImageDescriptionsEnabled` entry is labelled
`BestEffort`, matching the v2.2 caveats. (Corrected in v2.14.0: v2.13.0
removed the v2.2 policy `DisableSettingsAgenticSearch`, because it never
existed. The Narrator entry is now `Community`: no source was found for it.)

### v2.3 hotfixes (post-release)

- **Manifest loader fix**: `Import-PowerShellDataFile` silently returns only
  the first element of a top-level `@(...)` on Windows PowerShell 5.1, which
  was dropping ~93% of policies. All four entry points now use an AST-based
  loader (`Parser::ParseFile` + `SafeGetValue` + flatten).
- **ANSI escape fix**: PS 5.1 doesn't recognize `` `e ``; switched to
  `[char]27` so the colored console UI renders correctly on 5.1.
- **Empty report fix**: `_Apply-Report` now coerces `$null` to `@()` so
  report files always write valid JSON instead of zero-byte files.
- **Broader AI component snapshot**: `AUDIT.AI.ComponentSnapshot` now also
  surfaces `MicrosoftWindows.Client.AI*`, Copilot, Recall, and
  SemanticAnalysis/ContentExtraction/ImageSearch packages so the report is
  useful on regular Win11 Pro boxes, not just Copilot+ PCs.
- **Smart App Control audit dropped**: removed `AUDIT.SmartAppControl.State`.
- **+12 PRIV policies**: online speech recognition, Cloud Content / consumer
  features, Tailored Experiences with Diagnostic Data, online tips, Find My
  Device, feedback notifications.

---

## Compared with Win11Debloat

[Win11Debloat](https://github.com/Raphire/Win11Debloat) is a popular,
well-maintained debloat and UI-tweak script. v2.15.0 took several ideas
from it (see the v2.15.0 notes). It also does things this kit deliberately
avoids. That is not a judgement on Win11Debloat; the two tools have
different goals:

| Win11Debloat does | 0AI instead | Why |
|---|---|---|
| Applies `.reg` files with `reg import` | Writes each value itself and keeps a per-value JSON snapshot | `reg import` is what behavioural antivirus flagged in v2.9 (see v2.9.4) |
| Blocks Store search suggestions with an Everyone-Deny ACL on `store.db`, and undoes it with `takeown`/`icacls` | Not shipped | Seizing or denying ACLs reads as defense evasion, and it is not reversible from a snapshot |
| Force-removes Edge (stub `MicrosoftEdge.exe`, `AllowUninstall`) | Not shipped | Edge is serviced by Windows; the kit disables Edge's AI and telemetry by policy instead |
| Points the `ms-gamebar` protocol at `systray.exe` | Not shipped | Hijacking protocol handlers is a technique AV watches for |
| Turns off hibernation, BitLocker auto-encryption | Not shipped | Security or data-loss trade-offs outside a privacy kit's job |
| Many UI tweaks (taskbar, Start layout, Explorer) | Not shipped | Out of scope: 0AI covers AI, privacy and hardening |
| No Defender, ASR, RDP, CredSSP or exploit-mitigation hardening | `HARD` category | Win11Debloat is not a hardening tool |

Its labels and paths also differ in places (for example, telemetry level
`0` written under `CurrentVersion\Policies`, and telemetry undo that sets
level `3` instead of restoring the previous value). 0AI labels every entry
`Documented`, `BestEffort` or `Community`, and Revert restores the value
that was there before.

## What this script does NOT do

- Does **not** force the Windows Firewall on.
- Does **not** force Defender Real-Time Protection on.
- Does **not** probe or report Smart App Control state.
- Does **not** reinstall removed Appx packages on revert.
- Does **not** make any network calls.
- Does **not** touch app-private storage. It uses Microsoft-documented
  policy keys wherever they exist; the entries it ships that only third
  parties document are labelled `Community` in the manifest
  (`src/manifest/*.psd1`), and some of those are under review (see the
  v2.14.0 notes).
- Does **not** reliably hide the "AI actions" submenu from the image
  right-click. The kit writes `HideAIActionsMenu`, but that value comes from
  third-party sources and no source documents which builds honour it.
  Microsoft's release notes describe a Settings-driven change instead: the
  AI Actions section hides when every action is turned off under
  **Settings > Apps > Actions**.
- Does **not** uninstall the local Image Generation AI component on Copilot+
  PCs — that is Settings-only with no policy equivalent. See *Manual steps the
  kit cannot perform*.
- Does **not** enable Administrator Protection. It is real hardening but can
  lock you out of elevation if Windows Hello is not enrolled — see *Optional
  hardening*.

These are intentional design choices.

---

## Execution policy

The launchers invoke PowerShell with `-ExecutionPolicy Bypass` — the same
posture as v2.2. The scripts are not code-signed. If your environment
requires signed scripts, import the modules directly from an elevated
prompt or sign them yourself.

---

## Antivirus false positives

**Third-party AV will likely flag this kit. That is expected, and it is not
a bug we can fully engineer away.** Behaviour-based engines (Bitdefender
Advanced Threat Defense, Norton SONAR, etc.) score an *unsigned PowerShell
script launched with `-ExecutionPolicy Bypass`* that also:

- changes Microsoft Defender settings (`Set-MpPreference`, ASR rules),
- stops and disables services (DiagTrack, WerSvc, TermService),
- bulk-writes `HKLM\SOFTWARE\Policies\...` keys, and
- removes Appx packages,

…and that combination is a near-perfect match for the behavioural signature
of real system-tampering malware. The irony is that most of what the kit
does *strengthens* Defender — the heuristic cannot tell the difference
between "hardens the machine" and "tampers with security settings".

**What we have already done about it:**

- **v2.9.1** removed the one genuinely malware-shaped *technique* in the kit
  — a machine-wide write into `HKLM\...\Shell Extensions\Blocked` (MITRE
  **T1112**, disabling shell / security extensions).
- **v2.9.4** removed the one malware-shaped *artifact*: the kit no longer
  spawns `reg.exe` or writes `.reg` files. Bitdefender was deleting our own
  exported `.reg` backup and blocking the process as a result (see the
  v2.9.4 notes). Registry backups are per-value JSON snapshots now.

The kit uses Microsoft-documented policy keys wherever they exist; the
entries it ships that only third parties document are labelled `Community`
in the manifest. The kit will not adopt evasion techniques to dodge AV
detection; that would be exactly the wrong trade for a security tool.

**What to do:** if you trust the source, add a folder exclusion for the kit
before running it.

- *Bitdefender*: **Protection → Antivirus → Settings → Manage exceptions →
  Add an exception** → the kit's folder, and tick **Advanced Threat
  Defense** as well as On-Access scanning. An Antivirus-only exclusion is
  not enough — the behavioural module is usually what fires.
- Re-enable protection afterwards. Do not leave AV disabled.

If a scanner reports a *specific detection name* (e.g. `Gen:Variant...`,
`Heur.BZC...`, `ATD:...`) rather than a generic behaviour block, that is
worth reporting as an issue — a named signature hit may indicate something
we should look at, whereas a generic behavioural block is inherent to what
the tool does.

---

## Optional hardening (not applied by the kit)

### Administrator Protection

Rolling out from **KB5120998**, off by default. Every action needing admin
rights requires a Windows Hello check, so malware cannot silently elevate using
an admin token.

```
Group Policy: Computer Configuration > Windows Settings > Security Settings >
              Local Policies > Security Options >
              "User Account Control: Configure type of Admin Approval Mode"
              -> "Admin Approval Mode with Administrator protection"

Registry:     HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
              TypeOfAdminApprovalMode (DWORD) = 2
```

**Read this before enabling.** Windows Hello must already be enrolled. With no
PIN or biometric configured you will be unable to complete elevation prompts —
including the one this kit needs to run. Reports on 25H2 also describe the
toggle not appearing at all, or registry-enabled prompts never asking for a
PIN. Enable it only on a machine with Hello working, and verify you can still
elevate before relying on it.

**Resolved known issue.** From the September 2026 preview (KB5124010),
non-admin users could not make Remote Desktop connections *to* a PC with
Administrator protection on (error 0xC000000D, "The token that was passed to
the function is invalid"). **Fixed in KB5127936 (26200/26300.9818)**, and for
24H2 Enterprise/Education in KB5132061 (26100.9974). If you turned
Administrator protection off as a workaround, you can turn it back on once
updated. The .9818 preview briefly caused a different RDP problem
(client-side certificate mismatch), fixed in KB5132061 (.9974).

### Known Windows issues

**Smart App Control could not be turned back on** (grayed out in Windows
Security after it was turned off). **Fixed in KB5127936 (.9818) and later**,
so updating is the real fix; the workaround below is only for PCs that
cannot update yet. PCs where it was still on were never affected. The kit does not touch Smart App
Control and does not apply Microsoft's workaround, because it is a
temporary feature override rather than a policy. If you need it, Microsoft's
fix is to run this in an elevated Command Prompt and restart:

```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Policies\Microsoft\FeatureManagement\Overrides" /v 2883193997 /t REG_DWORD /d 1 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Policies\Microsoft\FeatureManagement\Overrides" /v 2850574478 /t REG_DWORD /d 1 /f
```

Managed fleets can instead use the two Known Issue Rollback Group Policies
Microsoft links from the
[KB5134133 page](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/10/kb5134133-windows-11-24h2-25h2-26h2-update)
(both must be installed and set to **Enabled**). Once on .9818 or later,
delete the two values again (`reg delete` with the same key and `/v` names).

**Memory integrity (HVCI) may turn itself on during an update.** From
KB5127936, Microsoft enables memory integrity on eligible PCs during updates
"while respecting existing user or IT administrator choices"; on some devices
this also enables virtualization-based security. Kernel drivers that are not
compatible are blocked. The kit does not set memory integrity either way, and
it does not conflict with the kit's exploit mitigations (those are per-process
user-mode settings). Leave it on unless a driver you need is blocked; Windows
Security > Device security > Core isolation shows the setting.

### Optional: require NTLM signing (not applied by the kit)

KB5132061 (November 2026) makes Windows clients offer NTLM message signing by
default (CVE-2026-118737). Servers still accept unsigned clients until **May
2027**, when they start requiring signing. To require it early on a PC that
*accepts* NTLM connections (for example, one sharing folders), Microsoft
documents ([KB5135557](https://support.microsoft.com/help/5135557)):

```
HKLM\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0
ServerRequireNtlmSign (DWORD) = 1      (no restart needed)
```

Unsigned clients, such as some old NAS boxes, printers or scanners, are then
rejected, so check the *Microsoft-Windows-NTLM/Operational* log (events
4022/4023) first. Never set `ClientAllowUnsignedNtlm = 1` except as a
temporary compatibility workaround: it turns the new client protection off.

## Manual steps the kit cannot perform

Some AI removal is Settings-only — Microsoft ships no policy or registry
equivalent, so a manifest-driven tool cannot do it. Worth doing by hand:

- **Uninstall the local Image Generation model** (Copilot+ PCs, KB5121003 or
  later): Settings → System → **AI components** → uninstall. This is currently
  the *only* AI component Microsoft made removable — it was split into its own
  package on 28 July 2026. The other AI components on that page have no removal
  path yet. `AUDIT.AI.ComponentSnapshot` reports which are present.

---

## Known incompatibilities

`HARD.Mitigation.System` force-enables DEP / BottomUp / HighEntropy / SEHOP on
**every** process. On Windows 11 those are already the default for
well-behaved software, so the only binaries whose behaviour actually changes
are the ones that deliberately **opted out** — which is exactly the software
most likely to need the opt-out:

- **Cygwin / MSYS2 / Git for Windows.** Confirmed: the `ForceRelocateImages`
  (mandatory ASLR) member of this policy broke Cygwin's `fork()`, which needs
  DLLs at fixed addresses. `ForceRelocateImages` was removed from the kit for
  this reason; the remaining four are milder but the category of risk is the
  same.
- **Licensing / DRM / dongle software** (CodeMeter, FlexNet, Autodesk Network
  License Manager). Packed, anti-tamper, often legacy runtimes.
- Old software using self-modifying code or custom exception handlers.

If you use any of the above and see crashes after applying, test it: run
`0AI_Revert.cmd` (which now resets the mitigations to Windows defaults) and
reboot. If the problem persists, it was not this policy.

**Separately — CodeMeter and behavioural antivirus.** WIBU documents that
CodeMeter *self-terminates* when it detects a process attached to it, which is
what behavioural AV (e.g. Bitdefender Advanced Threat Defense) does. The vendor
fix is an AV exclusion for `CodeMeter.exe`. This is unrelated to 0AI.

**And what this kit cannot cause: kernel bugchecks (BSODs).** It installs no
kernel drivers and every mitigation it sets is user-mode. If you are
bugchecking, run `src\Snapshot-CrashEvidence.ps1` and look at the actual
faulting driver — an unstable memory overclock (XMP/EXPO) and third-party
ring-0 drivers are the usual answers.

---

## Locked registry keys

If a policy reports:

```
[WARN] ... access denied - not applied: Attempted to perform an unauthorized
       operation. | key ACL: owner=...; explicit DENY for ...
```

…then the key is **locked**, and the kit stops there by design.

This happens even when you are running elevated, because registry
permissions are set **per key**. Common causes:

- Another debloat/privacy tool wrote the setting and then applied a `Deny`
  ACE so Windows could not undo it. (This is a popular trick, and it also
  blocks *every* later tool — including this one.)
- The key is owned by `TrustedInstaller` or `SYSTEM` and Administrators were
  never granted write access.
- Endpoint security software is guarding the key.

**If another value in the same key writes fine, the key's permissions are
not the cause**: Windows has no per-value permissions. Something is
filtering that one value instead:

- **Windows' UserChoice Protection Driver (UCPD)**, which blocks scripted
  writes to `Dsh\AllowNewsAndInterests` (and to default-app choices). The kit
  recognises this case: it skips that policy with the Group Policy route
  (*Windows Components > Widgets > Allow widgets = Disabled*) and Verify shows
  `n/a`. The kit does not disable UCPD.
- Endpoint security software with registry protection; its own log names
  the blocked value.

**The kit deliberately does not take ownership or rewrite ACLs to force the
write.** Seizing ownership of a protected key is a defense-evasion technique
— it is what the antivirus fixes in v2.9.1 and v2.9.4 were about, and doing
it here would re-earn the malware classification for a cosmetic win.

If you want the setting applied, inspect the key yourself first (use the key
the warning names):

```powershell
Get-Acl 'HKLM:\SOFTWARE\Policies\<key from the warning>' | Format-List Owner, AccessToString
```

Then decide consciously whether to grant Administrators write access via
`regedit` (right-click the key → **Permissions**). A single skipped
`[WARN]` policy is not a failed run — every other policy still applied.

**Leftover `IsoEnvBroker` key (v2.14.5 and earlier).** On PCs without the
IsoEnvBroker service, older versions created
`HKLM\SYSTEM\CurrentControlSet\Services\IsoEnvBroker` holding only
`Enabled = 0`. Windows ignores it. To remove it, run this in an elevated
PowerShell; it deletes the key only when it really is just that leftover:

```powershell
$k = 'HKLM:\SYSTEM\CurrentControlSet\Services\IsoEnvBroker'
if ((Test-Path $k) -and -not (Get-Service IsoEnvBroker -ErrorAction SilentlyContinue)) {
  $names = @((Get-Item $k).Property)
  if (($names.Count -eq 1) -and ($names[0] -eq 'Enabled') -and (@(Get-ChildItem $k).Count -eq 0)) {
    Remove-Item $k; 'removed leftover IsoEnvBroker key'
  } else { 'key has other content - left alone' }
} else { 'nothing to remove' }
```

---

## Localization

The kit pins its thread to **`InvariantCulture`** at every entry point
(`Apply.ps1`, `Revert.ps1`, `Verify.ps1`, `Snapshot-AIShellVerbs.ps1`).

This is not cosmetic. PowerShell's `-match`, `-replace` and `-like` are
case-insensitive **and fold case using the current culture**. On Turkish and
Azeri locales, uppercase `I` (U+0049) folds to dotless `ı` (U+0131) — which
is outside the `a-z` range. Real consequences observed on a Turkish machine
before v2.9.3:

- report filenames were corrupted (`AUDIT.AI...` → `AUD_T.A_...`), because
  the "invalid filename character" class `[^A-Za-z0-9._-]` matched every `I`;
- the AI-candidate scanner in `Snapshot-AIShellVerbs.ps1` failed to match a
  registry key literally named **`AI`** — the exact thing it looks for.

Pinning the culture fixes every present *and future* call site at once,
rather than patching them one at a time. Pinning `CurrentUICulture` as well
means framework and OS error messages come back in English, so the
access-denied detection in `OAi.Engine.psm1` also works on non-English
Windows installs.

---

## File layout

```
/
|-- 0AI_Apply.cmd            launcher
|-- 0AI_Revert.cmd           launcher
|-- 0AI_Verify.cmd           launcher
|-- src/
|   |-- Apply.ps1
|   |-- Revert.ps1
|   |-- Verify.ps1
|   |-- Snapshot-AIShellVerbs.ps1    read-only AI shell-verb diagnostic
|   |-- Snapshot-CrashEvidence.ps1   read-only crash/BSOD evidence collector
|   |-- manifest/            data: one .psd1 per category
|   |-- retired/retired.psd1 Ids older versions applied that Revert can still undo
|   `-- module/              engine + runner + UI + launcher picker + version
|                            + shared manifest loader (OAi.Manifest.psm1)
|                            + admin-only backup folders (OAi.BackupAcl.psm1)
|                            + snapshots from older backups (OAi.BackupHistory.psm1)
|                            + restore point / domain checks (OAi.System.psm1)
|                            + per-user targets for -AllUsers (OAi.Users.psm1)
|-- tests/  Manifest, BackupAcl, BackupHistory, Modules, NotApplicable, System, Users (*.Tests.ps1)
|-- docs/ARCHITECTURE.md
|-- legacy/                  v2.2 .bat scripts, preserved for reference
`-- README.md                (this file)
```

---

## Legacy v2.2

The v2.2 `.bat` scripts are still in the repo under `legacy/`:

- `legacy/0AI_Apply_v2_2.bat`
- `legacy/0AI_Revert_v2_2.bat`

They are unchanged from the `823d2da` commit on `main` and continue to work
on any Windows 11 build. Use v2.2 if you prefer a single self-contained
batch script; use v2.3 if you want the manifest-driven design, parallel
execution, `-WhatIf`, structured revert, and Pester schema tests.

---

## Safety & reversibility

Before making changes, Apply:
- Creates a best-effort **System Restore Point**
- Writes per-policy backup snapshots to a new admin-only folder,
  `%ProgramData%\0AI_Backups\<account SID>\<timestamp>\` (read-only for you;
  before v2.14.2: `%USERPROFILE%\0AI_Backups\<timestamp>\`)
- Saves `apply.log`, `run.json`, and `verification.txt`

Revert:
- Reads the newest trusted backup's `run.json`. A backup that programs
  without admin rights could have changed (v2.14.1 or earlier) needs a typed
  `YES` or `-AllowUnlockedBackup`, and is then copied to an admin-only folder
  first; one containing a link is refused
- For a policy the newest run skipped (already in place, so no snapshot),
  restores the value from the newest older backup that recorded one
- Restores registry values from per-value JSON snapshots. The value's
  location always comes from the manifest; a snapshot for a different key,
  or with a non-registry type, is refused. Backup files are looked up by
  name inside the backup folder; paths recorded in `run.json` are not
  followed
- Reads legacy `.reg` backups (v2.9.3 and earlier) in memory for the one
  policy value only, and writes that value itself. It never runs
  `reg import`
- Undoes retired policies (Ids an older version applied, listed in
  `src/retired/retired.psd1`) using the location from that list, and
  removes inert leftover values when no snapshot shows they existed before
- Prints a `[warn] … skipped` line for any Id that is neither live nor
  retired
- Restores Defender preferences from the pre-run snapshot
- Removes the ASR rules it added
- **Resets** the process mitigations to Windows defaults (deletes the system
  `MitigationOptions` override; reboot required). It does **not** force them
  off — see the v2.10.0 notes
- Does **not** reinstall removed Appx packages (by design)

---

## Threat model

Designed to:
- Prevent silent background AI activity
- Reduce data collection and agentic behaviour
- Preserve system stability and update compatibility

> Security correctness is prioritized over cosmetic enforcement. Aggressive
> or undocumented techniques are intentionally excluded.
