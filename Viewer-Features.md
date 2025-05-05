The Aperture Difference

Welcome! Aperture Viewer is an independent project, built upon the robust foundation of the Firestorm Viewer codebase, but significantly enhanced and refocused by William Weaver to deliver a cutting-edge experience primarily for **visual creators** in Second Life and OpenSim, while offering benefits to all users seeking high visual fidelity and performance.

**What makes Aperture different?** Our commitment is to **groundbreaking innovation and providing creators with unparalleled tools *today*.** Aperture isn't just Firestorm with minor tweaks; it introduces **fundamental, exclusive systems and features not found elsewhere in this combined form.** Version 1.0.0 delivers the foundational feature set envisioned for the viewer, establishing a new benchmark for in-world visual artistry and creative workflow.

Everything listed below represents specific, unique Aperture implementations or significant enhancements beyond the baseline viewer experience. And this is just the beginning – we have a dynamic roadmap focused on pushing the boundaries even further.

---

## Core Exclusive Systems (Found Only in Aperture)

These integrated systems form the heart of the Aperture v1.0.0 experience:

*   **All-New Aperture Phototools Suite (APS) `(Exclusive)`:**
    *   **(Hotkey: Ctrl+Shift+P)** A **completely rebuilt, unified command center** for visual control, exclusive to Aperture. It integrates groundbreaking features and streamlined controls into one intuitive interface with logical tabs (Environment, Post, Lighting, Reflections, Lens, Avatar, General, Camera), eliminating the need for multiple scattered floaters.
*   **Revolutionary Real-Time Post-Processing Pipeline `(Exclusive)`:**
    *   Accessed via the APS 'Post' tab, this system allows **professional-grade image mastering *live* within the viewer** for the first time in Second Life. It provides unprecedented, granular control rivaling tools like Adobe Camera Raw/Lightroom, fundamentally changing the creative workflow and reducing reliance on external editing. Includes:
        *   *Photographic Tone Mapping:* Independent H/S/W/B controls, Exposure, Contrast, Crush Blacks.
        *   *Complete Color Grading:* Vibrance, Saturation, **Luminance Weights**, **3-Way Color Balance**.
        *   *Cinematic Effects:* High-quality **Film Grain** & **Chromatic Aberration**.
    *   *(Built on a deeply tuned, robust, custom shader implementation.)*
*   **Vastly Improved Procedural Starfield `(Exclusive)`:**
    *   Replaces the stagnant, **~20-year-old** legacy system with a **completely rewritten procedural generator**. Features realistic density, **Black Body coloration**, dynamic **atmospheric twinkling/extinction**, and resolution-adaptive sizing for a stunning nighttime sky.
    *   *(Represents the first major step in Aperture's environmental rendering overhaul, built on robust, tunable C++/GLSL foundations.)*
*   **Performance-Tuned Graphics Levels & Custom Presets `(Exclusive System)`:**
    *   A two-part system: **9 feature-driven Graphics Levels** (via a **bespoke `featuretable_aperture.txt`**) provide balanced performance starting points, proven by beta testers to address common post-PBR FPS issues. PLUS a **Comprehensive Custom Preset System** that captures the **entire visual state (including all PostFX)**, allowing creation/recall/sharing of complete "looks" or filters, like in pro photo apps.
*   **Robust Camera Preset System `(Exclusive)`:**
    *   Save and recall **12 Standard + 12 Flycam** camera views instantly via the APS 'Cam' tab. Saves Position (**Global Coordinates**), Focus, and Roll/Orientation per-account. Essential for consistent framing and workflow efficiency.

---

## Exclusive UI Themes & Creator Tools

Aperture provides unique visual options and powerful, exclusive tools enhancing creative control:

*   **Exclusive UI Themes (8 Total):**
    *   Choose your look! Includes 4 original dark themes (**Nocturn, Dusk, Phantom[Default], Umbra**) + 4 new **Star Wars themes** (**Vader, Yoda, X-wing, Obiwan**) designed for Aperture.
*   **Dynamic SSAO Sample Count `(Exclusive)`:**
    *   Real-time control (up to 128x) via APS 'Shd' tab for transformative ambient occlusion quality improvements – a level of control unique to Aperture.
*   **Luminance Weights Control `(Exclusive)`:**
    *   Direct R/G/B weight adjustment via APS 'Post' tab for unparalleled B&W conversion and color rendering control – unique to Aperture.
*   **Fluid Global Animation Speed `(Exclusive)`:**
    *   Real-time, high-precision control over animation speed via APS 'Ava' tab for slow-motion/time-lapse effects.

---

## Integrated Workflow Enhancements (Aperture Modifications)

Aperture streamlines creative workflows and enhances usability through thoughtful integration and modifications:

*   **Integrated Environment Editing (in APS):**
    *   Full Atmosphere, Cloud, Sun/Moon, Water editing directly within the APS 'Evn' tab.
*   **Integrated Camera Controls (in APS):**
    *   Standard viewer camera controls (Orbit, Pan, Zoom, Roll) integrated into the APS 'Cam' tab.
*   **Direct UI Scaling Control (in APS):**
    *   Conveniently scale the entire viewer UI via slider/spinner in the APS 'Gen' tab.
*   **Avatar Hover Height Control (in APS):**
    *   Direct slider control over avatar hover height via the APS 'Ava' tab.
*   **Global Fullbright Toggle (in APS):**
    *   Instantly enable/disable all fullbright globally via a convenient toggle in the APS 'Gen' tab (non-persistent). *(Functionality exists elsewhere, integrated here for workflow).*

---

## Performance, Stability & Privacy Optimizations (Aperture Modifications)

Aperture implements numerous changes designed for a smoother, faster, more private experience:

*   **Enhanced Privacy:** Disabled fsdata, external MOTD/logins; disabled LookAt/selection beacons; local chat log default; voice disabled default.
*   **Faster Startup:** Significantly improved launch speed by removing hardware probes/benchmarks.
*   **Modernized Networking:** Removed restrictive UDP clamp, increased default bandwidth.
*   **Increased Limits:** Reflection Probe (2048px), Glow Buffer resolutions increased; FOV expanded (0.1°-179.9°); Unrestricted Volume LOD (16x); removed drag/select distance limits.
*   **Optimized Defaults & UI:** Cleaner default UI, timed name tags, horizontal tabs, rectangular menus, improved 3D Mouse setup. Added Poser/TP History toolbar buttons. Familiar FS defaults for notices/chat visibility in v1.0.0.
*   **Fixes:** Includes crucial fixes like SSAO snapshot consistency.

---

This list represents the culmination of dedicated effort for the v1.0.0 release, creating a viewer specifically tailored for the needs of visual creators. We are committed to continuing this development and pushing the boundaries of what's possible. Stay tuned for more!
