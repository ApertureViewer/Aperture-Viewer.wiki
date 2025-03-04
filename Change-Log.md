## Aperture Viewer v0.9 (Pre-Release) - Changelog - Phototools Floater Release - TESTBED VIEWER

**Please remember: Aperture Viewer v0.9 is a *testbed release* and may contain bugs. It is not intended for general use.**

This changelog summarizes the key changes and new features introduced in Aperture Viewer v0.9, focusing on the **Phototools Floater Release**.

**Headline New Features - Visual Control Enhancements:**

*   **Dynamic SSAO Sample Count Control:**
    *   Introduces a new "SSAO Samples" slider in the Phototools "Shadows" tab.
    *   Allows users to dynamically adjust the Screen Space Ambient Occlusion (SSAO) sample count in real-time.
    *   Provides control over SSAO quality and performance balance, offering new levels of visual refinement.

*   **Real-time Animation Speed Control:**
    *   Adds an "Animation Speed" slider and spinner to the Phototools "General" tab.
    *   Enables users to manipulate the playback speed of all animations in the viewer in real-time.
    *   Offers new creative possibilities for animation timing and visual effects.

*   **Fullbright Enable/Disable Toggle:**
    *   Introduces a global "Enable Fullbright Textures" toggle in the Phototools floater (Graphics -> Rendering tab).
    *   Allows users to globally disable fullbright rendering for non-avatar objects.
    *   Provides visual control and potential performance benefits in scenes with fullbright textures.

**Phototools Floater - Redesign and Expansion (Phototools 2.0 UI Foundation):**

*   **Substantial UI Overhaul:** Redesigned and reorganized the Phototools floater for improved usability and workflow.
*   **Restructured Tabs:** Relabeled and restructured tabs for logical grouping of settings:
    *   **Gen (General):** General rendering settings, including Animation Speed.
    *   **Env (Environment):** Environment presets, reflection settings, and related controls.
    *   **Shdw (Shadows):** Shadow and lighting controls, including SSAO Samples.
    *   **VFX (Visual Effects):** Depth of Field, Glow (note: non-functional), and HDR Tone Mapping.
    *   **AA (Anti-aliasing):** Anti-aliasing, texture quality, and related settings.
*   **Enhanced Environment Tab:** Reorganized presets and added a new "Reflection Settings" panel with advanced reflection controls.
*   **Expanded Shadows Tab:** Added "Point Lighting" control and "Local Lights" slider for shadow and lighting adjustments.
*   **VFX Tab Expansion:** Integrated "HDR Tone Mapping Settings" panel for tone mapping control.
*   **General Tab Additions:** Included new "Sharpening" and "Exposure" sliders/spinners for post-processing adjustments.
*   **Anti-aliasing Panel Updates:** Updated "Anti-aliasing" panel with more control over antialiasing types, quality, and texture/avatar display settings.
*   **New Fixed Environment Floater:** Introduced a new "Fixed Environment" floater (accessible via Debug Settings) for advanced environment manipulation.

**Bug Fixes and Hotfixes:**

*   **Shadow Resolution Scale Fix:** Corrected an issue where shadows were not updating correctly when changing the "RenderShadowResolutionScale" setting in-session.
*   **Phototools Floater Tab Sizing Hotfix:** Adjusted container tab height and width in the Phototools floater XML to prevent UI layout issues at different UI scaling ratios.
*   **YouTube Login Video Mute Hotfix:** Muted the embedded YouTube video on the viewer login screen to prevent unexpected audio playback.
*   **Non-Persistent SSAO Sample Count Hotfix:** Ensured the "SSAO Sample Count" setting is non-persistent to prevent potential performance issues on viewer startup.
*   **Reflection Distance Slider Hotfix:** Corrected the minimum value of the "Reflection Distance" slider to prevent reflection artifacts.
*   **Typo Fix:** Corrected a typo in the "Reflection Distance" tooltip.
*   **UI Improvements and Bug Fixes:** Addressed various UI layout issues, labeling inconsistencies, and minor bugs in Phototools and Fixed Environment floaters.

**Documentation Updates:**

*   **"How-To Guides" Wiki Page:** Added a new "How-To Guides" wiki page to provide educational resources on virtual photography and videography.
*   **README.md Update:** Updated the main README.md file to introduce Aperture Viewer and clarify its purpose and testbed nature.
*   **Windows Build Documentation Fix:** Updated Windows build documentation to address FMOD build issues related to CRLF line endings in build scripts.

**Rebranding (Initial Stage):**

*   **First Stage of Rebranding:** Implemented the initial stage of rebranding from "Firestorm" to "Aperture Viewer," including:
    *   Application icon replacement.
    *   Updates to project information and documentation.
    *   Partial UI text rebranding.
    *   Integration of a new Aperture Viewer login screen logo.
    *   Installer updates for rebranded elements.

**Important Notes:**

*   **Testbed Release:** Aperture Viewer v0.9 is a testbed release and may be unstable.
*   **Incomplete Rebranding:** Rebranding is ongoing and not yet fully complete.
*   **Known Issues:**  Refer to the release notes for a list of known issues and limitations.

**Feedback Welcome:**  Please provide feedback on Aperture Viewer v0.9, especially regarding the new Phototools Floater features and any issues you encounter. Report bugs and suggestions at: [https://github.com/williamweaver/Aperture-Viewer/issues](https://github.com/williamweaver/Aperture-Viewer/issues)

---