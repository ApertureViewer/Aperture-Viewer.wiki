<p align="left">
  <img align="left" width="150" height="150" src="https://github.com/williamweaver/Aperture-Viewer/blob/dev/doc/Aperture_256.png" alt="Aperture Viewer - Advanced Photography and Videomaking Viewer">
</p>

# Aperture Viewer: Nothing Is Not Possible

**Version 1.0.0 | Pushing Visual Boundaries in Second Life & OpenSim**

Aperture Viewer is an advanced, open-source viewer designed for anyone seeking the highest level of visual fidelity, performance, and artistic control in Second Life and OpenSim. Meticulously crafted by William Weaver with tools prized by virtual photographers and videomakers, its enhancements benefit all users who appreciate stunning graphics and streamlined creative workflows. Built upon the robust Firestorm codebase but offering a distinct, refined experience focused on visual excellence, Aperture 1.0.0 delivers the foundational feature set envisioned for the viewer. By integrating **a revolutionary, unified Phototools system featuring deep environment editing and a groundbreaking real-time Post-Processing pipeline**, **a completely rewritten procedural Starfield**, performance-tuned graphics presets, and numerous creator-focused enhancements, Aperture Viewer provides a powerful platform to elevate your virtual world experience, embodying the ethos that **nothing is not possible**.

See the visual quality Aperture Viewer delivers by exploring the creative work of its developer, William Weaver's [YouTube Channel](https://www.youtube.com/@colorscompletely/featured) and photobooks:

[![none of this is real - photobook - Click to Open PDF](https://github.com/ApertureViewer/Aperture-Viewer/blob/dev/doc/none_of_this_is_real_cover.png)](https://github.com/ApertureViewer/Aperture-Viewer/raw/dev/doc/none_of_this_is_real_Optimized.pdf)

[![we all have this madness - photobook - Click to Open PDF](https://github.com/ApertureViewer/Aperture-Viewer/blob/dev/doc/we_all_have_this_madness_cover.png)](https://github.com/ApertureViewer/Aperture-Viewer/raw/dev/doc/we_all_have_this_madness.pdf)

<br/>

> [!IMPORTANT]
> **Disclaimer:** Aperture Viewer is an independent project and is not supported by Linden Lab or the Firestorm Viewer Project. While built on open-source code, it offers a unique feature set and development direction. Users should ensure their system meets requirements (Windows 64-bit with AVX) and understand that features may differ from other viewers.
>*   **Open Source Foundation:** Derived from the official [Second Life](https://github.com/secondlife/viewer) client via the Firestorm Viewer codebase. Aperture Viewer continues this open-source tradition.
>*   **Hardware Considerations:** Advanced visual features, especially the Post-Processing pipeline and higher Graphics Preset levels, may require capable computer hardware for optimal performance.

---

## Aperture Viewer 1.0.0: Key Features & Enhancements

Aperture Viewer is engineered to provide sophisticated tools and unparalleled control. Version 1.0.0 introduces a suite of groundbreaking features:

*   **All-New Aperture Phototools Suite (APS) `(Exclusive)`:** The heart of Aperture 1.0.0 (Ctrl+Shift+P). This completely rebuilt, unified floater provides unparalleled real-time control over your virtual world visuals via intuitive tabs, integrating many core features:
    *   **Integrated Environment Editing (Evn Tab):** Full Sky/Water preset management, quick Windlight adjustments, and detailed, real-time editing of Atmosphere, Cloud, Sun/Moon, and Water parameters (replaces separate Environment Editor). Optionally hide non-user presets.
    *   **Revolutionary Post-Processing Pipeline (Post Tab):** (See details below) Access groundbreaking real-time image mastering tools.
    *   **Lighting & Shadows (Shd Tab):** Fine-tune shadows (resolution, clarity, blur, bias) and Screen Space Ambient Occlusion (SSAO), including **real-time SSAO Sample Count control**.
    *   **Reflections (Refl Tab):** Manage Reflection Probes (up to **2048px resolution**), Screen Space Reflections (SSR), and Mirrors.
    *   **Lens Effects (Lens Tab):** Control Depth of Field (DoF), Glow/Bloom, and **Chromatic Aberration**.
    *   **Enhanced Avatar Controls (Ava Tab):** Manage avatar rendering, complexity, physics LOD, attached lights/particles, **Hover Height**, and **Fluid Global Animation Speed**. Includes a 'Force Rebake' button.
    *   **Graphics Management (Gen Tab):** Select performance-tuned **Graphics Levels**, Save/Load/Delete **Custom Graphics Presets** (see below), control Draw Distance, LOD factors, Fullbright, Aniso, Occlusion, and dynamically scale the entire **User Interface (UI Scale)**.
    *   **Camera Controls & Presets (Cam Tab):** Integrated standard viewer camera controls (Orbit/Pan/Zoom/Roll), standard views, 3D Mouse/Joystick settings, and the new **Camera Preset System** (see below).

*   **Groundbreaking Post-Processing Pipeline `(Exclusive)`:** Integrated within APS ('Post' tab), achieve **professional-grade image mastering *live* within the viewer**, rivaling tools like Adobe Camera Raw/Lightroom. Say goodbye to constant external editing!
    *   **Photographic Tone Mapping:** Independent control over Exposure, Contrast, Highlights, Shadows, Whites, Blacks, Crush Blacks.
    *   **Complete Color Grading Suite:** Temperature/Tint, Vibrance, Saturation, customizable Luminance Weights, and **3-Way Color Balance** (Shadows/Midtones/Highlights) w/ Luma Preservation.
    *   **Cinematic Effects:** High-quality adjustable **Film Grain** and **Chromatic Aberration**.
    *   *(Deeply tuned, robust shader implementation)*

*   **Vastly Improved Procedural Starfield `(Exclusive)`:** Replaces the ~20-year-old legacy system. Gaze upon a realistic night sky featuring hundreds of thousands of stars with scientifically-informed **black body coloration**, luminosity distribution, **dynamic atmospheric twinkling** (including color variation), and horizon extinction effects. *(The first major step in our environmental rendering overhaul!)*

*   **Performance-Tuned Graphics Levels & Custom Presets `(Exclusive System)`:**
    *   **9 Feature-Driven Levels:** Replaces vague 'Low/Ultra' with 9 levels named for the features they enable, meticulously tuned via our **custom `featuretable_aperture.txt`** to provide balanced performance starting points, solving common post-PBR FPS issues. (Research findings coming to Wiki).
    *   **Comprehensive Custom Presets:** Save/Load feature captures the **entire visual state**, including **all Post-Processing settings**. Create, save, recall, and potentially share complete visual styles or "filters", just like in pro photo apps (Lightroom, ACR, VSCO).

*   **Robust Camera Preset System `(Exclusive)`:** Save and recall complex camera setups instantly via the APS 'Cam' tab.
    *   **12 Standard + 12 Flycam Slots:** Saves Position (Global Coordinates), Focus, and Roll Angle per-account. Flycam saves full orientation.

*   **New Star Wars Themed Skins `(Exclusive)`:** Choose your side! Four new themes (Vader, Yoda, X-wing, Obiwan) join the existing exclusive dark themes (Nocturn, Dusk, Phantom, Umbra). Default theme is now **Phantom**.

*   **Enhanced Performance & Creator Tools:**
    *   **Faster Startup:** Hardware probes disabled.
    *   **Modernized Defaults:** Higher network bandwidth, larger caches, VSync/FPS Limiter logic refined.
    *   **Increased Limits:** Reflection Probe resolution up to **2048px**, Camera FOV **0.1°–179.9°**, increased Glow buffer resolution.
    *   **UI/QoL:** **Poser** & **Teleport History** buttons on toolbar, improved tab tooltips, simplified progress bar, familiar defaults for chat bar/group notices.
    *   **Privacy Focus:** Dynamic data downloads disabled, local chat logging default, voice/lookat targets disabled default.

[Explore the full range of innovations on the Aperture Viewer Features page (Wiki).](https://github.com/williamweaver/Aperture-Viewer/wiki/Viewer-Features)

---

## Aperture Viewer Wiki: Your Comprehensive Guide & Contribution Hub

Explore the Aperture Viewer Wiki for in-depth documentation on all features, including the **extensive new Phototools suite and its various tabs (Environment, Post-Processing, Camera Presets, etc.)**. This resource provides detailed guides for photomaking and videography, drawing on decades of experience and incorporating YouTube video tutorials. *(Note: Wiki pages are being updated for v1.0.0)*

> [!TIP]
> **New to Aperture Viewer?** Start with the **Getting Started** section in the Wiki Navigation below for download, installation, and basic usage information.

**Wiki Navigation:**

*   **Getting Started:**  [Download & Installation](https://github.com/williamweaver/Aperture-Viewer/wiki/Download-&-Installation), [Getting Started](https://github.com/williamweaver/Aperture-Viewer/wiki/Getting-Started), [Troubleshooting & FAQ](https://github.com/williamweaver/Aperture-Viewer/wiki/Troubleshooting)
*   **About Aperture Viewer:** [History & Development](https://github.com/williamweaver/Aperture-Viewer/wiki/History-and-Development), [Change Log](https://github.com/williamweaver/Aperture-Viewer/wiki/Change-Log), [Credits & Acknowledgements](https://github.com/williamweaver/Aperture-Viewer/wiki/Credits-&-Acknowledgements), [Contact & Support](https://github.com/williamweaver/Aperture-Viewer/wiki/Contact-&-Support)
*   **Features & Guides:** [Viewer Features](https://github.com/williamweaver/Aperture-Viewer/wiki/Viewer-Features), **[Phototools Guide (Needs Major Update!)](https://github.com/williamweaver/Aperture-Viewer/wiki/Phototools-Guide)**, **[Post-Processing Guide (New!)](https://github.com/williamweaver/Aperture-Viewer/wiki/Post-Processing-Guide)**, **[Graphics Levels & Presets Guide (New!)](https://github.com/williamweaver/Aperture-Viewer/wiki/Graphics-Presets-Guide)**, **[Camera Preset Guide (New!)](https://github.com/williamweaver/Aperture-Viewer/wiki/Camera-Presets-Guide)**, **[How-To Guides](https://github.com/williamweaver/Aperture-Viewer/wiki/How%E2%80%90To-Guides)** **... and more!** (See Wiki Table of Contents)

**Contribute to Aperture Viewer:** The Wiki also provides information on how you can contribute to the project through code, feedback, and feature suggestions. See the [Wiki Home](https://github.com/williamweaver/Aperture-Viewer/wiki/Home) and relevant pages for details.

---

## Credits

Aperture Viewer is built upon the robust foundation laid by the **Firestorm Viewer Project**. This independent project would not be possible without the immense and ongoing work of the Firestorm team in creating and maintaining their open-source viewer codebase. We gratefully acknowledge their significant contributions to the Second Life and OpenSim communities.

We also extend our sincere appreciation to **Linden Lab** for their foundational commitment to open source and for creating the Second Life platform that enables independent projects like Aperture Viewer to flourish.

Aperture Viewer is maintained by William Weaver. The advanced Phototools system, Post-Processing pipeline, Procedural Stars, Graphics Level system, and Camera Preset systems build upon original concepts and design work by William Weaver.

[For detailed credits and acknowledgements, please see the Wiki Credits & Acknowledgements page.](https://github.com/williamweaver/Aperture-Viewer/wiki/Credits-&-Acknowledgements)

---

## Download Aperture Viewer v1.0.0 (Windows AVX Release)

> [!WARNING]
> **Windows AVX Release:** The official v1.0.0 release is optimized for **Windows 64-bit systems with AVX instruction set compatible processors.** Please ensure your system meets this requirement. Releases for other platforms are not currently available.

[**Download v1.0.0 from GitHub Releases**](https://github.com/williamweaver/Aperture-Viewer/releases/tag/v1.0.0) <!-- Update tag if needed -->

This release provides access to the latest stable features of Aperture Viewer, including FMOD audio support.

## Build Instructions

Aperture Viewer can be built from source. Refer to the **Aperture-specific instructions** linked below for critical differences from standard Firestorm builds.

- [Windows](doc/building_windows.md) *(Updated for Aperture)*
- [Mac](doc/building_macos.md) *(Requires significant adaptation)*
- [Linux](doc/building_linux.md) *(Requires significant adaptation)*

> [!CAUTION]
> **Limited Support for Self-Compiles:** As with Firestorm, official support for self-compiled versions of Aperture Viewer or issues arising from them is limited. Consult the [Firestorm Self Compilers](https://t.me/fs_self_compilers) group for general build questions.

---

## Privacy Commitment - User Data and Transparency

**Aperture Viewer is designed with user privacy as a core principle.** We are committed to transparency regarding your data:

*   **No User Data Collection:** Aperture Viewer **does not collect any personal data** related to your usage. We do not track your in-world activities, chat logs, personal information, or system details.
*   **No Data Collection Infrastructure:** We do not operate server infrastructure to collect or store user data from Aperture Viewer.
*   **Open Source Transparency:** Aperture Viewer is **open source.** You can **review the entire source code** in this repository at any time to verify our commitment to data privacy.

**For detailed information, please review our full [Privacy Policy](https://github.com/williamweaver/Aperture-Viewer/wiki/Privacy-Policy) and [Terms of Service](https://github.com/williamweaver/Aperture-Viewer/wiki/Terms-of-Service).**

---

## Join the Aperture Community

Aperture Viewer is committed to upholding the principles of responsible open-source development, adhering to platform policies, and fostering a community dedicated to visual excellence. We provide extensive documentation, clear privacy and terms of use policies, and welcome user contributions. By using Aperture Viewer, users agree to be bound by the Linden Lab Third Party Viewer Policy and Terms of Service.

**Ready to elevate your virtual creations? Download Aperture Viewer 1.0.0 today and experience the difference.**

*   **Explore** the repository and Wiki.
*   **Download** the v1.0.0 release.
*   **Contribute** your feedback, suggestions, or code via [GitHub Issues](https://github.com/williamweaver/Aperture-Viewer/issues).
*   **Join** a community focused on pushing the boundaries of visual innovation in Second Life and OpenSim! [Link to Discord/Group](https://discord.gg/rVmPcUgF7Z)