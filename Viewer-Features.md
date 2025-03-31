Welcome to the Aperture Viewer Features page! Aperture Viewer is an independent project, built upon the robust foundation of the Firestorm Viewer codebase, but significantly enhanced and refocused to deliver a cutting-edge experience for virtual photographers and videomakers in Second Life and OpenSim.

**Our commitment is to innovation and providing creators with unparalleled tools.** This page details the powerful features and enhancements available in Aperture Viewer *today* – a fully functional, production-ready tool designed for creators who demand the best. While this list showcases what we've already achieved, it represents only the current state of our ongoing development. We have a dynamic roadmap of planned enhancements and hope to delight you further with what we have in store as we continue pushing the boundaries of visual fidelity and artistic control.

Every feature, enhancement, refactoring, and fix listed below represents a specific modification made within Aperture Viewer, differentiating it from the standard Firestorm Viewer.

---

## Feature Highlights Table

<table>

  <tr>
    <td width="35%"><strong>Feature / Enhancement</strong></td>
    <td width="40%"><strong>Description</strong></td>
    <td width="12.5%" align="center"><strong>Not in Firestorm<sup>1</sup></strong></td>
    <td width="12.5%" align="center"><strong>Exclusive to Aperture<sup>2</sup></strong></td>
  </tr>
    <trp>
    <td><strong>Aperture Phototools Suite (APS)</strong></td>
    <td>The direct evolution of the original Phototools concept (created by William Weaver, 2012), now completely redesigned and vastly expanded in Aperture. Provides unified, granular control over Atmosphere (full environment settings), Shadows, Glow, Reflections (SSR, Probes), UI Scaling, Hover Height, Avatar Complexity, Animation Speed, Saturation, Luminance Weights, and much more.</td>
    <td align="center">✓</td>
    <td align="center">✓</td>
  </tr>
<tr>
    <td><strong>Dynamic SSAO Sample Count</strong></td>
    <td>Groundbreaking real-time control over SSAO sample count (up to 128), offering potentially transformative improvements (up to 120x theoretical increase) in ambient occlusion quality and smoothness compared to fixed-sample implementations.</td>
    <td align="center">✓</td>
    <td align="center">✓</td>
  </tr>

  <tr>
    <td><strong>Luminance Weights Control</strong></td>
    <td>Uniquely fine-tune black & white conversions and color perception by directly adjusting R/G/B Luminance Weights (`APLuminanceWeights`) via the APS 'Aids' tab for unparalleled artistic control.</td>
    <td align="center">✓</td>
    <td align="center">✓</td>
  </tr>
   <tr>
    <td><strong>Fluid Global Animation Speed</strong></td>
    <td>Real-time, high-precision (F32) control over the global animation speed (`APAnimationTimeFactor`), allowing for slow-motion effects or speeding up animations directly within the APS ('Gen' tab). Non-persistent.</td>
    <td align="center">✓</td>
    <td align="center">✓</td>
  </tr>
  <tr>
    <td><strong>Global Fullbright Toggle</strong></td>
    <td>Instantly enable or disable all fullbright textures globally via the APS ('Gen' tab), essential for controlling scene lighting during photography and videography. Non-persistent.</td>
    <td align="center">✓</td>
    <td align="center">✓</td>
  </tr>
  <tr>
    <td><strong>Image Saturation Control</strong></td>
    <td>Adjust the overall image saturation (`APRenderSaturation`) from grayscale to oversaturated in real-time via the APS ('VFX' tab) for precise artistic expression.</td>
    <td align="center">✓</td>
    <td align="center">✓</td>
  </tr>
    <tr>
    <td><strong>Enhanced Privacy & Reduced Tracking</strong></td>
    <td>Enhanced user privacy by disabling dynamic data downloads (fsdata) and external MOTD/login webpage loading. Minimizes unnecessary external network connections, contributing to a more private experience.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td><strong>Enhanced SSAO Saturation Control</strong></td>
    <td>Fine-tune the saturation of SSAO shadow colors (`RenderSSAOEffect` Y-component) via the APS ('Shdw' tab) for more vibrant or muted ambient occlusion effects.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td><strong>New Professional Dark Skins</strong></td>
    <td>Four original, professionally designed dark themes (Nocturn, Dusk, Phantom, Umbra) using the Aperture palette, with "Dusk" as the default.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td><strong>PBR & Legacy Sky Selection (Foundation)</strong></td>
    <td>Refactored environment system defaulting to modern PBR skies, with the architecture prepared for user selection between PBR and Legacy sky presets (UI forthcoming).</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td><strong>SSAO Consistency Fix for Snapshots</strong></td>
    <td>Ensures SSAO appearance remains consistent between the live viewer and high-resolution snapshots by correctly scaling the effect based on render target size.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td><strong>Faster Startup Times</strong></td>
    <td>Significantly improved viewer launch speed by disabling unnecessary hardware probes, benchmarks, and waits for disabled dynamic data downloads.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td><strong>Modernized Bandwidth Handling</strong></td>
    <td>Removed restrictive UDP bandwidth clamp (now 1 Gbps internal max), increased default bandwidth to 100 Mbps, and removed misleading warnings, better utilizing modern internet connections.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td><strong>Optimized Default Settings</strong></td>
    <td>Numerous defaults adjusted for a cleaner UI, better performance, and enhanced privacy (e.g., disabled voice/music, disabled typing sounds/animations, timed name tags, horizontal chat tabs, increased cache, disabled lookat/selection transmission, hidden chat bar, relocated notices, etc.).</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td><strong>Enhanced 3D Mouse Defaults</strong></td>
    <td>Improved out-of-the-box experience for 3Dconnexion devices, enabling joystick input and Flycam, disabling auto-leveling for direct roll/tilt control, disabling avatar movement, and ensuring Phototools Zoom works by default via APS.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
   <tr>
    <td><strong>Unrestricted Volume LOD Factor</strong></td>
    <td>Removed user-facing limits and warnings for Volume LOD Factor, allowing settings up to the technical limit of 16 for maximum visual detail.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <tr>
    <td><strong>Removed UI/Interaction Limits</strong></td>
    <td>Eliminated arbitrary distance limits for object dragging and selection, and removed the 2048px panel rendering limit.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
  <!-- Removed Rebranding Row -->
  <tr>
    <td><strong>Various UI/UX Fixes & Refinements</strong></td>
    <td>Numerous smaller fixes and enhancements, including corrected shadow updates, fixed XML warnings, silenced log spam, refined navigation bar layout, improved skin readability, and more.</td>
    <td align="center">✓</td>
    <td align="center"></td>
  </tr>
</table>

---


<sup>1</sup><sub> **Not in Firestorm:** Indicates a feature, enhancement, fix, or default setting change compared to the standard Firestorm Viewer codebase upon which Aperture is based. </sub>

<sup>2</sup><sub> **Exclusive to Aperture:** Indicates features believed to be **unique to Aperture Viewer** and not found in Firestorm or other known Second Life viewers (based on current knowledge). </sub>

## Detailed Feature Descriptions

Here's a more in-depth look at some of the key features that make Aperture Viewer a powerful tool for creators:

### Rendering & Visual Enhancements

*   **Dynamic SSAO Sample Count `(Exclusive)`:** This is a groundbreaking enhancement unique to Aperture Viewer. Unlike other viewers with fixed or limited SSAO sample counts, Aperture allows you to dynamically adjust the number of samples used for Screen Space Ambient Occlusion in real-time via a slider in the Aperture Phototools Suite (APS) 'Shdw' tab. Increasing the sample count (up to 128) dramatically improves the quality, smoothness, and accuracy of ambient occlusion, reducing noise and creating far more realistic contact shadows. This offers a potentially transformative quality increase (up to 120x improvement in sample count flexibility compared to standard settings), giving you unprecedented control over rendering quality versus performance.
*   **Luminance Weights Control `(Exclusive)`:** Exclusive to Aperture Viewer, this feature provides direct control over the Red, Green, and Blue weights (`APLuminanceWeights`) used for luminance calculations. Found in the APS 'Aids' tab, these sliders allow you to fundamentally alter how colors are converted to grayscale and perceived brightness, offering unparalleled artistic control for black & white photography or fine-tuning color emphasis.
*   **Image Saturation Control `(Exclusive)`:** Adjust the overall vibrancy of your scene in real-time using the 'Saturation' slider (`APRenderSaturation`) in the APS 'VFX' tab. Go from fully desaturated grayscale to hyper-realistic oversaturation, providing another layer of artistic expression.
*   **Enhanced SSAO Saturation Control:** Fine-tune the *saturation* of the SSAO effect itself using the 'SSAO Effect Y' slider in the APS 'Shdw' tab. This controls the intensity of the shadow color tint (derived from environment lighting) within occluded areas. (Changed from Firestorm)
*   **Global Fullbright Toggle `(Exclusive)`:** A simple but essential tool for photographers. Instantly disable or re-enable all fullbright textures in the scene with a single click in the APS 'Gen' tab. Perfect for controlling unwanted light sources and achieving specific lighting moods. *(Note: This setting is non-persistent and resets on viewer restart).*
*   **PBR Sky Foundation:** Aperture defaults to using modern, visually enhanced PBR (Physically Based Rendering) sky presets for standard day cycles, offering improved realism. The underlying code is refactored to support user selection between PBR and Legacy skies in a future UI update. (Changed from Firestorm)
*   **SSAO Snapshot Consistency Fix:** We've fixed inconsistencies where SSAO appearance could differ between the live view and high-resolution snapshots. SSAO now scales correctly with snapshot resolution, ensuring predictable and high-quality results. (Changed from Firestorm)
*   **Unrestricted Volume LOD Factor:** Artificial UI limits and warnings on the Volume LOD Factor have been removed. You can push this setting up to the technical maximum of 16 for the highest possible detail in volumetric rendering like clouds (performance permitting). (Changed from Firestorm)
*   **Increased Max Snapshot Size:** The maximum snapshot resolution is aligned to 8192x8192 (a power of two) for potential efficiency gains. (Changed from Firestorm)

### The Aperture Phototools Suite (APS) `(Exclusive)`

**Building upon the legacy of the original Phototools concept (created by William Weaver in 2012 and later integrated into Firestorm), unique to Aperture Viewer, the Aperture Phototools Suite (APS) is a comprehensive, unified command center for visual control, unlike anything available in other viewers.** It represents a complete rethinking of how creators interact with the virtual environment's visual settings. Instead of scattered panels and hidden debug options, the APS provides direct, granular control over virtually every aspect of your scene within one streamlined interface:

*   **Full Atmosphere Tab:** Directly manipulate nearly all sky parameters (Atmospheric Colors, Clouds, Sun/Moon, etc.) just like in the main Environment Editor, without leaving the APS.
*   **Exclusive Aperture Controls:** Seamlessly integrates unique Aperture features like Luminance Weights, Image Saturation, and Fluid Global Animation Speed controls alongside standard settings.
*   **Advanced Standard Controls:** Includes enhanced sliders and inputs for Shadow Cascades, Shadow Noise, Glow Parameters, SSR settings (Samples, Iterations, etc.), Reflection Probe settings, UI Scaling, Avatar Hover Height, and Avatar Max Complexity.
*   **Direct Access to Key Toggles:** Quickly toggle Fullbright, Shadows, Water Reflections, etc.

The APS embodies Aperture's commitment to providing the most powerful and integrated visual toolset available, consolidating essential functions into an unparalleled creative hub.
The APS embodies Aperture's commitment to providing the most powerful and integrated visual toolset available directly within the viewer.

### User Interface & User Experience (UI/UX) (All Changed from Firestorm)

*   **New Professional Dark Skins:** Choose from four original, professionally designed dark themes (Nocturn, Dusk, Phantom, Umbra) built with the Aperture color palette. "Dusk" provides a refined default experience.
*   **Modernized Defaults:** Aperture adopts more modern and user-friendly defaults compared to Firestorm:
    *   **Rectangular Context Menus:** Defaults to standard rectangular menus instead of legacy pie menus for improved usability and consistency.
    *   **Cleaner Initial UI:** The chat bar is initially hidden (can be resized open), and the Favorites bar is hidden by default to reduce clutter.
    *   **Optimized Notification Placement:** Group Notices default to the bottom-right, keeping the top-right clear for Phototools. Script Dialogs default to the bottom-left.
    *   **Reduced Distractions:** Online/offline friend notifications in Nearby Chat, typing sounds/animations, screen shake on region restart, beam selector particles, and mouse-following head movements are all disabled by default.
    *   **Enhanced Privacy Defaults (More Below):** Voice chat is disabled by default. Transmission of LookAt targets and selection hints is also disabled by default. Local chat logging is enabled by default for record-keeping.
    *   **Sensible Layouts:** Horizontal chat tabs are the default.
*   **Enhanced 3D Mouse Support:** Significantly improved default configuration for 3Dconnexion devices (like SpaceNavigator), enabling joystick input, disabling avatar movement and auto-leveling, and ensuring Phototools Zoom works out-of-the-box via APS.
*   **Removed UI Limits:** No more artificial limits on object drag/select distance or the 2048x2048 panel rendering size.
*   **Enabled Advanced/Developer Menus:** These powerful menus are enabled by default, giving immediate access to the viewer's full potential.

### Performance, Stability & Privacy (All Changed from Firestorm)

*   **Enhanced Privacy & Reduced External Connections:** Aperture Viewer prioritizes user privacy and control. We have disabled dynamic data downloads (fsdata calls) and the loading of external MOTD/login webpages. This significantly reduces unnecessary background network connections to external servers for non-essential data or potentially unsolicited content. By minimizing this external activity, Aperture Viewer offers a more private experience and greater user control over the application's network footprint.
*   **Significantly Faster Startup:** Enjoy much quicker viewer launch times thanks to the removal of unnecessary hardware probes, benchmarks, and waits for the now-disabled external data services.
*   **Modernized Bandwidth Handling:** The viewer can now better utilize high-speed internet connections by removing the old 6 Mbps UDP clamp (internal limit now 1 Gbps) and increasing the default maximum bandwidth setting to 100 Mbps.
*   **Optimized Background Performance:** CPU usage when the viewer is in the background is significantly reduced by maximizing the yield time, improving overall system responsiveness.
*   **Core Fixes:** Includes crucial fixes like ensuring `RenderShadowResolutionScale` updates shadows correctly without broken rendering or requiring restarts, fixing SSAO consistency in snapshots, resolving various XML parsing warnings, and silencing unnecessary log spam.

---

This list represents the culmination of dedicated effort to refine, enhance, and innovate upon the Firestorm foundation, creating a viewer specifically tailored for the needs of visual creators. We are committed to continuing this development, pushing the boundaries of what's possible in virtual world rendering and photography.