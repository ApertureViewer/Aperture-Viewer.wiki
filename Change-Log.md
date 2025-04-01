# Aperture Viewer – Change Log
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