# Aperture Viewer – Change Log

## Version 1.0.0 – The Vision Realized: Groundbreaking Visual Tools

**Release Date:** 2025-05-04

This release marks the first major milestone for Aperture Viewer, fulfilling the project's core vision of providing unparalleled real-time visual control for Second Life creators **and unlocking new potential for Second Life as a creative platform.** It incorporates a massive number of foundational features and improvements developed since the v0.10.0 hotfix release, establishing a new benchmark for in-world visual artistry.

---

### New Features

*   **Vastly Improved Starfield Rendering: A Galaxy Reborn!**
    *   Replaces the **nearly 20-year-old** legacy star system with a sophisticated procedural generator, representing a significant leap in visual fidelity and the first major piece of our environmental rendering overhaul.
    *   Features realistic density (hundreds of thousands of stars, Primary/Dust layers, Milky Way simulation), scientifically-informed **Black Body coloration**, and luminosity distribution.
    *   Includes dynamic atmospheric **twinkling/scintillation** (with color variation, scaled by airmass/intensity) and horizon **extinction** (dimming/reddening).
    *   Utilizes resolution-adaptive star sizing for consistent appearance across different resolutions and FOVs.
    *   *\*Note:* This is a complete rewrite with robust C++/GLSL foundations featuring numerous meticulously designed internal tunables, hinting at the ongoing evolution of Aperture's environmental rendering capabilities. (Commit: `c17a470c5d`)

*   **New Star Wars Themed Skins**
    *   Adds four brand-new UI themes to celebrate May the 4th: Vader, Yoda, X-wing, and Obiwan. Selectable via Preferences > Skins. (Commit: `41ab707cde`)

*   **All-New Aperture Phototools Suite (APS)**
    *   Completely rebuilt central command center (Ctrl+Shift+P) integrating numerous powerful tools into one streamlined interface. Key integrated components include:
        *   Revolutionary Real-Time Post-Processing Pipeline (See below)
        *   Integrated Environment (Windlight) Editor (See below)
        *   Enhanced Avatar Controls (See below)
        *   Direct UI Scaling Control (See below)
        *   Integrated Viewer Camera Controls (See below)
        *   Graphics Preset Management (Integration point for systems below)
        *   Centralized Quick Toggles (Shadows, SSAO, Reflections, LODs, etc.)
    *   (Foundation Commit: `6597c665d6`)

*   **Revolutionary Real-Time Post-Processing Pipeline**
    *   **Groundbreaking:** For the first time in Second Life, achieve **professional-grade image mastering *live* within the viewer** via the 'Post' tab in APS.
    *   Provides unprecedented, granular control, fundamentally changing the creative workflow and reducing reliance on external editing.
    *   Offers power rivaling industry-standard tools like **Adobe Camera Raw and Lightroom**, directly embedded into the rendering pipeline. Includes:
        *   *Photographic Tone Mapping:* Independent sliders for Exposure, Contrast, Highlights, Shadows, Whites, and Blacks, plus a nuanced Crush Blacks control with fade-out.
        *   *Complete Color Grading Suite:* Temperature & Tint, perceptually-aware Vibrance, Saturation (with customizable Luminance Weights), and a powerful **3-Way Color Balance** tool (Shadows/Midtones/Highlights) with optional Luminance Preservation.
        *   *Cinematic & Creative Effects:* Adjustable, high-quality **Film Grain** (Amount, Size, Roughness) and realistic **Chromatic Aberration** (R/C, G/M, B/Y shifts with Softness control).
    *   *\*Note:* Represents a deeply tuned and robust shader implementation with intentionally exposed tunables hinting at future development.
    *   (Foundation: `a44d886b06`, Settings: `b58d175c9e`, Preset Inclusion: `118011fc7e`, UI Integration: `6597c665d6`)

*   **Integrated Environment Editing (Windlights!)**
    *   Directly edit **all Atmosphere, Cloud, Sun/Moon, and Water parameters** in real-time within the Phototools 'Evn' tab (requires editable local environments).
    *   Includes Sky/Water preset browser with an option to **hide non-user presets** (`APPhototoolsShowOnlyMySettings`) to reduce clutter.
    *   (Part of APS implementation: `6597c665d6`, Related Settings: `b58d175c9e`)

*   **Enhanced Avatar Controls (in APS)**
    *   Provides direct controls for **Avatar Hover Height** and **Fluid Global Animation Speed**.
    *   Manages complexity, rendering options (HUDs, particles, lights), physics LOD, and includes a force rebake button via the 'Ava' tab.
    *   (Part of APS implementation: `6597c665d6`, Related Settings: `b58d175c9e`)

*   **Direct UI Scaling (in APS)**
    *   Adjust the **entire viewer interface scale** dynamically using a slider/spinner in the Phototools 'Gen' tab.
    *   (Implementation: `6597c665d6`, Limit Adjustments: `c61522ad87`)

*   **Integrated Viewer Camera Controls (in APS)**
    *   Standard viewer camera controls (Orbit, Pan, Zoom, Roll) are now built into the Phototools 'Cam' tab.
    *   (Part of APS implementation: `6597c665d6`)

*   **Performance-Tuned Graphics Levels: Rethinking Quality Settings**
    *   Introduces 9 distinct graphics levels named for the key visual features they progressively enable, replacing vague 'Low'/'Ultra' labels.
    *   Based on a **completely custom `featuretable_aperture.txt`** and exhaustive research (~200+ settings) aimed at solving post-PBR performance issues.
    *   Provides carefully tuned, **balanced starting points** designed to let users experience features without crippling performance by default (confirmed by beta tester feedback reporting noticeable gains).
    *   Full fine-tuning control remains available in the APS.
    *   (Implementation: `d7235ef41c`, Feature Table Build Inclusion: `0a6ab683f1`, `b72d982426`)

*   **Comprehensive Custom Preset System: Create & Share Your "Look"!**
    *   Save/Load Graphics Preset feature now captures *all* relevant graphics settings (`graphic_preset_controls.xml`), including the **entire state of the revolutionary Post-Processing suite**.
    *   Enables creation of complete visual styles or "filters", similar to presets in **Lightroom, ACR, or VSCO**, for the first time in SL.
    *   Allows instant recall of signature looks and opens potential for future sharing. Managed via Phototools 'Gen' tab or Preferences.
    *   (Preset Controls Update: `118011fc7e`, UI Integration: `6597c665d6`)

*   **Robust Camera Preset & Control System**
    *   Save and recall complex camera setups instantly via the Phototools 'Cam' tab.
    *   Includes **12 Standard Camera Preset Slots** (saving Position, Focus Point/Object ID, Roll Angle).
    *   Includes **12 Flycam Camera Preset Slots** (saving Position, Orientation [Quaternion], Roll Angle).
    *   Saved Position values use **global coordinates** for accurate recall across sim visits.
    *   All 24 slots saved per-account.
    *   (Implementation: `6597c665d6`, Settings: `ff92de471e`, Roll Angle Methods: `f90293294e`, Flycam Roll Fix/Check: `44920d3ffe`)

*   **Poser and Teleport History Buttons Added to Main Toolbar**
    *   Provides convenient one-click access. (Commit: `edee978a66`)

---

### Enhancements

*   **Increased Rendering Limits**
    *   Reflection Probe resolution limit increased to **2048px**. (Commit: `78858a1b93`)
    *   Camera Field of View (FOV) limits expanded to **0.1° – 179.9°**. (Commit: `326595426c`)
    *   Maximum Glow/Bloom buffer resolution increased for higher quality effects. (Implicit in `a44d886b06`)
*   **Improved Default User Experience (Firestorm Familiarity)**
    *   Temporarily reverted group notice location to top-right, matching Firestorm default, for easier transition. (Commit: `6bba885944`)
    *   Restored default visibility of the Nearby Chat bar, matching common expectations. (Commit: `5c1637eaa5`)
    *   Enabled Streaming Music (`AudioStreamingMedia`) by default for a better out-of-the-box audio experience. (Commit: `4d700b48e3`)
*   **UI & Theme Refinements**
    *   Set "Phantom" as the default Aperture theme based on user poll results. (Commit: `ac7a49c575`)
    *   Updated the Aperture Phototools floater title to "Aperture Phototools Suite". (Commit: `a12f5a7f91`)
    *   Improved tab tooltip handling in `LLTabContainer` to use panel's tooltip if available, and reduced tab padding. (Commit: `b265664855`)
    *   Updated and simplified the progress view UI (login/teleport screens), removed MOTD section, updated logos/text. (Commit: `118f958c46`)
*   **Settings System**
    *   Defined numerous new settings (`AP*`) for PostFX, Color Balance, SSAO Sample Count, Camera Presets, and other Aperture features in `settings.xml` and `settings_per_account.xml`. (Commits: `b58d175c9e`, `ff92de471e`)

---

### Fixes

*   **Flycam Preset Roll Implementation:** Added saving and loading of camera Roll angle for Flycam presets and implemented safety checks to prevent saving presets in the wrong camera mode. (Commit: `44920d3ffe`) *\*Note: A known issue exists with roll accuracy, see below.*
*   **Phantom Theme Progress Bar:** Corrected reversed fill/track textures for the progress bar in the Phantom theme. (Commit: `ac7a49c575`)
*   **Default PBR Sunrise Environment Preset UUID:** Corrected the hardcoded UUID constant to ensure the correct default preset loads. (Commit: `3b7f897bb7`)
*   **Privacy Policy Text Encoding:** Replaced problematic multi-byte characters with standard hyphens to ensure correct display in the NSIS installer. (Commit: `e00f2eefb6`)
*   **Sign Up URL:** Updated the "Sign Up" link on the login panel to point to the official `join.secondlife.com` URL. (Commit: `d5811edf37`)
*   **Progress Message Call:** Commented out redundant call to set progress message text after UI element removal. (Commit: `c61522ad87`)

---

### Upstream Sync (Firestorm)

*   Synced with the Firestorm Viewer codebase up to commit `9c4d81681a`, incorporating numerous features, enhancements, and fixes from upstream.
*   **Key improvements inherited from upstream include:**
    *   **Audio:** Updated FMOD Studio library to v2.03.07. (Commits `b140b9451d`, `096e32ff03`)
    *   **Rendering/Visuals:** Fixed issues with compressed sculpted textures (relevant for mega prims). (Commit `237733dbb4`)
    *   **Tools:** Fixed the Poser tool not working correctly on attached Animesh objects. (Commit `1cca5e08a2`)
    *   **UI/UX:** Fixed multiple issues with SLURL (location link) detection and handling. (Commits `c513ebb777`, `4118057128`, `2f973f604b`)
    *   **UI/UX:** Added an option to make timestamps in snapshot filenames optional. (Commit `9259979cc6`)
    *   **Input:** Fixed issues related to clicking while in mouselook view. (Commit `5ed95013e4` derived)
    *   **Preferences:** Fixed search highlight color behavior. (Commits `1270950f2e`, `b3fc6c4214`, `b4a136becd`)
    *   **Translations:** Included updates for Japanese, French, German, Chinese, and Polish languages. (Numerous commits)
    *   **Stability/Fixes:** Addressed issues with calling card creation on login (experimental), Flickr links, feature notifications, joint initialization, and potential deadlocks. (Numerous commits)

*\*Note: This is a summary; the upstream merges include hundreds of individual changes. Refer to the Firestorm changelogs for full details of the merged code.*

---

### Known Issues

*   **Performance:** The advanced Post-Processing effects and higher settings available in Aperture (e.g., high Graphics Preset levels, 2048px Reflection Probes, Mirrors) can be demanding on system resources, particularly the GPU. Users should monitor performance when enabling these features.
*   **VRAM Usage:** Enabling high-resolution textures, reflection probes, or viewing complex scenes will increase Video RAM consumption.
*   **Flycam Preset Roll Accuracy:** There is a known issue where saving/loading Flycam presets can result in slight inaccuracies in the restored roll angle, potentially more pronounced near 90 degrees. Further investigation is needed.

---

### Technical / Build System

*   Updated viewer version number internally to 0.21.0 for development milestones (superseded by 1.0.0 for final release). (Commit: `7d10e3f019`)
*   Updated Windows build instructions (`building_windows.md`) for Aperture Viewer specifics. (Commit: `e1e8af7769`)
*   Included the custom `featuretable_aperture.txt` in CMake build and Windows package manifest. (Commits: `0a6ab683f1`, `b72d982426`)
*   Renamed Aperture skin directory to lowercase (`skins/aperture`) for Linux case-sensitivity compatibility. (Commit: `6b4d941ba6`)
*   Standardized Aperture branding in build artifact filenames (PDBs, Linux packages). (Commit: `e7c103cb7c`)

---

_Note: This changelog primarily reflects major and user-visible changes. For a complete list of all code-level modifications, refer to the project's commit history or the diff link provided in the GitHub Release notes._


## Version 0.10.0 – Upstream Merge & Hotfix Release

This release incorporates critical fixes developed for Aperture Viewer alongside a significant number of updates merged from the upstream Firestorm Viewer and Second Life Viewer codebases.

---

### Fixed

*   **(Critical)** Applied a **temporary workaround** for a severe performance bug causing potential FPS halving on viewer startup, particularly exacerbated when loading the texture cache.
    *   *\*Note:* This workaround forces VSync and the FPS Limiter ON by default at startup and prevents these settings and the `LocalCacheVersion` from persisting between sessions. This effectively prevents the bug trigger conditions but removes user control over startup state persistence and forces cache rebuilds until a proper fix is developed. (Commit `6db8ae0a`)
*   Fixed missing UI callback registrations in Aperture Phototools that were causing harmless warnings in the log. (Part of `dc5ee948`)
*   Corrected a typographical error in the "Welcome" startup message shown during viewer loading. (`0b230d86`)
*   Resolved internal merge conflicts within the rendering pipeline code (`pipeline.cpp`) for improved stability. (`2dba80a8`)

---

### Changed

*   **Performance:** Disabled the "Quick Stats" panel within the Aperture Phototools floater (`floater_ap_phototools.xml`) to improve performance and responsiveness when the floater is open. (Part of `dc5ee948`)
*   **Installer:** Disabled legacy AVX2-specific CPU checks within the Windows NSIS installer script (`installer_template.nsi`) for simplification, as AVX2-specific builds are not distributed. (`7163160f`)

---

### Upstream Integration (Highlights from Firestorm & Second Life)

*   Merged numerous updates, features, and fixes from the upstream Firestorm Viewer codebase (incorporating changes up to commit `94574fe0`).
*   Integrated changes from the official Second Life Viewer `release/2025.03` branch.
*   **Key improvements inherited from upstream include:**
    *   Numerous crash fixes addressing various stability issues reported in Firestorm/Second Life.
    *   Significant improvements and fixes related to PBR and GLTF material handling, rendering, and editing panels.
    *   Various fixes and enhancements specifically for OpenSimulator compatibility (e.g., hop URLs, Z coordinates, timezones, tracker beacons).
    *   Updates to the KDU image decoding library (to version 8.5).
    *   Fixes for texture handling, resolution scaling, and memory management (e.g., `FIRE-35361`, `FIRE-35393`).
    *   UI fixes and improvements (e.g., panel sizing, AA settings display, texture panel interactions).
    *   Enhancements and fixes for the Poser tool.
    *   Updated German and Polish translations.
    *   Internal code improvements related to floating-point calculations and NaN handling.
    *   Fixes for URL handling and hyperlinking in chat.

*\*Note: This is a summary; the upstream merges include hundreds of individual changes. Refer to the Firestorm/Second Life changelogs for full details of the merged code.*

---

### UI and Themes

*   *No significant Aperture-specific UI/Theme changes in this cycle beyond the Phototools panel removal mentioned under 'Changed'. Upstream merges may contain UI adjustments.*

---

### Privacy

*   *No Aperture-specific changes impacting privacy settings in this cycle. Previous privacy enhancements remain.*

---

### Build and Packaging

*   Version updated to `0.10.0` to reflect the integration of substantial upstream changes alongside Aperture-specific fixes.

## Version 0.9.965 – First Public Beta (Pre-Release)

### Added

- Introduced the Aperture Phototools Suite (APS), a fully integrated visual control floater for lighting, camera, environment, shadows, glow, and avatar visibility.
- Added real-time SSAO sample control allowing up to 128x ambient occlusion detail.
- Added Global Animation Speed control for time-lapse or slow-motion playback.
- Implemented Luminance Weights sliders for customizable grayscale rendering and B&W tone shaping.
- Added Global Fullbright toggle to override fullbright surfaces for consistent scene lighting.
- Added real-time Viewer Saturation control for global color grading.
- Added a new 'No Light' environment preset with a fully black sky for compositing and silhouette work.

### Changed

- Replaced inaccurate 'LEGACY' build tag with 'AVX' to correctly reflect hardware support.
- Removed fsdata and external MOTD page requests from viewer startup sequence.
- Raised default network bandwidth setting to 100 Mbps and internal cap to 1 Gbps.
- Rebranded viewer splash screen, installer, and channel identifiers from Firestorm to Aperture.

### Fixed

- Resolved cloud map rendering errors triggered by custom presets in APS.
- Eliminated shadow flickering during lighting and sky transitions by safely reinitializing render targets.
- Corrected malformed or duplicate widget definitions in floater_ap_phototools.xml.
- Improved text visibility for worn items in the Umbra theme inventory display.
- Updated `TextField_Search_Highlight.png` in Umbra theme for improved contrast in focus states.

### UI and Themes

- Introduced four professional dark UI themes: Umbra, Nocturn, Phantom, and Dusk.
- Revised layout of the APS floater with consistent tab widths, cleaner widget spacing, and modernized grouping.
- Updated APS button layout and interaction margins for more predictable and efficient navigation.

### Privacy

- Disabled LookAt and selection beacon transmissions to protect user targeting privacy.
- Disabled all remote analytics, metrics, or beaconing from Firestorm fsdata infrastructure.
- Enabled local logging for chat by default with no outbound transmissions.

### Build and Packaging

- Modified viewer_manifest.py to include all theme-local `widgets/*.xml` files in build artifacts.
- Ensured new UI assets under skins/Aperture are packaged and deployed correctly.
- Set version to 0.9.965 to distinguish this first public release while leaving space for additional 0.9.x updates.

_Note: This changelog reflects most major and user-visible changes only. For a complete list of all code-level modifications, refer to the project's [commit history](https://github.com/ApertureViewer/Aperture-Viewer/commits/main)._