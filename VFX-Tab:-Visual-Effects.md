The **VFX (Visual Effects)** tab in Phototools allows you to add cinematic post-processing effects to your Second Life view, including Depth of Field, Glow, and HDR Tone Mapping.

---

### Depth of Field Settings

*   **Enable Depth of Field (DoF)** (UI label: "Enable Depth of Field (DoF)")
    Enables Depth of Field (DoF), which simulates camera focus by blurring objects outside the focal plane, creating a realistic photographic effect. Turning this off can improve performance.

*   **Depth of Field focus follows pointer** (UI label: "Depth of Field focus follows pointer")
    Allows the DoF focus point to follow your mouse cursor, similar to flycam behavior. Useful when combined with DoF focus lock for dynamic focus adjustments.

*   **Focus Point Render Toggle** (UI label:  (Icon Button with tooltip))
    Toggle the focus point crosshair display. The crosshair is yellow when free and red when locked.

*   **Show the Current FOV of Viewer Screen** (UI label: "Show the Current FOV of Viewer Screen")
    Displays an on-screen overlay showing the current vertical Field of View (FOV) of the camera, helping you visualize how different FOV settings affect composition and perspective. A smaller FOV simulates a longer focal length, similar to zooming in with a telephoto lens—for example, a standard 50mm lens corresponds to an vertical FOV of approximately 27°, creating a narrower view with background compression. A larger FOV mimics wide-angle lenses, capturing more of the scene while exaggerating spatial relationships. You can adjust the FOV using the zoom slider below to fine-tune your framing. For more details on the relationship between vertical FOV and focal length, refer to this table.

---

### Depth of Field Fine-Tuning (Zoom, FOV, Aperture, Focus)

*   **View angle** (UI label: "View angle")
    Adjusts the camera's view angle, effectively zooming in or out. Functions similarly to Ctrl + 0 (zoom in) and Ctrl + 8 (zoom out). This setting is disabled when flycam (3D SpaceNavigator) is active.

*   **FOV**
    Defines the camera's Field of View (FOV) for simulating lens perspectives. Adjust to match the current viewer FOV for consistent Depth of Field effects.

*   **f-number**
    Represents the camera’s aperture setting. Lower values create a shallower depth of field (more blur), while higher values increase depth of field, making more of the scene appear in focus.

*   **Foc Length** (UI label: "Foc Length")
    Simulates the focal length of a camera lens. Higher values produce a narrower depth of field and magnify distant objects, mimicking telephoto lenses.

*   **Foc Time**
    Focal time controls how quickly the camera shifts focus between objects. A higher value results in a slower, smoother transition, enhancing cinematic effects.

*   **CoC**
    Circle of Confusion (CoC) determines the intensity of the blur outside the depth of field. It doesn’t affect the depth range itself but controls how strongly out-of-focus areas are blurred. Negative values in the spinner can create unique visual effects.

*   **Resolution**
    Adjusts the rendering resolution of the Depth of Field (DoF) effect, impacting both its visual quality and performance. Higher values (up to 1.00) create sharper, more detailed blur transitions, ideal for high-quality snapshots. Medium settings (0.50–0.70) offer a good balance for setting up shots, while lower values (around 0.25) reduce quality but improve performance, suitable for regular use. Note: Higher settings can significantly impact frame rates, especially on less powerful systems. The spinner allows negative values for creative, experimental effects.

---

### HDR Tone Mapping Settings

*   **Enable HDR and Emissive** (UI label: "Enable HDR and Emissive")
    Enables High Dynamic Range (HDR) and emissive effects, enhancing color vibrancy, dynamic lighting, and the glow from emissive materials. This setting improves the overall realism of lighting in scenes, especially with PBR (Physically Based Rendering) textured objects. Disabling this option reverts to a 'vintage' lighting mode with less contrast and glow, and it also removes emissive light from PBR-textured objects, making them appear flat or less illuminated.

*   **HDR Tonemap Type** (UI label: "HDR Tonemap Type")
    Controls the algorithm used for High Dynamic Range (HDR) tone mapping, which affects how bright and dark areas are balanced. Khronos Neutral provides a natural, neutral look with less contrast and minimal color manipulation, maintaining the original lighting as intended. ACES (Academy Color Encoding System) is designed to mimic film-like dynamic range, offering richer colors, higher contrast, and more cinematic highlights. Changing this setting may alter overall brightness and color balance, depending on the scene.

*   **Tone Mix**
    Blends between the selected HDR tonemapping style and raw linear lighting. A value of 1.0 applies the full effect of the chosen tonemap (either Khronos Neutral or ACES). A value of 0.0 disables tonemapping, showing raw linear lighting without post-processing adjustments. Adjust this slider to fine-tune the balance between natural realism and cinematic contrast. Higher values emphasize the tonemapping effect, while lower values produce a flatter, unprocessed look.

---

### Glow Settings

*   **Enable Glow Effect** (UI label: "Enable Glow Effect")
    Activates the glow effect, causing bright objects and light sources to emit a soft halo, simulating a bloom effect. This enhances the appearance of emissive materials, reflections, and highlights, adding a more dynamic and vibrant look to illuminated areas. Disabling this option can improve performance, especially in scenes with complex lighting.

*   **Enable HDR for Glow Map** (UI label: "Enable HDR for Glow Map")
    Enables High Dynamic Range (HDR) processing for the glow effect, allowing for more intense, vibrant glows with realistic brightness transitions. This enhances glow quality, especially in high-contrast scenes, by improving how light spreads from very bright areas. Useful when working with emissive textures and strong lighting effects.

*   **Quality**
    Controls the resolution at which the glow effect is rendered. Higher values (closer to 10) produce sharper, more defined glows, while lower values (closer to 8) are more performance-friendly but may appear slightly softer. The difference between settings 8 and 10 is subtle, but higher values can impact performance on less powerful systems.

*   **Iterations**
    Determines how many times the glow effect is processed to create smoothness and spread. Lower values result in tighter, sharper glows with minimal blur, while higher values create wider, softer glow halos with a more diffused appearance. Increasing the number of iterations can enhance glow quality but may reduce performance.

*   **Strength**
    Controls the intensity of the glow effect. Low values (around 0.01 to 0.05) provide subtle, natural-looking glows. Higher values make objects appear intensely bright, but excessive settings can cause unrealistic blooming or overpower the scene. Adjust this setting gradually, as small changes can significantly affect the final look.

*   **Width**
    Controls the width of the glow effect, determining how far the glow spreads from light-emitting objects. Higher values create a wider, softer glow that covers a larger area, enhancing the bloom effect. However, increasing the width too much can cause the glow to appear pixelated or lose detail. Lower values produce a tighter, more focused glow around the source. Adjust this setting gradually to find a balance between a natural, soft glow and maintaining visual clarity.