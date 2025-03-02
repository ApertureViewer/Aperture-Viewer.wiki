The **Gen (General)** tab in Phototools provides access to overall rendering settings that affect both visual quality and performance in Second Life.

---

### General Render Settings

*   **Draw Dist.** (Draw Distance)
    Sets the maximum distance at which objects are rendered in the scene. Increasing this value allows you to see farther into the environment, enhancing detail in large landscapes or distant objects. However, higher values significantly impact performance, reducing FPS, especially in complex areas. For better performance, use lower values in crowded regions or when using older hardware.

*   **Avi Count** (Avatar Count)
    Controls the maximum number of avatars rendered in the scene. Limiting this number improves performance, especially in crowded events or busy locations. Lower values reduce visual clutter and increase FPS, while higher values allow more avatars to be visible but may slow performance in large gatherings.

*   **Avi Detail** (Avatar Detail)
    Adjusts the level of detail (LOD) for avatars. Higher values improve visual quality, making legacy avatars appear more detailed even at greater distances. Lower values reduce detail to improve performance, which is useful in high-density areas or on lower-end systems. This setting primarily affects legacy (system) avatars. Mesh avatars are less affected by this setting as their detail levels are controlled by their own LOD settings within the mesh and further influenced by the Avatar Complexity settings found in the Graphics panel of the Preferences floater.

*   **Avi Physics** (Avatar Physics)
    Controls the level of detail for avatar physics effects, such as breast physics and other mesh deformation behaviors. Higher values provide smoother, more realistic motion at the cost of performance. Lower values reduce the complexity of physics calculations, improving performance in crowded areas.

*   **Particle Cnt.** (Particle Count)
    Sets the maximum number of particles the viewer will render at once. This affects effects like smoke, fire, magic spells, ropes, chains and particle-based animations. Higher values allow more particles for detailed visual effects but may reduce performance in particle-heavy environments.

*   **Terrain Scale**
    Determines the scaling factor for the default ground (terrain) texture, affecting how stretched or detailed the terrain appears. Higher values create finer, more detailed textures, while lower values reduce detail but can improve performance.

*   **Terrain Qual.** (Terrain Quality)
    Controls the level of detail (LOD) factor for terrain rendering. Higher values provide more detailed terrain, especially at greater distances, enhancing realism. Lower values simplify terrain detail for better performance in large regions.

*   **Object Detail**
    Adjusts the level of detail (LOD) for in-world objects. Higher values maintain high-quality object details even at greater distances but may reduce performance, especially in complex environments. Lower values trigger simpler object models (LODs) sooner, improving FPS but potentially reducing visual fidelity. A value of 4 provides a good balance between performance and visual quality, maintaining detailed objects without excessive resource usage. Values below 4, such as 2, will cause mesh objects to deform noticeably, making them unsuitable for photography or situations where visual accuracy is important.

*   **Flexiprims**
    Controls the level of detail for flexible (flexi) objects like flowing hair, flags, and ropes. Higher values produce smoother, more realistic motion but may affect performance. Lower values simplify movement calculations for faster rendering.

*   **Tree Detail**
    Sets the level of detail (LOD) for trees and other vegetation. Higher values result in more complex, detailed foliage, while lower values simplify tree geometry for improved performance, especially in densely vegetated regions. This setting applies specifically to system (legacy) trees and does not affect non-system or mesh-based trees, which manage their detail through their own LOD settings.

*   **Sky Detail**
    Controls the vertex detail of the Enviroment sky, affecting the smoothness of gradients, cloud shapes, and atmospheric effects. Higher values enhance sky realism but may reduce performance. Lower values improve FPS but may make the sky appear blocky or less detailed.

*   **Sharpening**
    Adjusts the sharpness of the overall image using Contrast-Adaptive Sharpening (CAS). Higher values enhance image clarity by increasing contrast around edges, which can improve visual detail. Excessive sharpening may introduce artifacts or make the image look harsh.

*   **Exposure**
    Controls the overall brightness of the scene, simulating camera exposure settings. Higher values make the image brighter, useful for dark environments, while lower values darken the scene, enhancing contrast in bright areas. Adjust carefully to prevent washed-out highlights or overly dark shadows.

---

### Render Options

*   **Enable Draw Distance** (UI label: "Enable Draw Distance")
    Enables the draw distance limit, restricting how far the viewer will render objects based on the set draw distance. Disabling this will cause the viewer to render objects beyond the defined distance, which can significantly decrease performance in large, detailed environments.

*   **Dynamically adjust level of detail** (UI label: "Dynamically adjust level of detail")
    Allows the viewer to automatically adjust the level of detail (LOD) for objects based on your distance from them. This improves performance by reducing detail for distant objects while maintaining high detail for nearby ones. However, it may cause noticeable reductions in object quality when moving quickly or in large scenes.

*   **Render only Objects visible to the Camera** (UI label: "Render only Objects visible to the Camera")
    Enables occlusion culling, which optimizes performance by rendering only objects within the camera’s field of view and not hidden behind other objects. This can boost performance in complex scenes but may occasionally reduce performance in sparsely populated areas. Toggle this setting to see if it improves performance in your specific environment.

*   **Anisotropic Filtering (texture crispness)** (UI label: "Anisotropic Filtering (texture crispness)")
    Improves the sharpness and clarity of textures viewed at angles, making surfaces like floors, roads, and walls appear crisper. While enhancing visual quality, enabling anisotropic filtering may slightly impact performance, especially on lower-end graphics hardware.

*   **Render Particles Attached to other Avatars** (UI label: "Render Particles Attached to other Avatars")
    Enables the rendering of particle effects that are attached to or emitted from other avatars, such as glow effects, particle trails, or avatar-based visual effects. This also includes particles attached to furniture or objects that avatars are sitting on. Disabling this can improve performance in crowded areas but will hide these particle effects from view.

---

### Anti-aliasing and Texture Settings

*   **Antialiasing Type (Restart)**
    Selects the type of antialiasing used to smooth jagged edges on objects. FXAA (Fast Approximate Antialiasing) is a fast method with moderate quality. SMAA (Subpixel Morphological Antialiasing) offers better edge smoothing with slightly higher performance cost. Changes to this setting may require a viewer restart to take effect on some hardware.

*   **Antialiasing Quality**
    Determines the quality of antialiasing, which smooths the edges of objects. Higher settings reduce jagged edges, providing a cleaner look. On high-end graphics cards, higher values have minimal performance impact. On lower-end systems, higher settings can reduce performance.

*   **Texture Bumpiness**
    Controls the strength and resolution of normal and bump maps, which add texture detail to surfaces without increasing polygon count. Higher settings enhance surface detail, while lower settings improve performance by reducing visual complexity.

*   **Max Texture Resolution**
    Sets the maximum resolution for textures displayed in-world. Higher resolutions (like 2048 px) provide sharper, more detailed images but use more video memory, which can affect performance. Lower settings help conserve memory, reducing the chance of blurry textures due to memory limits.

*   **Avatar Display**
    Controls how avatars are displayed based on complexity and friendship status. 'Limit by Complexity' restricts rendering of avatars above a certain complexity to improve performance. 'Always Show Friends' ensures friends are fully rendered regardless of their complexity. 'Only Show Friends' renders only your friends, hiding other avatars to optimize performance in crowded areas.