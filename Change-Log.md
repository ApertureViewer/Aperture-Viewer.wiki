# Aperture Viewer – Change Log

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