# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A patch repo against Microsoft's Windows Terminal (https://github.com/microsoft/terminal) at commit 8fe6c21. Fixes text reflow bugs that cause duplication/garbling when resizing panes, plus adds drag-to-resize and debounced connection resize.

## Build and Test

This is a Windows C++ project (MSVC/MSBuild). Must be built on Windows with Visual Studio 2022.

```powershell
# PowerShell build
Import-Module .\tools\OpenConsole.psm1
Set-MsBuildDevEnvironment
Invoke-OpenConsoleBuild

# Cmd build
.\tools\razzle.cmd
bcz          # clean build
bz           # incremental build
bcz dbg      # debug build
```

### Deploying

1. Open `OpenConsole.slnx` in VS 2022
2. Set **CascadiaPackage** as Startup Project
3. Build > Rebuild Solution
4. Debug > Start Without Debugging (Ctrl+F5)

If the app deploys but doesn't open, uninstall the dev package first:
```powershell
Get-AppxPackage *WindowsTerminalDev* | Remove-AppxPackage
```

### Running Tests

Tests use the WEX/TAEF framework. The text buffer tests are in `src/buffer/out/ut_textbuffer/`.

```powershell
# Run all text buffer unit tests
Invoke-OpenConsoleTests -Test "textBuffer"

# Run a specific test by name (from Developer Command Prompt after build)
te.exe bin\x64\Debug\TextBuffer.Unit.Tests.dll /name:ReflowTests::*
te.exe bin\x64\Debug\TextBuffer.Unit.Tests.dll /name:ReflowTests::TestReflowAttributeIntegrity
```

### Code Formatting

```powershell
runformat    # clang-format C++ and XamlStyler for XAML
```

Style: `.clang-format` (Microsoft base), `.editorconfig` (4-space indent for C++). Follow `doc/STYLE.md` — use Modern C++, WIL for Win32/COM, prefer HRESULT over NTSTATUS.

## Patches

Patch files are in `patches/`. Apply to a clean terminal checkout:

```bash
git checkout 8fe6c21ef
git am patches/*.patch
```

| Patch | What it fixes |
|-------|---------------|
| `0001-Fix-text-buffer-reflow-*` | Attribute bleeding in Reflow() + viewport anchor while-loop + test |
| `0002-Add-mouse-drag-to-resize-*` | Pane divider drag grip + FlushConnectionResize on mouse release |
| `0003-Debounce-connection-resize-*` | 1s debounced _connection.Resize + FlushConnectionResize WinRT chain |
| `0004-Suppress-debounce-entirely-*` | SetResizeDragging flag to fully suppress debounce during mouse drag |

## Architecture (Relevant to This Patch)

### The Reflow Bug

- **`src/buffer/out/textBuffer.cpp`** — `TextBuffer::Reflow()` (~line 2718): attribute copy at line 2872 used `oldAttr.slice(oldX, oldAttr.size())` which copies beyond the text boundary. Fixed to use `state.sourceColumnEnd`.
- **`src/cascadia/TerminalCore/Terminal.cpp`** — `Terminal::UserResize()` (~line 420): viewport backup past WrapForced rows was a single `if`, now a `while` loop.

### The SIGWINCH Storm

- **`src/cascadia/TerminalControl/ControlCore.cpp`** — `_refreshSizeUnderLock()` calls `UserResize` (immediate) then `debouncedConnectionResize` (1s debounce). `FlushConnectionResize()` calls `.flush()` for immediate fire on mouse release.
- **`src/cascadia/TerminalApp/Pane.cpp`** — `_gripPointerReleased` and `PointerCaptureLost` call `FlushConnectionResize()` on child panes.

### Key Components

- **`src/buffer/out/Row.cpp`** — `ROW` class: `MeasureRight()`, `CopyTextFrom()`, `_attr` (RLE-encoded attributes).
- **`src/inc/til/rle.h`** — `til::small_rle`: `slice()`, `replace()`, `resize_trailing_extent()`.
- **`src/inc/til/throttled_func.h`** — `til::throttled_func`: debounce/throttle with `.flush()` method.

### WinRT IDL Chain

`FlushConnectionResize()` is exposed through: `ControlCore.idl` → `TermControl.idl` → called from `Pane.cpp`. Changing IDL files requires a Rebuild (not just Build). If the app fails to launch after IDL changes, uninstall the dev package and redeploy.
