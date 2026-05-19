# Windows Terminal Text Reflow Fix

Patches for [Microsoft Windows Terminal](https://github.com/microsoft/terminal) that fix text duplication and garbling when resizing terminal panes. Based on commit [`8fe6c21`](https://github.com/microsoft/terminal/commit/8fe6c21ef).

Related issue: [microsoft/terminal#17033](https://github.com/microsoft/terminal/issues/17033)

## The Problem

When you shrink a Windows Terminal pane (especially with WSL/bash) and expand it back, text gets duplicated, garbled, or the cursor jumps to the wrong position. This is caused by two bugs in the reflow logic and a SIGWINCH storm during rapid resize.

## What's Fixed

### 1. Attribute Copy Bounds (`textBuffer.cpp`)

`TextBuffer::Reflow()` copies text attributes (colors, styles) beyond the actual text boundary when rewrapping rows. `oldAttr.slice(oldX, oldAttr.size())` reads the entire remaining row, but `CopyTextFrom` only copies up to `state.sourceColumnEnd` columns. This causes attribute data to bleed into adjacent rows, corrupting the visual output.

**Fix:** Bound the attribute `slice()` and `replace()` to match the exact text boundaries from `CopyTextFrom`, with a guard for empty rows.

### 2. Viewport Anchor (`Terminal.cpp`)

When the viewport backs up past a `WrapForced` row during resize, it only checks one row (single `if`). Consecutive wrapped rows cause the viewport to anchor at the wrong position, pushing the prompt up.

**Fix:** Changed the `if` to a `while` loop so `proposedTop` backs past all consecutive `WrapForced` rows.

### 3. Debounced Connection Resize (`ControlCore.cpp`)

During rapid resize (drag or keyboard), every size change sends `_connection.Resize` to ConPTY, which triggers SIGWINCH in bash. Bash redraws the prompt at each intermediate size, causing dozens of overlapping redraws that garble the buffer. This primarily affects WSL/bash -- PowerShell handles resize differently and isn't affected.

**Fix:** Replace the immediate `_connection.Resize` with a 1-second debounced call. `UserResize` stays immediate so the terminal buffer always matches the visual. During mouse drag, the debounce is completely suppressed via a `SetResizeDragging` flag -- no SIGWINCH fires at all, regardless of how long the mouse is held still. On mouse release, `FlushConnectionResize()` fires immediately so bash gets one clean redraw at the final size. Keyboard resize uses the 1s debounce since there's no mouse release signal.

### 4. Mouse Drag-to-Resize (`Pane.cpp`)

Adds a visual grip on pane split dividers for mouse drag-to-resize. On pointer release, calls `FlushConnectionResize()` on child panes.

> Note: The drag-to-resize feature is also available as a standalone patch at [adamklng/windows-terminal-drag-resize](https://github.com/adamklng/windows-terminal-drag-resize).

## Installation

### Option A: Apply Patches (Build from Source)

Requires Visual Studio 2022 with the C++ Desktop and UWP workloads.

```powershell
# Clone Windows Terminal
git clone https://github.com/microsoft/terminal.git
cd terminal
git checkout 8fe6c21ef

# Apply patches
git am patches/0001-Fix-text-buffer-reflow-attribute-bleeding-and-viewpo.patch
git am patches/0002-Add-mouse-drag-to-resize-for-pane-dividers-with-flus.patch
git am patches/0003-Debounce-connection-resize-to-prevent-SIGWINCH-storm.patch
git am patches/0004-Suppress-debounce-entirely-during-drag-resize.patch

# Build in VS 2022
# 1. Open OpenConsole.slnx
# 2. Set CascadiaPackage as Startup Project
# 3. Build > Rebuild Solution
# 4. Debug > Start Without Debugging
```

To make it your default terminal: **Windows Settings > Apps > Default apps > Terminal** and select "Windows Terminal Dev".

### Option B: Sideload Pre-built Package

Download the `.msix` from [Releases](../../releases), then:

1. Enable **Developer Mode** in Windows Settings > For Developers
2. Double-click the `.msix` to install
3. "Windows Terminal Dev" will appear in your Start menu

## Files Modified

| File | Change |
|------|--------|
| `src/buffer/out/textBuffer.cpp` | Bound attribute copy to text boundaries in `Reflow()` |
| `src/cascadia/TerminalCore/Terminal.cpp` | `while` loop for viewport WrapForced backup |
| `src/cascadia/TerminalControl/ControlCore.cpp` | Debounced `_connection.Resize` + `FlushConnectionResize()` |
| `src/cascadia/TerminalControl/ControlCore.h` | `debouncedConnectionResize` in SharedState |
| `src/cascadia/TerminalControl/ControlCore.idl` | `FlushConnectionResize()` WinRT interface |
| `src/cascadia/TerminalControl/TermControl.cpp` | Passthrough to ControlCore |
| `src/cascadia/TerminalControl/TermControl.h` | Declaration |
| `src/cascadia/TerminalControl/TermControl.idl` | WinRT interface |
| `src/cascadia/TerminalApp/Pane.cpp` | Drag-to-resize + flush on mouse release |
| `src/cascadia/TerminalApp/Pane.h` | Drag state and grip members |
| `src/buffer/out/ut_textbuffer/ReflowTests.cpp` | `TestReflowAttributeIntegrity` test |

## Technical Details

### Why WSL/bash but not PowerShell?

The terminal and ConPTY maintain separate text buffers. On resize, ConPTY sends SIGWINCH to the shell. Bash receives SIGWINCH and redraws its prompt at the new width. During rapid resize, bash gets dozens of SIGWINCHs and redraws at intermediate sizes, each adding content to the terminal buffer on top of reflowed text. PowerShell on Windows uses a different resize mechanism and isn't affected.

### Architecture

```
Pane (mouse press)
  -> TermControl.SetResizeDragging(true)    (suppresses debounce)

Pane (mouse drag)
  -> TermControl.SizeChanged
    -> ControlCore._refreshSizeUnderLock
      -> _terminal->UserResize              (immediate - buffer matches visual)
      -> debounce SKIPPED                   (_isResizeDragging == true)

Pane (mouse release)
  -> TermControl.SetResizeDragging(false)
  -> TermControl.FlushConnectionResize
    -> debouncedConnectionResize->flush()   (immediate - bash redraws once)

Keyboard resize (no drag flag)
  -> ControlCore._refreshSizeUnderLock
    -> _terminal->UserResize                (immediate)
    -> debouncedConnectionResize()          (1s debounce)
```

## License

Same as Windows Terminal -- [MIT License](LICENSE).
