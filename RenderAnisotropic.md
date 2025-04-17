## Technical Document: Analysis of `RenderAnisotropic` Setting

This document section details the function, implementation, impact, and testing procedures for the Second Life viewer setting `RenderAnisotropic`.

### 1. Function / Purpose

The `RenderAnisotropic` setting is a boolean flag that controls whether anisotropic filtering (AF) is applied to textures during rendering. Anisotropic filtering is a technique used in 3D computer graphics to enhance the image quality of textures on surfaces that are at oblique viewing angles with respect to the camera. When enabled, it significantly reduces the blurring and improves the sharpness of textures seen at a distance or on surfaces viewed at a slant (e.g., floors, ceilings, distant walls), compared to simpler filtering methods like bilinear or trilinear filtering.

### 2. Code Implementation Analysis

The `RenderAnisotropic` setting is defined within the viewer's settings system, typically in an XML configuration file, as shown:

```xml
<key>RenderAnisotropic</key>
<map>
  <key>Comment</key>
  <string>Render textures using anisotropic filtering</string>
  <key>Persist</key>
  <integer>1</integer>
  <key>Type</key>
  <string>Boolean</string>
  <key>Value</key>
  <integer>0</integer>
</map>
```

**Key Code Interactions:**

1.  **Initialization:** During viewer startup, within `llappviewer.cpp`, the function `settings_to_globals()` reads the persisted value of `RenderAnisotropic` from the global settings object (`gSavedSettings`) and assigns it to a static boolean variable within the `LLImageGL` class:
    ```cpp
    // In llappviewer.cpp, function settings_to_globals()
    LLImageGL::sGlobalUseAnisotropic = gSavedSettings.getBOOL("RenderAnisotropic");
    ```
    This ensures the rendering system starts with the correct state based on user preference.

2.  **Runtime Changes:** A listener mechanism is established in `llappviewer.cpp` to handle changes to the setting while the viewer is running:
    ```cpp
    // In llappviewer.cpp (likely in a setup function like settings_setup_listeners())
    setting_setup_signal_listener(gSavedSettings, "RenderAnisotropic", handleAnisotropicChanged);
    ```
    When the user modifies the setting (e.g., via the Preferences UI), the `handleAnisotropicChanged` function is invoked:
    ```cpp
    // In llappviewer.cpp
    static bool handleAnisotropicChanged(const LLSD& newvalue)
    {
        LLImageGL::sGlobalUseAnisotropic = newvalue.asBoolean(); // Update the global flag
        LLImageGL::dirtyTexOptions(); // Signal the texture system to apply changes
        return true;
    }
    ```
    This function updates the `LLImageGL::sGlobalUseAnisotropic` flag with the new value and critically calls `LLImageGL::dirtyTexOptions()`. This signals that texture parameters need to be re-evaluated and potentially re-applied to currently bound or future textures.

3.  **Usage:** The actual application of anisotropic filtering occurs within the texture management and rendering parts of the codebase, primarily driven by the state of the `LLImageGL::sGlobalUseAnisotropic` flag. Code responsible for setting up texture sampling parameters (likely using OpenGL functions like `glTexParameterf` with `GL_TEXTURE_MAX_ANISOTROPY_EXT` or equivalent graphics API calls) will check this flag. If true, it enables anisotropic filtering (often using a level determined by another setting like `RenderAnisoLevel` or a hardware capability check); if false, it disables anisotropic filtering (typically by setting the max anisotropy level to 1.0).

### 3. Performance Impact

Changing the `RenderAnisotropic` setting primarily affects GPU performance.

*   **GPU Load:** Enabling anisotropic filtering (`true`/`1`) **increases** the GPU workload. The graphics card must take more samples from a texture for each pixel rendered, especially for surfaces at oblique angles. This increased texture sampling load can lead to a **decrease in Frames Per Second (FPS)**. The magnitude of the performance hit depends heavily on the GPU's capabilities, the specific level of anisotropy applied (often controlled by `RenderAnisoLevel`), screen resolution, and the complexity/texture-heaviness of the scene. Modern high-end GPUs may show minimal impact, while older or lower-end GPUs can experience a noticeable FPS drop.
*   **VRAM Usage:** Anisotropic filtering itself does not inherently require significantly more Video RAM (VRAM). It operates on the texture data already loaded. There might be a negligible, indirect increase if the improved clarity causes the system to favor slightly higher-resolution MIP map levels, but the primary impact is computational, not memory storage.
*   **CPU Load:** The direct impact on CPU load is generally minimal. The primary work is performed by the GPU. Indirect effects might occur if a significant FPS drop causes the CPU to wait for the GPU more often, but AF is not typically CPU-bound.

### 4. Visual Impact

The visual difference between enabling and disabling `RenderAnisotropic` is often significant, particularly on surfaces viewed at glancing angles:

*   **Enabled (`true`/`1`):** Textures on surfaces viewed obliquely (like floors, roads, distant walls, roofs) appear much sharper and retain detail further into the distance. The characteristic blurring of textures receding into the perspective view is greatly reduced. This leads to a clearer, more detailed, and often more realistic-looking scene.
*   **Disabled (`false`/`0`):** Textures on surfaces viewed obliquely will become progressively blurrier as they recede from the camera. This is the standard appearance with only bilinear or trilinear filtering. While less computationally expensive, it results in a loss of texture detail at distance and angles.

### 5. Default Value

Based on the provided XML snippet:
`<key>Value</key><integer>0</integer>`

The default value for `RenderAnisotropic` is **0 (False/Disabled)**. This is a common default for graphics settings with a potential performance cost, ensuring wider compatibility and acceptable performance on a broader range of hardware, including lower-end systems.

### 6. Recommended Values

*   **For Maximum Visual Fidelity (High-End Hardware):** **Enabled (`true`/`1`)**. Users with mid-range to high-end GPUs seeking the best visual quality should enable this setting. The improvement in texture clarity, especially on ground planes and distant objects, significantly enhances immersion and detail. The performance cost on capable hardware is often negligible or acceptable. *(Note: Users should also ensure the related `RenderAnisoLevel` setting, if available, is set appropriately, e.g., 4x, 8x, or 16x, depending on preference and hardware capability).*
*   **For Maximum Performance (Low-End Hardware / FPS Focus):** **Disabled (`false`/`0`)**. Users with older GPUs, integrated graphics, or those prioritizing the absolute highest FPS over visual clarity should leave this setting disabled. Disabling AF reduces the texture sampling workload on the GPU, potentially yielding a measurable FPS increase, particularly in texture-intensive areas.

### 7. Testing Procedures

#### 7.1 User Testing

**Goal:** To visually observe the difference in texture clarity and perceive any performance (FPS) changes when toggling Anisotropic Filtering.

**Environment:**
*   A Second Life location with large, detailed, textured surfaces visible at oblique angles (e.g., a long straight road, a large plaza with ground textures, the side of a long textured building).
*   Ensure the viewer's Statistics bar (Ctrl+Shift+1) or FPS counter is visible.

**Steps:**
1.  Navigate to the chosen test location. Position the camera so you have a clear view of textured surfaces receding into the distance at an angle.
2.  Open the Preferences window (Ctrl+P).
3.  Navigate to the "Graphics" tab, then click the "Hardware Settings" button.
4.  **Establish Baseline (Disabled):** Ensure the "Anisotropic Filtering" checkbox is **unchecked** (Value=0). Observe the clarity of textures, particularly those further away or on the ground plane receding from view. Note the approximate FPS reading. Optionally, take a screenshot (`File -> Take Snapshot -> Save to Disk`).
5.  **Enable Setting:** **Check** the "Anisotropic Filtering" checkbox (Value=1). Click "Apply" or "OK". Textures might flicker or reload briefly.
6.  **Observe Effect (Enabled):** Look at the same textures observed in step 4. Note any improvement in sharpness and reduction in blurriness, especially at oblique angles and distance. Observe any change in the FPS reading. Optionally, take a second screenshot for comparison.
7.  **Verify:** Toggle the checkbox on and off a few times, clicking "Apply" each time, to confirm the visual and FPS changes are consistent and repeatable.

**Expected Outcome:**
*   When **Enabled**, textures viewed at angles should appear significantly sharper and less blurry, especially further away. A potential decrease in FPS may be observed.
*   When **Disabled**, textures viewed at angles will blur more noticeably with distance. FPS may be higher compared to when enabled.

#### 7.2 Developer Testing

**Goal:** To quantitatively measure the performance impact (GPU load, frame time) and verify the code pathways related to `RenderAnisotropic`.

**Environment:**
*   A debug build of the Second Life viewer.
*   GPU Profiling Tools (e.g., NVIDIA Nsight Graphics, AMD Radeon GPU Profiler, Intel GPA, RenderDoc).
*   A consistent, repeatable scene and camera position within Second Life, preferably one known to be heavy on texture usage or having many surfaces at oblique angles.
*   Source code access and debugger (e.g., Visual Studio).

**Steps:**
1.  **Setup:** Launch the viewer in debug mode. Attach the chosen GPU profiler. Navigate to the pre-determined test location and camera position.
2.  **Baseline Measurement (Disabled):**
    *   Ensure `RenderAnisotropic` setting is `0` (False).
    *   Use the profiler to capture a frame or a short duration. Record key metrics: Average Frame Time (ms), GPU Utilization (%), Texture Sampler/Unit Utilization or Stalls (if available). Record VRAM usage.
    *   Optionally, set breakpoints in `handleAnisotropicChanged` and relevant texture setup functions within `LLImageGL` or rendering pipeline code to verify the "disabled" path.
3.  **Enable Setting:** Change the `RenderAnisotropic` setting to `1` (True) via the viewer's Preferences UI or a debug console command (`set RenderAnisotropic true`).
4.  **Active Measurement (Enabled):**
    *   Allow the viewer to render for a moment.
    *   Use the profiler to capture another frame or duration. Record the same metrics as in step 2. Compare the results, paying close attention to changes in frame time and texture sampler activity. Re-check VRAM usage (expecting minimal change).
    *   Verify via debugger or logs that `handleAnisotropicChanged` was called (if changed via UI), that `LLImageGL::sGlobalUseAnisotropic` is now `true`, and that `LLImageGL::dirtyTexOptions()` was executed. Step into subsequent texture setup code to confirm that graphics API calls to enable anisotropic filtering (e.g., setting `GL_TEXTURE_MAX_ANISOTROPY_EXT` to a value > 1.0f) are now being made conditionally based on the flag.
5.  **Dynamic Test:** Move the camera around the test scene with the setting both enabled and disabled, observing the real-time performance counters in the profiler to understand the impact under dynamic conditions.

**Metrics to Monitor:**
*   GPU Frame Time (ms) / FPS
*   GPU Utilization (%)
*   Texture Sampler/Unit Utilization / Wait time / Stalls (%)
*   VRAM Allocated / Used (MB)
*   API Calls related to texture parameter setting (e.g., `glTexParameterf`, `glSamplerParameteri`).

**Expected Code Behavior:**
*   The setting change triggers `handleAnisotropicChanged`, updating `LLImageGL::sGlobalUseAnisotropic`.
*   `LLImageGL::dirtyTexOptions()` is called, marking texture state as needing update.
*   Subsequent texture binding or parameter setting logic within `LLImageGL` (or related classes) checks `LLImageGL::sGlobalUseAnisotropic`.
*   If `true`, graphics API calls are made to enable anisotropic filtering on texture samplers (e.g., setting `GL_TEXTURE_MAX_ANISOTROPY_EXT` to a level > 1.0, often determined by `RenderAnisoLevel`).
*   If `false`, graphics API calls ensure anisotropic filtering is disabled (e.g., setting `GL_TEXTURE_MAX_ANISOTROPY_EXT` to 1.0).

---|
|Okay, you've provided crucial code snippets. Let's analyze them and update the document, specifically addressing the control over the *level* of anisotropic filtering.

**Analysis:**

1.  **`setTextureFilteringOption` function:**
    *   This function is responsible for setting various texture filtering modes, including anisotropic filtering.
    *   The relevant part is:
        ```c++
        if (gGLManager.mGLVersion >= 4.59f) // Check for sufficient OpenGL capability
        {
            if (LLImageGL::sGlobalUseAnisotropic && option == TFO_ANISOTROPIC) // Check global setting AND if AF is requested for this texture unit
            {
                // ENABLED: Use the maximum supported level detected by the GL manager
                glTexParameterf(sGLTextureType[mCurrTexType], GL_TEXTURE_MAX_ANISOTROPY, gGLManager.mMaxAnisotropy);
            }
            else
            {
                // DISABLED (globally or for this texture unit): Set level to 1.0 (off)
                glTexParameterf(sGLTextureType[mCurrTexType], GL_TEXTURE_MAX_ANISOTROPY, 1.f);
            }
        }
        ```
    *   **Key finding:** When anisotropic filtering is enabled (`LLImageGL::sGlobalUseAnisotropic` is true) *and* specifically requested for the texture unit (`option == TFO_ANISOTROPIC`), the level applied is **`gGLManager.mMaxAnisotropy`**.

2.  **`mMaxAnisotropy` Initialization (in `LLGLManager` or similar):**
    *   The header file `llgl.h` declares `F32 mMaxAnisotropy = 0.f;`.
    *   The initialization code shows:
        ```c++
        if (mGLVersion >= 4.59f) // Capability check
        {
            // Query the maximum supported AF level from the driver/hardware
            glGetFloatv(GL_MAX_TEXTURE_MAX_ANISOTROPY, &mMaxAnisotropy);
        }
        ```
    *   **Key finding:** `gGLManager.mMaxAnisotropy` is **not** a user-configurable setting. It holds the **maximum level of anisotropic filtering reported as supported by the current graphics card and driver**.

**Conclusion:**

Based on this code:

*   There is **no separate user setting like `RenderAnisoLevel`** to choose *different degrees* of anisotropic filtering (e.g., 2x, 4x, 8x, 16x).
*   When `RenderAnisotropic` is enabled (set to `true`/`1`), the viewer attempts to apply the **maximum level of anisotropic filtering that the graphics hardware/driver supports**, as detected during initialization and stored in `gGLManager.mMaxAnisotropy`.
*   There is no hardcoded *level* (like always using 4x). It dynamically uses the hardware's maximum capability.

---

**Updated Technical Document Sections:**

Here are the refined sections of the document incorporating this new information:

*(Changes are marked or explained)*

### 2. Code Implementation Analysis

*(... previous text ...)*

3.  **Usage:** The actual application of anisotropic filtering occurs within the texture management and rendering parts of the codebase, primarily driven by the state of the `LLImageGL::sGlobalUseAnisotropic` flag. Code responsible for setting up texture sampling parameters, such as the `LLTexUnit::setTextureFilteringOption` function, checks this flag when the `TFO_ANISOTROPIC` option is requested. If `LLImageGL::sGlobalUseAnisotropic` is true, it enables anisotropic filtering by calling the appropriate graphics API function (e.g., OpenGL's `glTexParameterf` with `GL_TEXTURE_MAX_ANISOTROPY`).
    *   **Determining the Level:** Crucially, the *level* of anisotropy applied is **not** controlled by a separate user setting (like `RenderAnisoLevel`) in this code. Instead, it uses the value stored in `gGLManager.mMaxAnisotropy`. This value is determined during viewer startup by querying the graphics driver for the maximum supported level via API calls (e.g., `glGetFloatv(GL_MAX_TEXTURE_MAX_ANISOTROPY, &mMaxAnisotropy)`). Therefore, when enabled, the viewer attempts to use the highest quality AF supported by the hardware.
    *   If `LLImageGL::sGlobalUseAnisotropic` is false, or if `TFO_ANISOTROPIC` is not requested for a specific texture, the anisotropy level is set to 1.0f, effectively disabling it.

### 3. Performance Impact

Changing the `RenderAnisotropic` setting primarily affects GPU performance.

*   **GPU Load:** Enabling anisotropic filtering (`true`/`1`) **increases** the GPU workload. The graphics card must take more samples from a texture for each pixel rendered, especially for surfaces at oblique angles. This increased texture sampling load can lead to a **decrease in Frames Per Second (FPS)**. The magnitude of the performance hit depends heavily on the GPU's capabilities, the **maximum level of anisotropy applied (which is determined by the hardware's reported maximum)**, screen resolution, and the complexity/texture-heaviness of the scene. Modern high-end GPUs may show minimal impact even at high anisotropy levels (e.g., 16x), while older or lower-end GPUs can experience a noticeable FPS drop.
*(... rest of section remains the same ...)*

### 6. Recommended Values

*   **For Maximum Visual Fidelity (High-End Hardware):** **Enabled (`true`/`1`)**. Users with mid-range to high-end GPUs seeking the best visual quality should enable this setting. The improvement in texture clarity, especially on ground planes and distant objects, significantly enhances immersion and detail. The performance cost on capable hardware is often negligible or acceptable. *(Note: The level of filtering applied will automatically be the maximum supported by the user's hardware, as detected by the viewer; there is no separate setting in this code to manually select a lower level like 4x or 8x).*
*   **For Maximum Performance (Low-End Hardware / FPS Focus):** **Disabled (`false`/`0`)**. Users with older GPUs, integrated graphics, or those prioritizing the absolute highest FPS over visual clarity should leave this setting disabled. Disabling AF reduces the texture sampling workload on the GPU, potentially yielding a measurable FPS increase, particularly in texture-intensive areas.

### 7. Testing Procedures

*(...)*

#### 7.2 Developer Testing

*(...)*

**Metrics to Monitor:**
*(...)*
*   Value of `gGLManager.mMaxAnisotropy` (determined during startup).
*   API Calls related to texture parameter setting (e.g., `glTexParameterf`, `glSamplerParameteri`), specifically checking the value passed for `GL_TEXTURE_MAX_ANISOTROPY`.

**Expected Code Behavior:**
*(...)*
*   If `true`, graphics API calls are made to enable anisotropic filtering on texture samplers, setting `GL_TEXTURE_MAX_ANISOTROPY` to the value stored in **`gGLManager.mMaxAnisotropy`**.
*   If `false`, graphics API calls ensure anisotropic filtering is disabled (e.g., setting `GL_TEXTURE_MAX_ANISOTROPY` to 1.0).

---
