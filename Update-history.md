# QuickScreenshot 2.0.0 Release Notes

> Release date: 2026-08-21 ｜ Previous baseline: 1.x (AssemblyVersion 1.2.3.0)

## 1. Comparison with the 1.x Release

| Capability | 1.x | 2.0.0 |
|------------|-----|-------|
| Capture modes | Region / Full screen / Window | **New: Scrolling capture (whole long page or document in one shot)** |
| Screen recording | Not supported | **New: FFmpeg-based recording to MP4, plus GIF recording** |
| High-DPI accuracy | Coordinate shift at save stage, DrawImage black screen | **Rebuilt coordinate system, pixel-level alignment** |
| Annotation tools | Rectangle / Ellipse / Arrow / Pen / Highlighter / Mosaic / Text / Eraser / Watermark | Carried over and refined |
| OCR text recognition | Supported | Carried over |
| Pin window / Color picker | Supported | Carried over (color picker now supports HSL) |
| Staging & image list | Supported | Carried over |

## 2. Key Features of 2.0.0

### 1. Scrolling Capture (New)
Capture long web pages, long chat histories, and long documents in a single shot — no more stitching segments together.

### 2. Screen Recording (New)
- FFmpeg-based desktop recording outputting **MP4** video files, with recorded mp4s browsable directly in the list.
- **GIF** recording support (`GifRecorder` / `GifEncoder`) for quick short-clip sharing.

### 3. High-DPI Coordinate System Rebuild (Major Improvement)
- Unified three coordinate spaces (physical pixels / screen display / stroke logical size); bidirectional conversion based on `DpiScale` (M11) is encapsulated in `GeometryHelper` (`ScreenToDip` / `DipToScreen` for Point / Size / Rect / Double).
- Fixed the coordinate shift at the save stage (`GetClipedImage`); when `ImageScale ≠ ViewScale` in the edit window, the captured region aligns exactly with the view.
- Fixed the `DrawImage` black-screen issue (the `Bitmap` DPI metadata did not match WPF's default 96 DPI; resolved with `SetResolution(96, 96)`).
- Standardized `ScreenshotControl` child controls (`HollowingOutMask / QuickResizer / PaintBoard / PaintBar / Magnifier`) to all bind `ImagePixelWidth`, with `img` set to `Stretch=None` and top-left aligned.

### 4. Annotation & Editing (Carried Over and Refined)
Rectangle, ellipse, arrow (style selectable), pen, highlighter (freehand / rectangle), mosaic (block pixelation / Gaussian blur, region / freehand, rectangle / ellipse), text, eraser, watermark (text / image).

### 5. OCR Text Recognition (Carried Over)
Built-in OCR recognizes text in screenshots and stages it for direct editing of the result.

### 6. Pin Window & Color Picker (Carried Over)
The always-on-top "pin window" supports dragging, scrolling content, and a right-click menu; the color picker copies in HEX / RGB / **HSL** formats.

## 3. Other Improvements

- **Camera recording (CameraRecord)**: the binding flow replaces poll-retry with `TaskCompletionSource`; fixed UI lag caused by `CameraRecordViewModel.Refresh()` blocking the main thread.
- **Developer experience**: `ScreenshotWindow` gains a `dev` parameter so debug mode no longer forcibly steals focus.
- **Runtime**: now targeting .NET 10 / Windows App SDK.

## 4. Upgrade Notes
2.0.0 is a major release. On both single-screen and high-DPI (150% / 200%) multi-screen setups, please verify first:
1. The output quality of scrolling capture and screen recording;
2. Screenshot save accuracy and brush coordinate consistency.

------------------------------------------------------------------------------------------------------------------------------

## 1.2.3

* fix copy color error when other application using clipboard
* fix jpeg image cause screenshot color changed

## 1.2.2

* fix mask layer not in correct place in frist capture
* reduce memory consumption
* Increase list loading speed
* adjust window style

## 1.2.1

* fix image position not in correct position when windows scale or dpi not in default settings
* improve image display quality when windows scale or dpi not in default settings

## 1.2.0

* fix systray not remove icon when exit
* fix app cant auto startup when windows startup in win11
* textbox add drag move function in paint broad when edit screenshot

## 1.1.9

* modify fixed screenshot window style

## 1.1.8

* fix exit app may crash
* add fixed on top button to fixed screenshot on screen

## 1.1.7

* fix direction shortcut not work at all
* fix window maximize issue
* improve copy compatibility
* fix pick color box initial position not correct
* add control + s shortcut key to complete screenshot

## 1.1.6

* fix cant auto startup after windows startup
* add Control + Z shortcut key for Undo button

## 1.1.5

* paint bar selection effect is more obvious
* add padding in edit window for easy to resize selection
* fix drag sometimes cause complete screenshot when trigger double click
* fix the box show in screenshot when drawing text then double click to complete screenshot

## 1.1.4 

* fix sometimes selection auto move
* fix sometimes mouse position not correct when drag
* add undo button on paint bar
* add delete screenshot shortcut key

## 1.1.3 

* fix click complete button cause copy color
* add copy image path on toolbar in main window 

## 1.1.2 

* multiple monitors screenshot support, you can screenshot on any of one monitor
* filter out some invisible system windows
* add directx screenshot switch

## 1.1.1 

* add file windows context menu then right button down on file, can edit by other editor from here
* fix resizer move to border may be crash

## 1.1.0 

* fix resizer indicator not fully show when resizer width is too small
* support press key （left up right down) to move the resizer
* textbox support press return key to line break
* support press esc key to close edit window

## 1.0.9 

* screenshot edit menu optimize speed
* 4 boundaries line can resize

## 1.0.8 

* fix hover on button cause crash
* add draw arrow and text on edit screenshot

## 1.0.7
* fix change windows dpi cause drawing not correct
* localize tray menu

## 1.0.6
* init version



      