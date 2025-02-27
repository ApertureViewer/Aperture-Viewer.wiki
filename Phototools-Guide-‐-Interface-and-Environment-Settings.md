Aperture Viewer's Phototools provide a centralized panel for advanced control over your visual environment, lighting, effects, and camera settings. This guide will walk you through the Phototools interface and explain how to use its features to enhance your virtual photography and videomaking.

## Accessing Phototools

You can access the Phototools floater using several convenient methods:

1.  **Via Main Menu:**
    *   Go to the **"Tools" menu** in the main viewer menu bar.
    *   Select **"Phototools"**.

2.  **Using Keyboard Shortcut:**
    *   Press **`Ctrl + P`** on your keyboard.
    *   This shortcut will directly open the Phototools floater.

3.  **Adding a Toolbar Icon (Customization):**
    *   **Right-click on any empty area of your toolbar** (e.g., the top toolbar or the bottom toolbar).
    *   In the context menu that appears, select **"Customize Toolbar"**.
    *   The "Customize Toolbar" floater will open.
    *   In the "Customize Toolbar" floater, look for the **"Phototools" icon** in the list of available buttons.
    *   **Drag the "Phototools" icon** from the list and drop it onto the toolbar where you want to place it.
    *   Click **"OK"** to close the "Customize Toolbar" floater.
    *   A **Phototools icon** will now be added to your toolbar. You can **click this icon** at any time to open the Phototools floater.

Once accessed via any of these methods, the Phototools floater will appear as a separate window, typically docked to the right side of your viewer window.

## Phototools Interface Overview

The Phototools floater is organized into a tabbed interface, allowing you to easily access different categories of visual controls. The main tabs are:

*   **Env (Environment):**  Controls overall environment settings, sky, water, reflections, and environment presets.
*   **Shdw (Shadows):**  Provides settings for lights, shadows, and ambient occlusion.
*   **VFX (Visual Effects):**  Manages Depth of Field, Glow, and HDR Tone Mapping effects.
*   **Gen (General):**  Contains general rendering settings like draw distance, avatar detail, and texture quality.
*   **Aids (Interface Aids):**  Toggles visual aids for debugging and scene analysis, such as bounding boxes and statistics.
*   **Cam (Camera):**  Settings for 3D mouse (joystick) camera control and viewer camera menu options.

Each tab contains panels that group related settings together.  Let's explore the "Env" (Environment) tab in detail on this page.  The other tabs will be covered on separate pages (coming soon!).

## Env Tab - Environment Settings

The "Env" tab in Phototools is your central control panel for adjusting the overall environment and atmospheric conditions of your scene. It's divided into several key panels:

### Environment Settings Panel

This panel provides quick access to environment presets and basic environment controls.

*   **Sky:**  **(Tool Tip: Select and manage sky presets to adjust the atmospheric lighting.)**
    *   **Sky Presets Combo Box:**  Allows you to select and load pre-configured sky settings. Use the **previous/next arrow buttons** to cycle through available presets.
*   **Water:**  **(Tool Tip: Choose water presets to modify reflections and surface properties.)**
    *   **Water Presets Combo Box:**  Allows you to select and load pre-configured water settings. Use the **previous/next arrow buttons** to cycle through available presets.
*   **Day Cycle:**  **(Tool Tip: Manage day cycle presets to control time-based environmental changes.)**
    *   **Day Cycle Presets Combo Box:** Allows you to select and load day cycle presets, which can create dynamic changes in the environment over time. Use the **previous/next arrow buttons** to cycle through available presets.

### Personal Lighting Button

*   **Personal Lighting Button:** **(Tool Tip: This opens the Personal Lighting window. The Personal Lighting window is used to make temporary adjustments to the environment where you are. This is useful for photography or simply for changing something to suit your own preference. It is NOT for creating your own settings assets, and changes cannot be saved.)**
    *   Clicking this button opens the "Personal Lighting" floater, allowing for temporary, localized adjustments to the environment. These changes are not saved as presets and are intended for quick, scene-specific modifications.

### Pause Clouds Button

*   **Pause Clouds Checkbox Button:** **(Tool Tip: Pause dynamic cloud movement for static sky compositions.)**
    *   Toggles the dynamic movement of clouds on or off.  Enabling "Pause Clouds" freezes cloud movement, which can be useful for creating static sky compositions in photography.

### Quick Environments Panel

This panel offers one-click access to common environment lighting scenarios.

*   **Quick Environments Text:**  Displays the label "Quick Environments".
*   **Sunrise Button:** **(Tool Tip: Set the environment to sunrise lighting conditions.)** - Instantly applies sunrise lighting settings.
*   **Noon Button:** **(Tool Tip: Adjust lighting to simulate the brightness of midday.)** - Applies midday lighting settings.
*   **Sunset Button:** **(Tool Tip: Apply sunset lighting for warm, golden hues.)** - Applies sunset lighting settings for warm, golden tones.
*   **Midnight Button:** **(Tool Tip: Switch to nighttime settings for low-light environments.)** - Applies nighttime lighting settings for low-light scenes.
*   **Shared Environment (Revert to Region Default) Button:** **(Tool Tip: Revert to the region's shared environment settings.)** - Resets the environment to the default settings defined by the Second Life region you are currently in.

### Environment Presets Panel

This panel allows you to create new environment presets based on your current settings.

*   **Environment Presets Text:**  Displays the label "Environment Presets".
*   **New Sky Preset Button:** **(Tool Tip: Create new environment preset based on the currently loaded sky settings.)** - Creates a new Sky Preset using your current sky settings.
*   **New Water Preset Button:** **(Tool Tip: Create new environment preset based on the currently loaded water settings.)** - Creates a new Water Preset using your current water settings.
*   **New Day Preset Button:** **(Tool Tip: Create new environment preset based on the currently loaded day settings.)** - Creates a new Day Cycle Preset using your current day cycle settings.

### Reflection Settings Panel

This panel controls various reflection-related rendering options.

*   **Reflection Settings Text:** Displays the label "Reflection Settings".
*   **Enable Transparent Water Checkbox:** **(Tool Tip: Render water as transparent. Disabling renders water as opaque with a simple texture applied.)** - Toggles transparent water rendering. When disabled, water is rendered as opaque with a simple texture.
*   **Enable Screen Space Reflections Checkbox:** **(Tool Tip: Enables reflections based on the screen's current view. Provides realistic reflections for objects within the camera's field of view, but may miss details outside the screen. Can impact performance depending on the complexity of the scene.)** - Enables Screen Space Reflections (SSR), which provides reflections for objects visible on screen.
*   **Enable Mirrors Checkbox:** **(Tool Tip: Enables real-time mirror reflections. Accurately reflects the environment, including objects and avatars, but may significantly affect performance due to the additional rendering load.)** - Enables real-time mirror reflections, which are more accurate but performance-intensive.
*   **Enable Reflection Probe Selection Checkbox:** **(Tool Tip: Enable to select and inspect reflection probes in the scene.)** - Enables the selection and inspection of reflection probes within the scene for advanced users and debugging.

### Reflection Detail Panel

This panel provides finer control over reflection quality and coverage.

*   **Reflection Detail Text:** **(Tool Tip: Determines the level of detail in reflections. 'Static Only' reflects non-moving objects, while higher settings include dynamic objects and real-time reflections.)**
    *   **Reflection Detail Combo Box:** Controls the level of detail in reflections:
        *   **Static Only:** Reflects only static, non-moving objects.
        *   **Static & Dynamic:** Reflects both static and dynamic (moving) objects.
        *   **Realtime:** Enables full realtime reflections (most performance intensive).
*   **Reflection Coverage Text:** **(Tool Tip: Controls how much of the scene is covered by reflections. 'Manual Only' reflects selected objects, while 'Full Scene' includes everything in view.)**
    *   **Reflection Coverage Combo Box:** Controls the coverage of reflection probes in the scene:
        *   **None:** Disables reflection probes.
        *   **Manual only:** Reflects only manually placed reflection probes.
        *   **Manual & terrain:** Reflects manual probes and terrain reflections.
        *   **Full scene:** Reflects the entire scene using reflection probes (most comprehensive coverage).
*   **Mirror Resolution Text:** **(Tool Tip: Sets the resolution for mirror reflections. Higher values produce sharper reflections but require more processing power.)**
    *   **Mirror Resolution Combo Box:** Sets the resolution of mirror reflections. Higher resolutions are sharper but more performance-intensive. Options include 256, 512, 1024, 2048, and 4096. (Enabled only when "Enable Mirrors" is checked).
*   **Mirror Update Rate Text:** **(Tool Tip: Adjusts how frequently mirror reflections are updated. Higher settings offer smoother real-time reflections but can impact performance.)**
    *   **Mirror Update Rate Combo Box:** Controls how often mirror reflections are updated. Higher update rates are smoother but more performance-intensive. Options include Low, Medium, High, and Ultra. (Enabled only when "Enable Mirrors" is checked).
*   **Probe Resolution (Restart) Text:** **(Tool Tip: Defines the resolution of reflection probes. Higher resolutions provide more detailed reflections but may increase memory usage and require a viewer restart to apply. Settings above 128 can consume significant amounts of video RAM, potentially impacting performance on systems with limited GPU resources.)**
    *   **Probe Resolution (Restart) Combo Box:** Sets the resolution of reflection probes. Higher resolutions are more detailed but require more video memory and a viewer restart to apply. Options include 64, 128, 256, 512, 1024, and 2048.

### Reflection Distance Panel

This panel controls the reflection draw distance and animation speed.

*   **Reflect. Dist. Text:** **(Tool Tip: Controls the visibility range for reflections, affecting reflection detail and performance across reflection probes, mirrors, and screen space reflections. Higher values increase the distance at which reflections are visible, enhancing detail but increasing performance cost.)**
    *   **Reflect. Dist. Slider Bar and Spinner:**  Sets the reflection draw distance. Higher values increase reflection visibility range but reduce performance. Use the **"D" button** to reset to default.
*   **Animation Speed Text:** **(Tool Tip: Adjust animation speed factor (1.0 = normal))**
    *   **Animation Speed Slider Bar and Spinner:** Adjusts the animation speed of the viewer. Values above 1.0 increase speed, below 1.0 decrease speed. Use the **"D" button** to reset to default.

---

**[Continue to Phototools Guide - Lighting and Shadow Settings >](LINK_TO_PHOTOTOOLS_LIGHTING_WIKI_PAGE_HERE)**
**[<< Back to Phototools Guide Table of Contents](LINK_TO_PHOTOTOOLS_MAIN_PAGE_HERE)**
**[<< Back to Home Page](YOUR_WIKI_HOME_PAGE_URL_HERE)**