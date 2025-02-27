The **Shdw (Shadows)** tab in Phototools gives you detailed control over lights, shadows, and depth-based shading in your Second Life scenes, allowing you to fine-tune realism and visual impact.

---

### Lights and Shadows Settings

*   **Shadow Types**
    Controls the types of shadows rendered from light sources. Point lights without projection features create lighting effects but do not cast shadows. Projected light textures remain visible regardless of this setting.

*   **Point Lighting (Restart)** (UI label: "Point Lighting (Restart)")
    Defines how many local light sources are rendered simultaneously. Setting this to 0 turns off all local lights. Higher values may impact performance in complex scenes.

*   **Enable Attached Lights (Face Lights)** (UI label: "Enable Attached Lights (Face Lights)")
    This will enable any lights, such as face lights, avatars have attached to them. Useful for turning off facelights when necessary.

---

### Shadow Resolution and Clarity

*   **Loc Lights** (UI label: "Loc Lights")
    Number of local lights to render.

*   **Shd. Res** (UI label: "Shd. Res")
    Adjusts the quality and sharpness of shadows. Higher values produce more detailed shadows but can significantly impact performance, especially in complex scenes. For general use, keep this setting low to maintain smooth performance. When preparing for high-quality snapshots, set it around 1.0, then gradually increase while monitoring your framerate. Using the Statistics Bar (found under 'Aids' in 'Interface Aids') can help you find the optimal balance for your system. Caution: Increasing this setting too quickly or setting it too high may cause viewer instability or crashes.

*   **Shd. Clarity** (UI label: "Shd. Clarity")
    This setting controls how sharp and defined the Sun/Moon shadows appear. It’s recommended to adjust this setting after setting the Shadow Resolution to around 1.0 for optimal results. Gradually increase the Shadow Clarity value until the shadows reach the desired sharpness. Keep in mind that shadow clarity is influenced by both the camera angle and the position of the Sun/Moon, so any changes to lighting or camera placement may require readjustments. For easier fine-tuning, temporarily set 'Shadow Blur' to 0.0 to clearly see the effects of this adjustment before reapplying blur if needed.

*   **Shd. Blur** (UI label: "Shd. Blur")
    This setting controls the softness of shadow edges, allowing you to create either sharp, well-defined shadows or softer, more diffused ones. Increasing the value results in blurrier shadow edges, while setting it to 0 produces the sharpest shadows possible. Shadow Blur works in conjunction with the 'Shadow Soften' setting, which allows for additional fine-tuning of shadow softness, especially when Shadow Blur is set to higher values (e.g., around 4.0). For precise adjustments, consider setting Shadow Blur to 0.0 temporarily to observe changes in clarity before reapplying blur. Note: Ambient Occlusion must be enabled for this setting to function properly, as it relies on depth-based lighting calculations.

*   **Shd. Soften** (UI label: "Shd. Soften")
    Controls the softening effect of Sun/Moon shadows. One simple way to set this value for your specific needs is to first set the 'Shd. Blur' value above to around 3.0. Then the slider here to soften the Sun/Moon shadows to your liking. Please note, a value of 0.0 will effectively turn off all Sun/Moon shadows. In addition, this has no effect of shadows the caused by projector lights

*   **Blur Dist.** (UI label: "Blur Dist.")
    Determines the distance from the camera where shadows begin to blur. Lower values apply blur closer to the viewer. Requires Ambient Occlusion to be enabled.

*   **Spot Offset** (UI label: "Spot Offset")
    Adjusts the offset of shadows cast by spotlights to minimize artifacts like shadow 'acne' or unwanted lines on surfaces.

*   **Shd. Bias** (UI label: "Shd. Bias")
    Controls the depth bias applied to shadows to prevent self-shadowing artifacts (known as 'shadow acne'). Lower values create more accurate shadows, while slightly higher values can help reduce flickering or overlapping shadow issues. Adjusting this setting can also help correct shadows that appear to float above surfaces or do not touch the edges of objects properly. Adjust gradually to balance shadow accuracy and artifact prevention.

---

### Ambient Occlusion Settings

*   **Enable Ambient Occlusion (Depth Perception)** (UI label: "Enable Ambient Occlusion (Depth Perception)")
    Ambient Occlusion (AO) simulates the soft shadows that occur in creases, corners, and where objects are close together, enhancing depth and realism by mimicking how ambient light is naturally occluded. While AO works effectively on its own, the 'Effect' and 'AO Soften' settings help fine-tune the intensity and smoothness of the shading. AO contributes to a more realistic image at any resolution, though its subtle details are more noticeable at higher resolutions, such as 2048 pixels and above.

---

### Ambient Occlusion Fine-Tuning

*   **Samples**
    Controls the number of samples used for Screen Space Ambient Occlusion (SSAO). Higher values improve quality but reduce performance.

*   **Scale**
    Controls the size of the sampling area used for Ambient Occlusion. Larger values increase shadow accuracy and detail but may impact performance. Best used with shadow blur adjustments to achieve softer shading effects.

*   **Max Scale**
    Defines the maximum distance over which Ambient Occlusion samples are taken. Higher values improve depth shading across large scenes but may reduce performance. Adjust in conjunction with 'Scale' for optimal results.

*   **Factor** (UI label: "Factor")
    Adjusts the overall strength of the Ambient Occlusion effect. Higher values create darker, more pronounced shadows in creases and corners. Use with caution to avoid unnatural over-darkening.

*   **Irrad. Max** (UI label: "Irrad. Max")
    Sets the maximum brightness limit for irradiance in Ambient Occlusion calculations. Acts as an upper cap to prevent overly bright areas from dominating the AO effect.

*   **Irrad. Scale** (UI label: "Irrad. Scale")
    Controls the scaling of light irradiance within Ambient Occlusion, affecting how light intensity influences shadow darkness. Adjust for balanced lighting in bright scenes.

*   **Effect**
    Controls the intensity of the Ambient Occlusion (AO) darkening effect, which adds subtle shadows in creases, corners, and where objects meet to enhance depth and realism. Lower values create softer, more natural shading that blends seamlessly with the environment, resulting in a realistic look. Higher values produce stronger, more dramatic contrast, which can make the AO effect appear more pronounced but may look unnatural in some lighting conditions. Adjust this setting carefully to avoid overly dark or harsh shadows that can distort the scene's natural lighting. For creative or experimental effects, negative values can be used to invert the shading, creating unusual lighting results. This setting works best when fine-tuned alongside the 'AO Soften' control to balance sharpness and smoothness of the shadows.

*   **AO Soften** (UI label: "AO Soften")
    Adjusts the smoothness of the Ambient Occlusion effect, reducing harsh edges and noise. Works best when combined with 'Shd. Blur' set around 4.0 for balanced softness.