# Change Log

All notable changes to **Mantrika Tools**, newest first.

---

## 1.40 - Feature release

2026-12-21

- **Global**:
  - Fixed Sample Broker bugs across multiple REAPER instances.
  - Fixed text rendering issues and occasional crashes on macOS.
- **FX**: Added two new effects: MASS (low-end enhancement) and LAB (creative multi-FX).
- **Sample Broker**: Quick export now automatically shifts past existing items, with the cursor following to the start of the new item.

---

## 1.39 - Feature release

2026-12-15

- **Authorization**: Optimize authorization logic and add a bulk authorization solution for enterprises.
- **DSP**:  Improved DSP compiler optimizations for Windows and Apple Silicon.

---

## 1.38 - Feature release

2026-12-13

- **Global**: 
  - Significantly improved the performance of all underlying DSPs;
  - Optimized FX-related mechanisms and added a dedicated FX management page;
- **Render Queuer**: Added support for triggering a Post-Step script after rendering (see the official documentation for details);
- **FX**:  Added two new CLAP effects: Filter and IR (requires a plugin rescan in REAPER's Preferences after updating).

---

## 1.37 - Feature release

2026-11-29

- **Monitor Analyzer**: 
  - Spectrum Analyzer: Retains peak-hold values per audio segment with smoothed curve rendering.
  - New: Added a Scrolling Meter to track level changes over time.
  - UI: Added an option to position the vertical axis labels on either the left or right side for better readability when docked.
- **Sample Broker**: 
  - Improved waveform rendering to closely match REAPER's native look; added a Monochrome color scheme and adjustable inner shadows.
  - Fixed a bug where OS drag-and-drop failed to initiate when dragging too quickly.
- **Action Automation**:  Added an On/Off toggle to the REAPER startup action configuration.
- **Qi**: 
  - Improved UI and UX for better usability.
  - Applied distinct algorithm presets for Segment mode versus global settings.
- **Pro Scan**: Optimized list rendering performance.
- **MacOS**: Fixed a bug preventing the mouse cursor from updating properly, and resolved pixel alignment/rendering issues in the UI.

---

## 1.36 - Feature release

2026-11-23

- **STN**: 
  - Added a new CLAP effect plugin based on the STN algorithm.
  - Action Required: After updating, you must go to 'REAPER Preferences → LV2/CLAP → Re-scan' to rescan your CLAP paths so the plugin is properly recognized.
- **Render Queue**: 
  - Queue items are now automatically sorted to match the order in Asset.
  - Added an 'Always Switch Watch Folder' toggle (available when Wwise Replace integration is enabled) to automatically sync Queue 1's export directory to Wwise Replace.
  - Designed for users who frequently export multiple versions.
- **Wwise Replace**: Optimized window sizing, made the Watch Folder more prominent, and changed the waveform color to gray.
- **Play Under Mouse**: 
  - Improved performance of the Recommended action when soloing items.
  - Slight lag may still occur in large projects, which is a necessary trade-off to prevent audio pops and crackles in REAPER.
- **Element Split**: Improved the Tonal/Noise mode algorithm for better audio quality.
- **Workflow**: Optimized underlying code for better performance. As this may introduce instability, please send the Console output to the developer if you encounter any issues.

---

## 1.35 - Feature release

2026-11-18

- **Sample Broker**: 
  - On Windows, moved OS drag-and-drop to a background thread to reduce lag and stuttering in large projects.
  - Refined mouse behavior: Double-clicking now acts as `Ctrl + Click` to trigger Smart Selection.
  - Improved the tooltip/prompt text during REAPER rendering to display more detailed information.
  - *Pro-tip*: Hold down the mouse button on the second click of a double-click to directly drag out an audio item.
- **Util video**: Added an action that makes the floating video window translucent and click-through.
- **Pro Scan**: Fixed a bug where "Mirror" could not be found in the Item tab.
- **UI**: Global UI rendering optimizations; large windows (such as Project Manager, Render Queue, and Radial Menu Settings) now remember their sizes.
- **Wwise Replace**: 
  - Major workflow overhaul: Removed SoundBank-related features and added a waveform display. Click anywhere on the waveform or press `Spacebar` to play, and use the `Up/Down` arrow keys to navigate the list.
  - UI refinements with more helpful tooltips and status prompts.
  - Added an optional file format checker with configurable expected sample rate and bit depth in the menu.
  - Improved integration and workflow sync with the Render Queue.
- **Render Queue**: Added a toggle in the menu to display Region IDs.
- **Action**: Numerous minor refinements and quality-of-life improvements across various actions.
- **Update**: Added a "Restart REAPER" button (also available as an action) that saves your projects and restores their tabs after restart. Unsaved projects with content must be saved first.

---

## 1.34 - Maintenance release

2026-11-11

- **Sample Broker**: 
  - Optimized waveform rendering logic for a crisper, sharper display.
  - Added marker cues for "Recent Takes / Recent Recorded Sections" (disabled by default; can be enabled as needed).
- **Under Mouse Action**: Under Mouse - Adaptive - Toggle Mute + Sync FX Bypass, which synchronizes bypassing track/item FX whenever a track or item is muted/unmuted to save CPU resources.
- **Band Swap**: An experimental action that splits audio into 3 frequency bands/layers and recombines them randomly. Use with caution for now.

---

## 1.33 - Maintenance release

2026-11-09

- **Sample Broker**: In REAPER v7.85, an automatic tempo detection feature was introduced when dragging and dropping audio files, which caused Sample Broker's OS drag-and-drop to trigger frequent unwanted pop-ups. This release specifically addresses and resolves this issue.

---

## 1.32 - Feature release

2026-11-09

- **Advance Rename**: Added Chinese auto-suggestions in UCS naming mode.
- **Project Notepad**: Added a notepad feature.
- **Sample Broker**: Updated the export format for WAV filenames to 'MTK_YYMMDD_HHMM-SS'.
- **MacOS**: Fixed an issue where typed characters were not displayed while using an IME (input method).
- **Radial Menu & FX Search**: Supports drag-and-drop insertion of FX into any slot within the TCP and MCP (requires mouse-hit detection); requires REAPER 7.75+.

---

## 1.31 - Feature release

2026-11-05

- **Global**: Fixed an issue where background processes could occasionally linger after exiting REAPER.
- **Element Split**: 
  - Redesigned the UI layout to allow exporting individual sound layers directly from the interface.
  - Added **Frequency Bands** mode, supporting 3 to 5 crossover points for sound splitting.
  - Improved track export behavior: prioritized reusing existing eligible tracks to avoid unnecessary track creation.
- **Project manager**: Refined open actions: disabled Open in the context menu during multi-selection; set the Enter key to behave identically to Shift + Enter.
- **Wwise Copy**:  Replaced various Win32 pop-up dialogs with native REAPER pop-up dialogs.
- **Radial Menu**:  Improved drag-and-drop behavior on Windows: releasing the mouse inside the window will no longer automatically hide it.
- **Monitor Analyzer**: Improved audio capture behavior: the spectrum analyzer now correctly displays incoming audio when playing synthesizers.

---

## 1.30 - Feature release

2026-11-01

- **Global**: Overall UI enhancements, including more fitting icons, adjusted layouts, and updated drag-and-drop tooltips.
- **Render Queue**: 
  - Remembers current selections within the queue, allowing you to export by selection even after reopening the project.
  - When selections exist, the **Render** button will only render the selected items.
- **DimMonitor Action**: Adapted for newer REAPER versions while maintaining the same workflow.
- **Mirror&Region**:  Fixed an issue where the system failed to recalculate when a track was muted manually or through an Action.   
-  Numerous detail improvements and bug fixes across **PM**, **Rename**, **ProScan**, **Radial Menu**, and more.

---

## 1.24 - Maintenance release

2026-10-27

- **Advance Rename**: 
  - Fixed UI misalignment issues.
  - In Region mode, click and drag to quickly select/check items.
- **Project Manager**: Fixed incorrect arrow key navigation for virtual files.
- **Render Queue**: Restores the user's Region selection set after Region rendering.
- Various UI and polish improvements.

---

## 1.23 - Feature release

2026-10-25

- **Advance Rename**: 
  - Optimized UI layout.
  - Fixed crash issues and improved result feedback clarity.
- **Pro Scan**: Refined layout details, fixed an issue where the F2 rename shortcut did not work on macOS.
- **Render Queue**: Adjusted the Region rendering strategy, fixed an issue where exporting by region failed when "Entire project" was checked.
- **ItemHub**: Added **Batch Set** to apply absolute values to item parameters, ideal for setting identical parameter values across multiple items.

---

## 1.22 - Maintenance release

2026-10-21

- **Advance Rename**: 
  - List now refreshes immediately after applying changes in Region mode;
  - Added an ID column to the list;
- **Pro Scan**: Added red highlight for offline items.
- **Global**: Updated underlying libraries and resolved various minor issues.

---

## 1.21 - Maintenance release

2026-10-12

- **FX Search**: Added a Spotlight mode, pinned to the top-center of the main REAPER UI.
- **Pro Scan**: Selected items in the Item tab can now be dragged directly into the project (duplicates the item).
- **Ling**: Fixed a dangling pointer issue.
- **Radial Menu**: Fixed an issue where the "not-allowed" cursor was still displayed within its own window.
- **HunDun**: Optimized the inference model and associated C++ logic.

---

## 1.20 - Feature release

2026-10-08

- **Video Sense**: 
  - New feature: Detects shot transitions/scene cuts in selected video items using a local lightweight inference model and automatically marks them.
  - Supports three marker formats: Take Marker, Project Marker, and Project Region.
  - More capabilities coming in future updates.
- **Project Manager**: 
  - Added an Image Preview mode, allowing customizable project preview images.
  - Added arrow key navigation support; press **Enter** to open a project, and **Shift + Enter** to open in the Project tab.
  - Fixed an issue where previews in Scan mode could not span across pages.

---

## 1.15 - Feature release

2026-09-22

- **Ling Sampler**: 
  - Migrated from a hybrid architecture to a standalone CLAP plugin, now compatible with any DAW (REAPER is still strongly recommended).
  - Refactored the action to create a new track and insert the FX.
  - Added an HPSS-based (Harmonic-Percussive Source Separation) effect to the BUS.
- **Element Split**: Added five actions corresponding directly to the algorithms in the UI, running with default parameters.

---

## 1.14 - Feature release

2026-09-20

- **Spectral Forge**: 
  - The Mosaic algorithm now supports one-to-many processing; source and target items must now be manually locked.
  - Adjusted UI layout.
- **Version Update**: Added - a version update pop-up notification. The frequency can be configured in Preferences; the pop-up displays for 12 seconds before closing automatically.
- **Layer Draft**: Added - new experimental feature: Layer Draft, allowing you to combine selected assets into sound effects with a single click.

---

## 1.13 - Bug fix release

2026-09-18

- **SDK**: Updated to the latest REAPER SDK.
- **Project Manager**: Fixed data display issue in virtual folders.
- **UI**: Minor text adjustments.

---

## 1.12 - Feature release

2026-09-16

- **Render Queue**: Added - auto opening the destination directory in the system file manager upon render completion.
- **ProScan**: 
  - Added - a Local tab to display audio files from the current project's local media folder.
  - Supports audio preview and drag-and-drop into the project or external software.
- **Sample Broker**: 
  - Added - multi-selection support by holding Shift with batch drag-and-drop export (Ctrl + Shift for multiple smart selections).
  - Added - action: 'Insert Current Segment to Selected Track' to insert the recent recording take into the project with one click.
- **Project Manager**: Remembers selected items in the left panel and automatically navigates to them upon reopening; fixed several UI bugs.
- **Version Update**: Improved changelog formatting and layout (visible on the next update or upon reopening the window).

---

## 1.11

2026-09-11

- **Monitor Analyzer**: Fixed an issue where the default window size was too small, ensuring the top-left triangle button is always visible.
- **macOS**: Fixed bugs where window size memory failed for certain windows and pressing the `Esc` key did not hide the window.
- **Extension Menu**: Renamed the original "Loudness" category to "Analyzer" to better organize and consolidate various analytical tools.
- **Analyzer**: 
  - Added a new action that uses local AI to convert audio to MIDI, powered by Spotify's open-source model.
  - Menu path updated to: `Extension` -> `Mantrika Tools` -> `Analyzer`-> `Util: audio to MIDI for selected items (Basic Pitch)`.

---

## 1.10

2026-09-07

- **Loudness Meter**: Officially deprecated and upgraded to Monitor Analyzer.
- **Monitor Analyzer**: 
  - Now supports docking. 
  - Added a spectrum analyzer, accessible via the right-click context menu.
  - Menu path updated to: `Extension` -> `Mantrika Tools` -> `Monitor analyzer`.

---

## 1.09

2026-09-02

- **Render Queue**: Added a one-click action to render all currently configured project tabs without launching the UI.
- **Menu**: Adjusted and refined context menus and the Extension menu.
- **Mirror**: Optimized group behavior logic. Grouping is now only triggered when folder collapse mode is set to "Hidden" and enabled in the UI (must be activated once in Preferences).
- **Mirror**: Fixed a bug where the auto-cleanup for orphaned mirrors on non-folder tracks responded too slowly.

---

## 1.08

2026-08-31

- **Render Queue**: Switched the video parameter adjustment UI to a text input box mode to accommodate more diverse resolution settings.
- **Project Manager**: Restricted drag-and-drop operations to the left mouse button only; refined dialog box copy.
- **Segment Switch**: Fixed audio noise/artifact spill issues when playrate is not equal to 1; optimized performance for items sharing the same source.

---

## 1.07

2026-08-28

- **Render Queue**: Added two 9:16 vertical video export options.
- **Render Queue**: Improved List visual styling when Queue Bar is disabled, and added prompt text for empty Regions in Matrix mode.

---

## 1.06

2026-08-16

- **ProScan**: Added support for jumping to Regions and Markers.
- **ProScan**: Added support for renaming all items in the list (Shortcut: F2).
- **Subproject**: Added two new actions: delete and rename subprojects (available in the Extension menu).
- **HunDun**: Updated model.

---

## 1.05

2026-08-09

- **AI Runtime**: Added self-developed local inference model "hundun-seg.onnx", supporting various Audio Segment-related features within the plugin.
- **Segment Switch**: Added local inference engine support, allowing switching between DSP and ML engines in Preferences.
- **Preference**: Added AI Runtime page to configure and manage AI-related resources.
- **Adaptive Region**: Fixed a bug where the Mute state of a Child Folder would not trigger Region recalculation.
- **Radial Menu**: Fixed text box bugs, increased the sector limit to 12, and removed language restrictions during configuration.

---

## 1.04

*2026-08-01*

- **Render Queue**: Fixed an issue where the output path was displayed incorrectly in the UI after applying an item override.
- **macOS**: Fixed the global scroll wheel speed to keep it consistent with native system behavior.

---

## 1.03

*2026-07-30*

- **Render Queue**: Changed Stem rendering mode to use fast parallel rendering (*via master, fast*).
- **Render Queue**: Fixed a bug with the Task counter in Stem mode.
- **Render Queue**: Changed the default setting for FFmpeg HW video rendering to H.264 to ensure compatibility.
- **Mirror**: Fixed an API bug in the Adoptable Region workflow.
- **Create Folder Action**: Fixed a folder hierarchy bug occurring with multi-level nesting.

---

## 1.02

*2026-07-19*

- **Render Queue**: Added support for region-based stem rendering.
- **Render Queue**: Added FFmpeg GPU-accelerated video rendering.
- **Radial Menu**: The menu itself can now act as an executable item.
- **Solo Action**: Modified parameters to retain track Send information.
- **macOS**: Fixed mouse cursor offset issues.

---

## 1.01

*2026-07-05*

- **Project Manager**: Virtual Folder custom content can be reordered via Ctrl+drag. Newly added content is pinned to the top by default to start ordering.
- **Sample Broker**: Added a stereo waveform option.
- **ProScan**: Clicking an Item or Track now automatically centers the Arrange view.
- **Wwise Replace**: Added an **Auto-Hide Window** checkbox.
- **Create Folder Action**: Fixed an exception that occurred when Mirror was disabled.
- **macOS**: Comprehensive optimization.

---

## 1.00

*2026-07-03*

- Initial public release, served from our own distribution server.
