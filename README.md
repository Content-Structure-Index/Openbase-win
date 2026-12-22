# CSI OpenBase WinForms

<p align="center">
  <img src=".github/assets/csi-openbase-logo.svg" alt="CSI OpenBase" width="420">
</p>

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

This project is the Windows Forms and WebView2 host for CSI OpenBase. It owns the
Windows UI, desktop settings, backend process lifetime, portable distribution, and
installer. Creator authorization, collection, archiving, and the local web UI are
provided by the separately versioned `csi-openbase` Python package.

Canonical repository: [CSI-OpenBase/winform](https://github.com/CSI-OpenBase/winform)

SSH clone: `git@github.com:CSI-OpenBase/winform.git`

The Python backend is maintained separately in
[CSI-OpenBase/local-web](https://github.com/CSI-OpenBase/local-web).

## Interface Preview

These screenshots show the Windows desktop app using an isolated demo workspace
and synthetic data.

### Local Archive and Task Panel

![CSI OpenBase local archive with recent tasks in the desktop sidebar](.github/assets/screenshots/local-archive-overview.png)

### Video Archive

![Video archive with groups, visible metrics, and archive export](.github/assets/screenshots/video-archive.png)

### Task History

![Task history on its dedicated page](.github/assets/screenshots/task-history.png)

### Data Management

![Clear platform exports, comments, or all local data by scope](.github/assets/screenshots/clear-data-dialog.png)

### Desktop Workspace Settings

![Desktop Settings dialog showing the current workspace and the Change button](.github/assets/screenshots/workspace-settings.png)

### Comment Export Settings

![Configure the comment export directory](.github/assets/screenshots/settings.png)

## First Run

On first launch, the desktop host automatically creates and saves a work
directory at `CSI OpenBase` inside the user's Windows Documents folder, then
starts the local backend without opening a folder picker. If Documents is
unavailable, it uses `%LOCALAPPDATA%\CSI OpenBase\data`. Exported tables, video
archives, comment data, and the local index are stored there. Existing saved
work directories remain selected. Open **设置** in the top menu to see the
current work directory. To switch directories, select **更改…**, choose a folder,
then select **保存**. Cancelling keeps the current directory, and switching does
not move existing data. If a directory cannot be initialized, the main window
shows an error and lets the user select another directory.

The Windows shell includes an expanded-by-default, collapsible task panel beside the local web UI. It
shows the current workspace's active count and recent task status already
presented by the authenticated local page and follows the page's live task
updates. Clicking a task with a video ID, or focusing it and pressing Enter or
Space, opens that work on the correct archive page. The panel is read-only; task creation and execution remain owned by
the Python backend and local web UI. Task times, refresh times, and desktop log
timestamps are always displayed in Beijing time (`UTC+08:00`), regardless of
the Windows system timezone. The top menu has **设置**, **操作**, and **关于**:
**设置** opens the workspace settings dialog, while **操作** contains runtime logs,
the task-panel toggle, and backend restart. The window title includes the
application version from `VERSION`. The About dialog shows the
project author, official GitHub repository, application version, and executable
update date.

The Pop / Creator's Desk visual style uses cream paper, yellow, coral, and
cobalt blue with bold borders and offset shadows. Native menus, the task panel,
and About share this palette; the Python upstream owns the embedded page styles.

## Development

Requirements:

- Windows 10 or later
- .NET 10 SDK
- Microsoft Edge WebView2 Runtime
- CPython 3.15.3 x64 for source, wheel and release builds

To clone the desktop repository with its optional `local-web` submodule in
`python/`, run:

```powershell
git clone --recurse-submodules git@github.com:CSI-OpenBase/winform.git
```

In an existing clone, run `git submodule update --init --recursive` after pulling
the desktop changes. The submodule checks out the backend commit recorded by the
desktop repository. See the [backend README](https://github.com/CSI-OpenBase/local-web#readme)
for dependency setup.

From this directory, build or run the desktop host with:

```powershell
dotnet build .\CSI.OpenBase.Desktop\CSI.OpenBase.Desktop.csproj
dotnet run --project .\CSI.OpenBase.Desktop\CSI.OpenBase.Desktop.csproj
```

The host supports both the `python/` submodule and a standalone checkout in
`../python`. It walks upward from its own application directory to find
`python\scripts\run_openbase.py`, not from the process's working directory.
It prefers the Python project's `.venv\Scripts\python.exe`, then
`venv\Scripts\python.exe`, then `python` on `PATH`.

To run against an installed Python wheel instead of source, specify the
interpreter that contains `csi-openbase`:

```powershell
$env:CSI_OPENBASE_PYTHON = "C:\path\to\venv\Scripts\python.exe"
dotnet run --project .\CSI.OpenBase.Desktop\CSI.OpenBase.Desktop.csproj
```

The configured interpreter is launched as `python -m scripts.run_openbase`.
`CSI_OPENBASE_BACKEND` can instead point directly to a frozen backend executable;
this explicit override takes precedence over packaged and source backends.

## Build Modes

### Local Testing: Frequent Builds

For routine WinForms UI and interaction work, use the fixed local build entry point:

```powershell
.\scripts\build_local.ps1
```

The output path is always:

```text
D:\www\csi\csi-openbase\winform\Release\local\CSI.OpenBase.Desktop.exe
```

To launch immediately after compilation:

```powershell
.\scripts\build_local.ps1 -Run
```

You can also reuse an existing frozen backend:

```powershell
$version = (Get-Content .\VERSION -Raw).Trim()
$env:CSI_OPENBASE_BACKEND = `
  "$PWD\Release\$version\portable\backend\CSI.OpenBase.Backend.exe"
.\scripts\build_local.ps1 -Run
```

Local testing does not bump `VERSION`, run `build_windows.ps1`, or download or
copy Playwright Chromium again. It only cleans and rebuilds `Release\local` and
does not modify any `Release\<version>` directory. Regenerate the frozen backend
only when the Python backend or its dependencies change.

### Release: Complete Build

For a formal release, bump `VERSION`, complete the tests, and then run
`build_windows.ps1`. The full workflow rebuilds an isolated Python environment,
freezes the backend, installs and embeds the matching Chromium, gathers license
materials, and optionally creates the ZIP archive and installer.
`-SkipArchive -SkipInstaller` is only for a complete local release-candidate
build, not routine WinForms testing.

## Versioning

The root `VERSION` file is the only source for the desktop application and release
version. Versions use `x.x.xx`; the patch component runs from `10` through `99`.
The initial version is `0.0.10`, and a rollover such as `1.1.99` produces
`1.2.10`.

Preview or apply the next version with:

```powershell
.\scripts\bump_version.ps1
.\scripts\bump_version.ps1 -Apply
```

The build script reads this value for the executable metadata, installer, and
release directory. Use `-PlanOnly` to inspect all output paths without building.

## Backend Contract

Installed and portable distributions place the frozen backend at:

```text
backend\CSI.OpenBase.Backend.exe
```

The host chooses an available loopback port and sets `CSI_OPENBASE_HOME`,
`CSI_OPENBASE_HOST`, `CSI_OPENBASE_PORT`, `CSI_OPENBASE_DESKTOP_TOKEN`,
`CSI_OPENBASE_INSTANCE_NONCE`, and `CSI_OPENBASE_SESSION_SECRET` for the child
process. It requires an authenticated `/health` response for the same process
instance before navigating WebView2.

While connected, the native task panel mirrors the task records rendered by the
authenticated local page. It does not add another task API polling loop. A backend
restart or workspace change invalidates any in-flight task refresh before the new
page state is shown.

The local page includes a Settings entry for an optional comment export directory.
On Windows, its directory button uses the host's native folder picker through a
source-checked WebView2 message. The Python backend validates and persists the
selection; the host does not duplicate comment-export business logic.
The same page provides incremental comment delivery and an explicit full resync.
Incremental runs retain a complete validated snapshot locally while exporting only
new or materially changed comments plus the relationship context needed to keep
reply threads independently valid.

On exit, the host first posts the token to `/api/shutdown`. If the endpoint or
process does not respond in time, it terminates the complete backend process tree.
User settings, logs, WebView2 state, and isolated creator browser sessions are kept
under `%LOCALAPPDATA%\CSI OpenBase`; creator data remains in the work directory
selected in the application.

## Windows Distribution

The complete build consumes either a Python source directory or a wheel. It creates
an isolated Python environment under `build/python-env`, installs the selected
package and its runtime dependencies there, and packages only that installed
distribution. It does not install anything into the user's active Python
environment.

The build reads `.python-version` and checks CPython 3.15.3 x64 before replacing
any build output. Use `-BootstrapPython` for an explicit interpreter. By default
the script checks the source project's `.venv\Scripts\python.exe` (the sibling
`../python` for wheel builds), then looks for `python` on PATH if that file is
absent. It verifies the isolated environment and the bundled Python DLL as well.

When a separate `local-web` checkout is available as sibling `../python`, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1 -SkipInstaller
```

To build only the runnable directory without a ZIP archive or installer:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1 `
  -PythonSource ..\python -SkipArchive -SkipInstaller
```

To build from the submodule, pass `-PythonSource .\python` explicitly. A separate
source checkout or a published wheel is also supported.

Use another source checkout explicitly:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1 `
  -PythonSource C:\source\local-web -SkipInstaller
```

Or build from a release wheel without any Python source tree:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1 `
  -PythonWheel C:\artifacts\csi_openbase-<backend-version>-py3-none-any.whl -SkipInstaller
```

`-PythonSource` and `-PythonWheel` are mutually exclusive. The build installs the
matching Playwright Chromium, verifies Microsoft's Authenticode signature on the
WebView2 bootstrapper, publishes the .NET host as self-contained `win-x64`, and
collects the applicable dependency license materials. Only `win-x64` is supported.
The generated Python license report explicitly includes PyInstaller and its
dependency closure because its bootloader and runtime enter the distribution.

Artifacts are project-local:

- `Release/<version>/portable/` is the complete portable directory.
- `Release/<version>/portable/backend/` contains the frozen Python runtime.
- `Release/<version>/CSI-OpenBase-<version>-win-x64-portable.zip` is the
  distributable archive; the adjacent `.sha256` file verifies it.
- `Release/<version>/installer/` contains the Inno Setup installer when
  it is enabled.

`-SkipArchive` retains the complete `portable/` build but does not create a ZIP
or SHA-256 file. Use it together with `-SkipInstaller` for a local build-only
release candidate.

Each build recreates only the directory for the current version and preserves
other version directories under `Release/`.

Omit `-SkipInstaller` only on a machine with Inno Setup's `ISCC.exe` on `PATH`.
A missing compiler is a build failure so automation cannot mistake a portable-only
output for an installer. The installed Python package's own legal files are copied
from its distribution metadata to the portable directory's `licenses/backend/`.
Sign the desktop executable, frozen backend, and installer before public
distribution.

## Host-Only Publish

For UI development, publish only the .NET host with:

```powershell
dotnet publish .\CSI.OpenBase.Desktop\CSI.OpenBase.Desktop.csproj `
  -c Release -r win-x64 --self-contained true
```

The complete portable application requires the frozen backend directory and the
WebView2 bootstrapper produced by `scripts/build_windows.ps1`.

## License

CSI OpenBase WinForms is licensed under the Apache License 2.0. See `LICENSE` and
`NOTICE`. Bundled third-party license materials are described in
`THIRD-PARTY-NOTICES.md`.
