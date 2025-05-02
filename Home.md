<p align="left">
  <img align="left" width="150" height="150" src="https://github.com/williamweaver/Aperture-Viewer/blob/dev/doc/Aperture_256.png" alt="Aperture Viewer - Advanced Photography and Videomaking Viewer">
</p>

# Aperture Viewer: nothing is not possible

**Pushing Visual Boundaries in Second Life & OpenSim**

Aperture Viewer is an advanced, open-source viewer designed for anyone seeking the highest level of visual fidelity and performance in Second Life and OpenSim. While meticulously crafted with tools prized by virtual photographers and videomakers, its enhancements benefit all users who appreciate stunning graphics and artistic control. Designed and maintained by William Weaver, it's built upon the robust Firestorm codebase but offers a distinct, refined experience focused on visual excellence. By integrating cutting-edge rendering techniques, **a revolutionary, unified Phototools system featuring deep environment editing and a comprehensive real-time Post-Processing pipeline**, and numerous user experience improvements, Aperture Viewer provides a powerful, streamlined platform to elevate your virtual world experience, embodying the ethos that **nothing is not possible**.

See the visual quality Aperture Viewer delivers by exploring the creative work of its developer, William Weaver's [YouTube Channel](https://www.google.com/url?sa=E&q=https%3A%2F%2Fwww.youtube.com%2F%40colorscompletely%2Ffeatured) and photobooks:

[![none of this is real - photobook - Click to Open PDF](https://github.com/ApertureViewer/Aperture-Viewer/blob/dev/doc/none_of_this_is_real_cover.png)](doc/none_of_this_is_real_Optimized.pdf)


[![we all have this madness - photobook - Click to Open PDF](https://github.com/ApertureViewer/Aperture-Viewer/blob/dev/doc/we_all_have_this_madness_cover.png)](doc/we_all_have_this_madness.pdf)

<br/>

> [!IMPORTANT]
> **Disclaimer:** Aperture Viewer is an independent project and is not supported by Linden Lab or the Firestorm Viewer Project. While built on open-source code, it offers a unique feature set and development direction. Users should ensure their system meets requirements and understand that features may differ from other viewers.
>*   **Open Source Foundation:** Derived from the official [Second Life](https://github.com/secondlife/viewer) client (open source since 2007, LGPL license) via the Firestorm Viewer codebase. Aperture Viewer continues this open-source tradition.
>*   **Hardware Considerations:** Advanced visual features may require capable computer hardware for optimal performance, particularly at higher settings.

---

## Advanced Features for Virtual Creators

Aperture Viewer is engineered to provide sophisticated tools and unparalleled control, empowering creators to achieve their artistic vision. Key advantages include:

<!-- OLD TEXT FOR PHOTOTOOLS
*   **Comprehensive Phototools Suite (Exclusive Integration):** Experience the completely redesigned Phototools, an exclusive Aperture Viewer feature. This integrated suite offers direct, granular control over virtually every aspect of your visual environment, including a full **Atmosphere** tab mirroring the Environment Editor, enhanced **Shadows**, **Glow**, **Reflections (SSR, Probes)**, **UI Scaling**, **Hover Height**, **Avatar Complexity**, and much more – all within a unified, streamlined interface unmatched by other viewers.
*   **Master Color & Monochrome:** Utilize the integrated **Saturation Control** (VFX tab) for real-time adjustments from pure grayscale to oversaturated. **Exclusive to Aperture Viewer**, fine-tune black & white conversions and color perception by directly adjusting **Luminance Weights** (R/G/B controls in the Aids tab) for unparalleled artistic results.
*   **Exclusive Real-Time Rendering Controls:** **Only in Aperture Viewer**, manipulate your scene with:
    *   **Fluid Global Animation Speed:** Adjust animation playback with F32 precision.
    *   **Dynamic SSAO Sample Count:** Dramatically enhance ambient occlusion quality (potentially **up to 120x improvement**) by directly controlling sample counts in real-time.
    *   **Enhanced SSAO Saturation:** Fine-tune the color intensity of SSAO effects. *
-->
<!-- NEW TEXT FOR PHOTOTOOLS & POSTFX -->
*   **Revolutionary Phototools Floater:** Experience the completely redesigned and integrated Phototools, exclusive to Aperture Viewer. This unified powerhouse provides unparalleled real-time control over your virtual world visuals via intuitive tabs:
    *   **Environment (Evn):** Full Sky/Water preset management, quick Windlight adjustments, and detailed Atmosphere, Cloud, Sun/Moon, and Water parameter editing (mirrors Environment Editor).
    *   **Lighting (Shd):** Fine-tune shadows (resolution, clarity, blur, bias) and Screen Space Ambient Occlusion (SSAO), including **real-time SSAO Sample Count control** for significant quality improvements.
    *   **Reflections (Refl):** Manage Reflection Probes (up to **2048px resolution**), Screen Space Reflections (SSR), and Mirrors.
    *   **Lens:** Control Depth of Field (DoF), Glow/Bloom, and **Chromatic Aberration** effects.
    *   **Post:** Access the **Advanced Post-Processing Pipeline** (see below). Adjust Saturation, Vibrance, and **Luminance Weights** (for unique B&W/color rendering). Control **Sharpening** (CAS) and **Film Grain**.
    *   **Avatar (Ava):** Manage avatar rendering, complexity, physics LOD, attached lights/particles, **Hover Height**, and **Global Animation Speed**. Includes a 'Force Rebake' button.
    *   **General (Gen):** Select and manage the new **9-Level Graphics Presets**, control Draw Distance, LOD factors, Fullbright, Aniso, Occlusion, and dynamically scale the entire **User Interface (UI Scale)**.
    *   **Camera (Cam):** Full camera controls, standard views, 3D Mouse/Joystick settings, and the new **Camera Preset System**.
*   **Advanced Post-Processing Pipeline:** Integrated within Phototools (Post tab), this system offers photographic-style real-time adjustments previously impossible in viewers:
    *   **Sophisticated Tone Mapping:** HDR controls including Exposure, Contrast, Highlights, Shadows, Whites, Blacks.
    *   **Professional Color Grading:** Includes Temperature/Tint adjustments and **3-Way Color Balance** (Shadows/Midtones/Highlights) with optional **Luma Preservation**.
    *   **Creative Effects:** Add adjustable **Film Grain** and **Chromatic Aberration**.
*   **Procedural Starfield:** Gaze upon a realistic night sky featuring hundreds of thousands of stars with scientifically-informed **black body coloration**, luminosity distribution, **dynamic atmospheric twinkling** (including color variation), and horizon extinction effects.
*   **Camera Preset System:** Save and recall your perfect shots instantly! **Exclusive to Aperture Viewer**, store up to **12 standard camera views** (position, focus, roll) and **12 flycam views** (position, orientation) per-account via the Phototools Camera tab.
*   **9-Level Graphics Presets:** Easily switch between performance and quality using Aperture's tailored graphics levels, designed to leverage its advanced features progressively. Fully manageable via Phototools.
*   **Professional UI & Themes:** Work within a refined user interface featuring four exclusive dark themes (**Nocturn, Dusk, Phantom, Umbra**), modernized defaults (horizontal chat tabs, timed name tags, hidden chat bar), an enhanced navigation bar, and fewer distractions. The default "Dusk" theme provides a professional aesthetic.
*   **Enhanced Performance & Privacy:** Benefit from significantly faster startup times, modernized network defaults, maximized background CPU yielding, and a strong commitment to user privacy with **dynamic data downloads disabled**, default **local chat logging** enabled, and **voice chat/lookat targets disabled** by default.
*   **Creator-Focused Enhancements:** Enjoy numerous quality-of-life improvements like the global **Fullbright Enable/Disable** toggle, **Expanded FOV Limits (0.1° - 179.9°)**, Unrestricted Volume LOD Factor, removed object drag/select limits, 4K login screen support, improved shadow/SSAO consistency, Poser/Teleport History toolbar buttons, and more.

[Explore the full range of innovations on the Aperture Viewer Features page.](https://github.com/williamweaver/Aperture-Viewer/wiki/Features)

---

## Aperture Viewer Wiki: Your Comprehensive Guide & Contribution Hub

Explore the Aperture Viewer Wiki for in-depth documentation on all features, including the **extensive new Phototools suite and its various tabs (Environment, Post-Processing, Camera Presets, etc.)**. This resource provides detailed guides for photomaking and videography, drawing on decades of experience and incorporating YouTube video tutorials.

> [!TIP]
> **New to Aperture Viewer?** Start with the **Getting Started** section in the Wiki Navigation below for download, installation, and basic usage information.

**Wiki Navigation:**

*   **Getting Started:**  [Download & Installation](https://github.com/williamweaver/Aperture-Viewer/wiki/Download-&-Installation), [Getting Started](https://github.com/williamweaver/Aperture-Viewer/wiki/Getting-Started), [Troubleshooting & FAQ](https://github.com/williamweaver/Aperture-Viewer/wiki/Troubleshooting)
*   **About Aperture Viewer:** [History & Development](https://github.com/williamweaver/Aperture-Viewer/wiki/History-and-Development), [Change Log](https://github.com/williamweaver/Aperture-Viewer/wiki/Change-Log), [Credits & Acknowledgements](https://github.com/williamweaver/Aperture-Viewer/wiki/Credits-&-Acknowledgements), [Contact & Support](https://github.com/williamweaver/Aperture-Viewer/wiki/Contact-&-Support)
*   **Features & Guides:** [Viewer Features](https://github.com/williamweaver/Aperture-Viewer/wiki/Viewer-Features), **[Phototools Guide (Updated Needed!)](https://github.com/williamweaver/Aperture-Viewer/wiki/Phototools-Guide)**, [Environment Presets Guide](https://github.com/williamweaver/Aperture-Viewer/wiki/Environment-Presets-Tutorial), **[Camera Preset Guide (New!)](https://github.com/williamweaver/Aperture-Viewer/wiki/Camera-Presets-Guide)**, **[How-To Guides](https://github.com/williamweaver/Aperture-Viewer/wiki/How%E2%80%90To-Guides)** **... and more!** (See Wiki Table of Contents)

**Contribute to Aperture Viewer:** The Wiki also provides information on how you can contribute to the project through code, feedback, and feature suggestions. See the [Wiki Home](https://github.com/williamweaver/Aperture-Viewer/wiki/Home) and relevant pages for details.

---

## Credits

Aperture Viewer is built upon the robust foundation laid by the **Firestorm Viewer Project**. This independent project would not be possible without the immense and ongoing work of the Firestorm team in creating and maintaining their open-source viewer codebase. We gratefully acknowledge their significant contributions to the Second Life and OpenSim communities.

We also extend our sincere appreciation to **Linden Lab** for their foundational commitment to open source and for creating the Second Life platform that enables independent projects like Aperture Viewer to flourish.

Aperture Viewer is maintained by William Weaver. The advanced Phototools system and Post-Processing pipeline build upon original concepts and design work by William Weaver.

[For detailed credits and acknowledgements, please see the Wiki Credits & Acknowledgements page.](https://github.com/williamweaver/Aperture-Viewer/wiki/Credits-&-Acknowledgements)

---

## Download Aperture Viewer (Windows AVX Releases)

> [!WARNING]
> **Windows AVX Releases:** Current official releases are optimized for **Windows systems with AVX instruction set compatible processors.** Please ensure your system meets this requirement. Releases for other platforms are not currently available.

[Releases](https://github.com/williamweaver/Aperture-Viewer/releases)

These releases provide access to the latest stable features of Aperture Viewer, including FMOD audio support. **Current pre-release version: 0.21.0**

## Build Instructions (Firestorm Instructions Apply)

Aperture Viewer can be built from source. Instructions are largely the same as for Firestorm, but refer to the **Aperture-specific instructions** linked below for critical differences.

- [Windows](doc/building_windows.md) *(Updated for Aperture)*
- [Mac](doc/building_macos.md)
- [Linux](doc/building_linux.md)

> [!CAUTION]
> **Limited Support for Self-Compiles:** As with Firestorm, official support for self-compiled versions of Aperture Viewer or issues arising from them is limited. Consult the [Firestorm Self Compilers](https://tinyurl.com/firestorm-self-compilers) group for general build questions.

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

**Ready to elevate your virtual creations? Download Aperture Viewer today and experience the difference.**

*   **Explore** the repository and Wiki.
*   **Download** the latest release.
*   **Contribute** your feedback, suggestions, or code via [GitHub Issues](https://github.com/williamweaver/Aperture-Viewer/issues).
*   **Join** a community focused on pushing the boundaries of visual innovation in Second Life and OpenSim!