# QuickScreenshot User Guide (Wiki)

QuickScreenshot (Quick Screen Capture) is a lightweight screenshot and screen-recording tool that resides in the system tray. It supports window capture, region capture, long screenshots (scrolling capture), screen recording, text recognition (OCR), screen color picking, image annotation and editing, pin-to-top (floating stickers), and screenshot library management. All common operations can be assigned custom hotkeys, and the app supports launch-on-startup and a multilingual interface.

> **About hotkeys**: This guide uses the *default* hotkeys as examples. All shortcuts can be viewed and changed in **Settings → Hotkeys**. Early versions defaulted to `Shift+Win+Z` (capture) and `Shift+Win+X` (show screenshot list); the current version defaults to `Alt+Z` / `Alt+X` and others. The actual key bindings depend on your current software settings.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Usage Scenarios](#usage-scenarios)
   - [Scene 1: Window Capture](#scene-1-window-capture)
   - [Scene 2: Region Capture](#scene-2-region-capture)
   - [Scene 3: Editing Screenshots](#scene-3-editing-screenshots)
   - [Scene 4: Screen Color Picker](#scene-4-screen-color-picker)
   - [Scene 5: Save Clipboard Image as File](#scene-5-save-clipboard-image-as-file)
   - [Scene 6: Multiple Screenshots & Batch Management](#scene-6-multiple-screenshots-and-batch-management)
   - [Scene 7: Pin Screenshot to Screen](#scene-7-pin-screenshot-to-screen)
   - [Scene 8: Settings](#scene-8-settings)
3. [Advanced Features](#advanced-features)
   - [Long Screenshot (Scrolling Capture)](#long-screenshot-scrolling-capture)
   - [Screen Recording](#screen-recording)
   - [OCR (Text Recognition)](#ocr-text-recognition)
   - [Magnifier](#magnifier)
4. [Screenshot Library (Gallery) Management](#screenshot-library-gallery-management)
5. [Annotation Tools in Detail](#annotation-tools-in-detail)
6. [Settings in Detail](#settings-in-detail)
7. [Hotkey Quick Reference](#hotkey-quick-reference)
8. [File Storage Locations](#file-storage-locations)
9. [FAQ](#faq)

---

## 1. Quick Start

1. Run the program; its icon appears in the system tray (taskbar notification area).
2. Press the default capture hotkey (e.g. `Alt+Z`) to start capturing; the entire screen is covered with a semi-transparent overlay.
3. Move the mouse over the target window (it auto-snaps to the window edges) or hold the left button and drag out a rectangular region.
4. In the toolbar below the selection, choose an annotation tool to edit (optional).
5. Finish: double-click the selection with the left button (or press `Ctrl+S` / right-click, depending on settings); the screenshot is saved to a local file automatically and copied to the clipboard per your settings.
6. Paste it into any app such as a chat or document, or manage it centrally in the screenshot library.

---

## 2. Usage Scenarios

### Scene 1: Window Capture

Press the capture hotkey to enter window-selection mode, then move the mouse over the window you want to capture. The program automatically detects and highlights that window's border. At this point:

- **Left-click**: selects that window's bounds and enters manual-adjustment mode, where you can drag the marquee and the corner/edge handles to fine-tune the captured region;
- **Left double-click**: captures that window directly, closes the capture window, and saves the image to the clipboard and a local file.

Afterward you can paste the image from the clipboard into other apps, or copy the file into File Explorer.

### Scene 2: Region Capture

After pressing the capture hotkey to enter window-selection mode, hold the **left button and drag** the mouse to define the location and size of the selection. Once released, you enter manual-adjustment mode, where you can drag the marquee or handles to resize and reposition; left double-click also completes the capture.

### Scene 3: Editing Screenshots

When you enter "manual selection adjustment" mode in the capture window, a toolbar appears at the bottom-right corner of the marquee. Click a button on the toolbar to annotate or doodle within the selection. Currently supported:

- Rectangle, ellipse, arrow, pen (freehand), highlighter, text, mosaic, watermark, eraser, clear, undo, redo, done.

> Besides editing on the fly during capture, you can also edit afterward: open the app tray, **right-click → Edit** to edit the most recent screenshot; or press the "show screenshot list" hotkey (`Alt+X`) to open the library, select a file, then click the toolbar's "Edit" button (or press `Ctrl+E`) to enter the editing window.

### Scene 4: Screen Color Picker

Press the capture hotkey to enter window-selection mode, then move the mouse to the screen position whose color you want to pick. A floating tooltip shows that position's color value in real time. Left-click copies the color to the clipboard. Press `ESC` to close the capture window.

> The copied color format (HEX / RGB / HSL, etc.) can be selected in **Settings → Screen Capture Settings → Color Format**; whether color copying is enabled is controlled by the "Copy Color" switch.

### Scene 5: Save Clipboard Image as File

Press the "show screenshot list" hotkey (`Alt+X`) to open the library window, then press `Ctrl+V` or click the toolbar's "Paste" button. The image in the clipboard is saved as a temporary screenshot file and shown in the list, and is also copied to the clipboard. Press `ESC` to close the window and open File Explorer; then paste the file with `Ctrl+V` in the target directory.

### Scene 6: Multiple Screenshots & Batch Management

Repeat Scene 1 / Scene 2 to capture multiple screenshots. Press the "show screenshot list" hotkey (`Alt+X`) to open the library; all screenshot files are shown in the list:

- Hold `Ctrl` or `Shift`, or drag on empty space to box-select, to choose the screenshots you want to copy;
- Press `Ctrl+C` to copy or `Ctrl+X` to cut (you can also click the toolbar's Copy / Cut buttons) to copy the files to the clipboard;
- Paste them into another app or File Explorer.

### Scene 7: Pin Screenshot to Screen

After capturing, you can **pin it to the screen** (floating sticker): click the "Pin to Top" button in the capture toolbar, or right-click in the library and choose "Pin to Top". The pinned image floats on top as a small window; it can be copied, saved as, closed, or restored to original size independently. Multiple sticker windows can coexist (close all at once).

### Scene 8: Settings

Click "Settings" at the top-right of the main window to open the settings panel. Main options include:

- **AutoStart**: whether the program launches automatically on system startup.
- **Language**: the program's interface language.
- **Copy image**: whether to copy the bitmap to the clipboard when a screenshot completes.
- **Copy file**: whether to copy the file reference to the clipboard on completion (drag/paste into File Explorer).
- **Copy color**: enables the color-pick-and-copy mode.
- **Draw mouse pointer**: whether to draw the mouse cursor in the screenshot.
- **New screenshot hotkey**: sets the hotkey to start capturing.
- **Show screenshots hotkey**: sets the hotkey to open the library.
- **Reset**: restores all settings to defaults.

---

## 3. Advanced Features

### Long Screenshot (Scrolling Capture)

Suitable for very long content such as web pages, documents, and chat histories:

1. First frame an initial region (usually the visible part of the scrollable content);
2. Click the toolbar's "Scrolling Capture" button to enter stitching mode;
3. Move the mouse into the framed region and hold still; the software automatically drives that region's scrollbar downward, captures continuously, and stitches the frames into one long image. Moving the mouse out pauses; moving it back in resumes;
4. When the content reaches the end or meets your needs, click the toolbar's "Finish Capture" (or press ESC to abort) to end; the long image is saved / copied automatically.

### Screen Recording

1. Frame the recording region;
2. Click the toolbar's "Record" button (or press the record hotkey, e.g. `Alt+R`);
3. The region begins recording; you can adjust the frame rate (default 30 FPS) and whether to record audio in Settings;
4. While recording, press `ESC` or click "Finish Recording" to stop; the video is saved as MP4 and can be opened in the library by double-clicking with the default player.

### OCR (Text Recognition)

Click "Text Recognition" in the capture toolbar to invoke the Windows built-in OCR engine and recognize the text inside the selection. A result window pops up where you can "Copy All" or copy line by line. On older Windows versions that lack system OCR, a corresponding prompt is shown.

### Magnifier

Shows a locally magnified auxiliary view during capture, making it easy to precisely select marquee boundaries and annotation positions at the pixel level.

---

## 4. Screenshot Library (Gallery) Management

The main window is the screenshot library; files are sourced in real time from the screenshot save directory (the program auto-refreshes via file monitoring — additions, modifications, and deletions are reflected immediately).

- **Browse & group**: thumbnails are grouped automatically by capture time (Today / Yesterday / Earlier this week / Last week / Earlier this month / Last month / Earlier this year / Long ago), with each group showing its item count.
- **Select & select-all**: single-click to select (multi-select supported); `Ctrl+A` to select all; the toolbar "Select All" toggles select-all / clear-selection.
- **Copy / Cut / Paste**: `Ctrl+C` copy, `Ctrl+X` cut, `Ctrl+V` paste (import from external sources or clipboard images).
- **Edit**: `Ctrl+E` edits the selected image (videos auto-open with the player).
- **Open folder**: `Ctrl+O` locates the selected file in File Explorer.
- **Copy path**: copies the full path of the selected file to the clipboard.
- **Delete**: `Delete` removes the selected file from disk.
- **Pin to top**: after selecting, click "Pin to Top" to display it on top.
- **Compress**: after selecting several files, click "Compress" / "Compress to…" to package them into a ZIP.
- **Context menu**: right-click a thumbnail; the program inserts "Edit", "Pin to Top", "Compress to…" at the top of the system's native menu. After the menu returns, if the file was modified (e.g. rotated), the thumbnail refreshes automatically.
- **Double-click**: images enter annotation editing; videos open with the default player.

---

## 5. Annotation Tools in Detail

| Tool | Description |
| ------- | ---------------------------------------------------- |
| Move | Move the entire marquee without drawing anything |
| Rectangle | Draw a rectangle |
| Ellipse | Draw an ellipse / circle |
| Arrow | A directional line with an arrowhead; style options available |
| Pen | Freehand drawing |
| Highlighter | Semi-transparent highlight; supports "free smear" and "rectangular region" modes |
| Mosaic | Privacy masking; supports "block (pixelate)" and "blur (gaussian)" fills, plus "smear" and "rectangle/ellipse region" application modes |
| Watermark | Add a text watermark or image (pattern) watermark, with adjustable opacity |
| Text | Insert editable text; font size and color background supported |
| Eraser | Erase drawn annotations |
| Clear | Clear all annotations with one click |
| Undo / Redo | Stepwise undo (`Ctrl+Z`) or redo of annotation operations |

Colors can be chosen from a palette, with "More Colors" and "Switch Color Group" supported.

---

## 6. Settings in Detail

Settings are auto-saved to `%APPDATA%\Quick Screenshot\settings.json`, grouped as follows:

### General Settings

- **AutoStart**: run automatically on startup (writes to the registry Run key).
- **Language**: interface language (includes Chinese, English, and several others).
- **Use DirectX capture**: enables more efficient full-screen capture (auto-falls back to GDI on failure).
- **Draw mouse pointer**: whether the screenshot includes the current mouse cursor.

### Screen Capture Settings

- **Copy image**: copy the image to the clipboard on completion.
- **Copy file**: copy the file reference to the clipboard on completion.
- **Copy color**: automatically copy the picked color value on completion.
- **Color format**: picked-color copy format (`#RRGGBB` / `#AARRGGBB` / `R,G,B` / `A,R,G,B` / `H,S,L`).
- **Complete on left double-click**: double-click the marquee to finish capture (can be disabled).
- **Complete on right click**: right-click to finish capture (can be disabled).

### Hotkeys

All four hotkey categories can be toggled independently, and can each combine Ctrl / Shift / Alt / Win modifiers with a chosen primary key:

| Function | Description |
| ----------- | ------------------------------------------- |
| Capture | Start a capture (early default `Shift+Win+Z`, current default `Alt+Z`) |
| Show screenshots / Open app | Cancel capture and open the library (early default `Shift+Win+X`, current default `Alt+X`) |
| Pin to top | Pin the most recent / selected image on top (default `Alt+T`) |
| Screen recording | Start region recording (default `Alt+R`) |

> Changes take effect immediately; click "Reset" to restore defaults.

### Screen Recording

- **Frame rate (FPS)**: options 10 / 15 / 24 / 30 / 60, default 30.
- **Record audio**: whether to record microphone and similar audio, enabled by default.

---

## 7. Hotkey Quick Reference

### Global Hotkeys (editable in Settings)

| Hotkey | Action |
| ------------------------------ | ---------- |
| `Shift+Win+Z` / `Alt+Z` (per settings) | Start capture |
| `Shift+Win+X` / `Alt+X` (per settings) | Cancel capture and open library |
| `Alt+T` | Pin to top |
| `Alt+R` | Start recording |

### Capture / Edit Window

| Hotkey | Action |
| ------------- | ------------ |
| `ESC` | Cancel capture / close editor |
| `Ctrl+S` | Finish capture / save edit |
| `Ctrl+Z` | Undo annotation |
| Left double-click | Finish capture (can be disabled in Settings) |
| Right click | Finish capture (can be disabled in Settings) |
| `Alt+F4` | Cancel capture |
| Arrow keys `← ↑ → ↓` | Move selection |

### Screenshot Library (List Window)

| Hotkey | Action |
| -------------- | ------- |
| `Ctrl+A` | Select all |
| `Ctrl+X` | Cut selected screenshot |
| `Ctrl+C` | Copy selected screenshot |
| `Ctrl+V` | Paste screenshot into list |
| `Ctrl+E` | Edit selected image |
| `Ctrl+O` | Open containing folder |
| `Delete` | Delete selected |
| `Ctrl+Shift+S` | New screenshot |

---

## 8. File Storage Locations

- **Screenshots & recordings directory**: `Pictures\Screenshots` (i.e. `%USERPROFILE%\Pictures\Screenshots`).
- **Settings file**: `%APPDATA%\Quick Screenshot\settings.json`.
- **Startup crash log** (generated on exceptions): `%LOCALAPPDATA%\QuickScreenshot\crash.log`.

---

## 9. FAQ

**Q1: Can't find the tray icon?**  
Click the "^" in the taskbar notification area to expand hidden icons and find the Quick Screenshot icon; double-click to open the main window, right-click the menu to exit.

**Q2: OCR says not supported?**  
Text recognition relies on the Windows 10/11 built-in OCR engine. On systems that are too old this feature is unavailable; you can fall back to a normal screenshot and recognize manually.

**Q3: Screenshot wasn't copied to the clipboard?**  
Please confirm in **Settings → Screen Capture Settings** that "Copy image" or "Copy file" is enabled.

**Q4: Recording has no sound?**  
Please enable "Record audio" in **Settings → Screen Recording**, and confirm the system's default recording device works.

**Q5: Doesn't auto-start on boot?**  
Confirm **Settings → General Settings → AutoStart** is enabled; some systems or security software may block the registry startup entry.

**Q6: Long screenshot stitching incomplete?**  
Keep the scroll speed steady and click "Finish Capture" only after the content has fully scrolled into place; for very long pages, capture in segments is recommended.

**Q7: Hotkeys not responding?**  
Check for conflicts with other software hotkeys, or re-set them in **Settings → Hotkeys** and confirm the corresponding function is enabled.

---

> This document integrates the classic 8-scenario guide with all current-version features (long screenshot, screen recording, OCR, color picker, magnifier, annotation, pin-to-top, and library management), and applies to the current version; the actual on-screen text follows the selected language.


# Screenshots

![Screenshot 01](https://github.com/myado/QuickScreenshot/blob/master/QuickScreenshotProject/Screenshots/en-US/Screenshot%2001.png)

![Screenshot 01](https://github.com/myado/QuickScreenshot/blob/master/QuickScreenshotProject/Screenshots/en-US/Screenshot%2002.png)

![Screenshot 01](https://github.com/myado/QuickScreenshot/blob/master/QuickScreenshotProject/Screenshots/en-US/Screenshots.png)

![Screenshot 01](https://github.com/myado/QuickScreenshot/blob/master/QuickScreenshotProject/Screenshots/en-US/Settings.png)

![Screenshot 01](https://github.com/myado/QuickScreenshot/blob/master/QuickScreenshotProject/Screenshots/en-US/Edit.png)


# _If you find problems and suggestions in use, please tell me how it appears through the issues menu above, and I will fix these problems, thank you!_
