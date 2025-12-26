# Local Build (Windows)

This is a short, practical build recipe for this repo on Windows.

## Requirements

- Windows 10/11
- Visual Studio 2022 (Community or Build Tools) with "Desktop development with C++"
- Windows SDK (installed with VS)
- Optional: Go (only needed for `doit.bat -premake`)

## Build in Visual Studio

1. Open `vs2022\SumatraPDF.sln`.
2. Select `Release` and `x64`.
3. Build one of:
   - `kimoyubi_pdf_viewer` (main app)
   - `kimoyubi_pdf_installer` (installer)

## Build from PowerShell (MSBuild)

If MSBuild is not on PATH, locate it with `vswhere`:

```powershell
$vswhere = Join-Path ${env:ProgramFiles(x86)} 'Microsoft Visual Studio\Installer\vswhere.exe'
$msbuild = & $vswhere -latest -products * -requires Microsoft.Component.MSBuild -find MSBuild\**\Bin\MSBuild.exe
```

Build the viewer:

```powershell
& $msbuild vs2022\SumatraPDF.sln /t:kimoyubi_pdf_viewer:Rebuild "/p:Configuration=Release;Platform=x64" /m
```

Build the installer:

```powershell
& $msbuild vs2022\SumatraPDF.sln /t:kimoyubi_pdf_installer:Rebuild "/p:Configuration=Release;Platform=x64" /m
```

Build the whole solution:

```powershell
& $msbuild vs2022\SumatraPDF.sln /m "/p:Configuration=Release;Platform=x64"
```

Note: In PowerShell, the `/p:Configuration=Release;Platform=x64` part must be quoted
because `;` is a statement separator.

## Output Locations

- Viewer: `out\rel64\kimoyubi_pdf_viewer.exe`
- Installer: `out\rel64\kimoyubi_pdf_installer.exe`

## Regenerate VS Files (only if premake files changed)

If you edit `premake5.*.lua`, re-generate the solution:

```powershell
.\doit.bat -premake
```

This requires Go and uses the `do` tooling in the repo. For more background, see
`docs\md\Build-system.md`.
