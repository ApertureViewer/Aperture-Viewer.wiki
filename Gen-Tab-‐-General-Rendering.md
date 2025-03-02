> [!NOTE]
> **Version Notice:** Please be aware that the video tutorial linked to this page was created using an earlier version of Phototools. While the core principles and techniques remain highly relevant and effective in newer versions, some interface elements or specific settings might appear slightly different in the current version of Aperture Viewer. This text-based guide is fully updated to reflect the current features and layout of the **Gen Tab** in the latest Aperture Viewer. An updated video tutorial demonstrating the complete **Gen Tab** functionality is planned for a future release. The fundamental concepts and techniques explained here are timeless and will continue to enhance your virtual photography and videography.


The **Gen (General)** tab in Phototools provides access to overall rendering settings that affect both visual quality and performance in Second Life. These settings allow you to fine-tune your viewing experience, balancing detail and frame rate according to your needs and hardware capabilities.

[![IMAGE_ALT_TEXT](http://img.youtube.com/vi/QwkOWY9JTNc/0.jpg)](https://www.youtube.com/watch?v=QwkOWY9JTNc)


**(This page serves as a text-based guide to the Phototools Gen Tab, based on the video tutorial linked above. While watching the video is recommended, this page provides a comprehensive written reference for users who prefer text-based instructions or need a quick guide.)**

---

### General Render Settings

*   **Draw Dist.** (Draw Distance)
    Sets the maximum distance at which objects are rendered in the scene.

    *   **Tip:** The default draw distance is 256 meters. You can increase it up to 1024 or even 2048 for viewing distant landscapes or lower it to 32 or even 0 to reduce rendering load.

    Increasing this value allows you to see farther into the environment, enhancing detail in large landscapes or distant objects. However, higher values significantly impact performance, reducing FPS, especially in complex areas. For better performance, use lower values in crowded regions or when using older hardware.

    *   **Warning:** Setting a very high draw distance, especially in densely populated or object-rich regions, can cause significant render lag and reduce your frame rate dramatically. Adjust this setting according to your hardware and the complexity of the environment.

*   **Avi Count** (Avatar Count)
    Controls the maximum number of avatars that are fully updated and animated in the scene.

    *   **Note:** This setting does not limit the total number of avatars rendered. It controls how many avatars have their animations and details fully updated. Avatars exceeding this count will still be rendered but may appear less detailed and with less smooth animations.

    Limiting this number improves performance, especially in crowded events or busy locations. Lower values reduce visual clutter and increase FPS, while higher values allow more avatars to be visibly active but may slow performance in large gatherings.

    *   **Tip:** If you are experiencing lag in crowded areas, try lowering the Avatar Count. This can significantly improve performance without completely hiding other avatars.

*   **Avi Detail** (Avatar Detail)
    Adjusts the level of detail (LOD) for avatars.

    *   **Note:** While the slider goes up to 10, even setting it to the maximum value of 10 might not show a dramatically noticeable difference in avatar geometry. However, it can subtly improve the detail of system avatars.

    Higher values improve visual quality, making legacy avatars appear more detailed even at greater distances. Lower values reduce detail to improve performance, which is useful in high-density areas or on lower-end systems. This setting primarily affects legacy (system) avatars. Mesh avatars are less affected by this setting as their detail levels are controlled by their own LOD settings within the mesh and further influenced by the Avatar Complexity settings found in the Graphics panel of the Preferences floater.

    *   **Tip:** The video suggests setting Avatar Detail to the maximum (10) as it has minimal performance impact and can slightly enhance the visual quality of system avatars.

*   **Avi Physics** (Avatar Physics)
    Controls the level of detail for avatar physics effects, such as breast physics and other mesh deformation behaviors.

    *   **Note:** This setting affects physics applied to avatar bodies, particularly areas like the chest and backside, influencing how much "bounce" or "jiggle" is displayed.

    Higher values provide smoother, more realistic motion at the cost of performance. Lower values reduce the complexity of physics calculations, improving performance in crowded areas. Adjust this to your preference based on visual fidelity and performance needs.

*   **Particle Cnt.** (Particle Count)
    Sets the maximum number of particles the viewer will render at once. This affects effects like smoke, fire, magic spells, ropes, chains and particle-based animations.

    *   **Important:** High particle counts can significantly impact performance.

    Higher values allow more particles for detailed visual effects but may reduce performance in particle-heavy environments.

    *   **Tip:** Consider setting Particle Count to zero if you are experiencing lag and don't need to see particle effects, unless specific effects like rain or clouds are important for your scene.

*   **Terrain Scale**
    Determines the scaling factor for the default ground (terrain) texture, affecting how stretched or detailed the terrain appears.

    *   **Note:** The video suggests that the effect of Terrain Scale on texture quality is not very noticeable.

    Higher values create finer, more detailed textures, while lower values reduce detail but can improve performance. The default value is 24, and the video suggests leaving it at this value.

*   **Terrain Qual.** (Terrain Quality)
    Controls the level of detail (LOD) factor for terrain rendering.

    *   **Important:** Terrain Quality has a significant impact on the visual fidelity of terrain, especially mountains and landscapes.

    Higher values provide more detailed terrain, especially at greater distances, enhancing realism. Lower values simplify terrain detail for better performance in large regions.

    *   **Tip:** The default and recommended Terrain Quality is 15. Setting it to lower values like 0 will drastically reduce terrain detail, making mountains appear triangular and less smooth. Raising it to 15 significantly improves terrain visuals without noticeable performance impact, according to the video.

*   **Object Detail**
    Adjusts the level of detail (LOD) for in-world objects, also known as "Level of Detail" or "LOD" bias.

    *   **Important:** Object Detail significantly affects how objects appear at different distances. Lower values cause objects to lose detail and become angular sooner as you move away from them.

    Higher values maintain high-quality object details even at greater distances but may reduce performance, especially in complex environments. Lower values trigger simpler object models (LODs) sooner, improving FPS but potentially reducing visual fidelity. A value of 4 provides a good balance between performance and visual quality, maintaining detailed objects without excessive resource usage. Values below 4, such as 2, will cause mesh objects to deform noticeably, making them unsuitable for photography or situations where visual accuracy is important.

    *   **Tip:** Setting Object Detail to the maximum value of 15 ensures that objects retain their intended shape and detail even at a distance, which is ideal for visual quality and photography, though it might slightly increase render cost without causing noticeable lag according to the video.

*   **Flexiprims**
    Controls the level of detail for flexible (flexi) objects like flowing hair, flags, and ropes.

    *   **Note:** This setting impacts the smoothness of animation for flexi prim objects.

    Higher values produce smoother, more realistic motion but may affect performance. Lower values simplify movement calculations for faster rendering.

    *   **Tip:** According to the video, setting Flexiprims to a higher value like 10 improves the smoothness of flexi prim animations without significant performance impact. Setting it to 0 will stop the animation of flexi prims entirely.

*   **Tree Detail**
    Sets the level of detail (LOD) for trees and other vegetation.

    *   **Note:** The video suggests that the visual difference between low and high Tree Detail settings for system trees is not very significant.

    Higher values result in more complex, detailed foliage, while lower values simplify tree geometry for improved performance, especially in densely vegetated regions. This setting applies specifically to system (legacy) trees and does not affect non-system or mesh-based trees, which manage their detail through their own LOD settings. The video suggests setting it to 15 and leaving it.

*   **Sky Detail**
    Controls the vertex detail of the Environment sky, affecting the smoothness of gradients, cloud shapes, and atmospheric effects, also known as "Windlight Sky Detail".

    *   **Important:** Sky Detail significantly impacts the appearance of the sun and sky gradients. Lower values will make the sun appear less circular and more polygonal.

    Higher values enhance sky realism, making the sun a smooth sphere and improving cloud and atmospheric effects, but may reduce performance. Lower values improve FPS but may make the sky appear blocky or less detailed.

    *   **Tip:** The default Sky Detail is 64. Increasing it to 512 significantly improves the smoothness and realism of the sun and sky without noticeable performance impact, according to the video. 512 is recommended for better visual quality.

*   **Avatar Floor Offset**
    Adjusts the vertical position of your avatar relative to the ground.

    *   **Note:** This setting is useful for correcting your avatar's position if they appear to be floating slightly above or sinking into the ground.

    This is especially useful for ensuring your avatar's feet are correctly placed on the ground, improving visual realism. You might need to adjust this setting occasionally depending on the environment or your avatar's shape.

*   **Sharpening** *(Setting not mentioned in the video)*
    Adjusts the sharpness of the overall image using Contrast-Adaptive Sharpening (CAS). Higher values enhance image clarity by increasing contrast around edges, which can improve visual detail. Excessive sharpening may introduce artifacts or make the image look harsh.

*   **Exposure** *(Setting not mentioned in the video transcript - keeping existing description)*
    Controls the overall brightness of the scene, simulating camera exposure settings. Higher values make the image brighter, useful for dark environments, while lower values darken the scene, enhancing contrast in bright areas. Adjust carefully to prevent washed-out highlights or overly dark shadows.

---

### Render Options

*   **Enable Draw Distance** (UI label: "Enable Draw Distance")
    Enables the draw distance limit, restricting how far the viewer will render objects based on the set draw distance.

    *   **Note:** By default, Draw Distance is enabled.

    Disabling this will cause the viewer to attempt to render all objects in the simulator, regardless of distance, which can significantly decrease performance in large, detailed environments.

    *   **Tip:** Disabling Draw Distance can be used to see objects in neighboring regions, though it may significantly impact performance. It primarily affects terrain rendering across regions.

*   **Dynamically adjust level of detail** (UI label: "Dynamically adjust level of detail") *(Setting not mentioned in the video)*
    Allows the viewer to automatically adjust the level of detail (LOD) for objects based on your distance from them. This improves performance by reducing detail for distant objects while maintaining high detail for nearby ones. However, it may cause noticeable reductions in object quality when moving quickly or in large scenes.

*   **Render only Objects visible to the Camera** (UI label: "Render only Objects visible to the Camera")
    Enables occlusion culling, which optimizes performance by rendering only objects within the camera’s field of view and not hidden behind other objects.

    *   **Note:** This feature is intended to improve performance by not rendering objects behind the camera or occluded by other objects.

    This can boost performance in complex scenes but may occasionally reduce performance in sparsely populated areas. Toggle this setting to see if it improves performance in your specific environment. The video suggests experimenting with this setting to see if it benefits your specific hardware setup.

*   **Anisotropic Filtering (texture crispness)** (UI label: "Anisotropic Filtering (texture crispness)")
    Improves the sharpness and clarity of textures viewed at angles, making surfaces like floors, roads, and walls appear crisper.

    *   **Note:** Anisotropic Filtering enhances texture quality, particularly for surfaces viewed at oblique angles.

    While enhancing visual quality, enabling anisotropic filtering may slightly impact performance, especially on lower-end graphics hardware. The video recommends leaving this enabled as it improves texture crispness without significantly affecting render lag.

*   **Render Particles Attached to other Avatars** (UI label: "Render Particles Attached to other Avatars")
    Enables the rendering of particle effects that are attached to or emitted from other avatars, such as glow effects, particle trails, or avatar-based visual effects. This also includes particles attached to furniture or objects that avatars are sitting on.

    *   **Tip:** Disabling "Render Particles Attached to other Avatars" can be helpful in reducing lag caused by particle-heavy avatars, especially in crowded sims.

    Disabling this can improve performance in crowded areas but will hide these particle effects from view. This can be useful if you are experiencing lag due to excessive particles from other avatars.

---

### Anti-aliasing and Texture Settings

*   **Antialiasing Type (Restart)** *(Setting not mentioned in the video transcript - keeping existing description)*
    Selects the type of antialiasing used to smooth jagged edges on objects. FXAA (Fast Approximate Antialiasing) is a fast method with moderate quality. SMAA (Subpixel Morphological Antialiasing) offers better edge smoothing with slightly higher performance cost. Changes to this setting may require a viewer restart to take effect on some hardware.

*   **Antialiasing Quality** *(Setting not mentioned in the video)*
    Determines the quality of antialiasing, which smooths the edges of objects. Higher settings reduce jagged edges, providing a cleaner look. On high-end graphics cards, higher values have minimal performance impact. On lower-end systems, higher settings can reduce performance. The video recommends setting Antialiasing Quality to 16 on newer graphics cards for better line quality.

*   **Texture Bumpiness**
    Controls the strength and resolution of normal and bump maps, which add texture detail to surfaces without increasing polygon count.

    *   **Note:** Texture Bumpiness affects the perceived roughness and detail of textures that have bump mapping enabled.

    Higher settings enhance surface detail, making bumpy textures appear more pronounced and rough, while lower settings improve performance by reducing visual complexity, making textures appear smoother.

    *   **Tip:** You can adjust Texture Bumpiness to achieve different visual effects, from very smooth to very rough textures. Experiment with different levels depending on the desired look and the specific textures in your scene. The video demonstrates how adjusting this setting from "Very Weak" to "Rough" changes the appearance of a bumpy texture dramatically.

*   **Max Texture Resolution** *(Setting not mentioned in the video)*
    Sets the maximum resolution for textures displayed in-world. Higher resolutions (like 2048 px) provide sharper, more detailed images but use more video memory, which can affect performance. Lower settings help conserve memory, reducing the chance of blurry textures due to memory limits.

*   **Avatar Display** *(Setting not mentioned in the video)*
    Controls how avatars are displayed based on complexity and friendship status. 'Limit by Complexity' restricts rendering of avatars above a certain complexity to improve performance. 'Always Show Friends' ensures friends are fully rendered regardless of their complexity. 'Only Show Friends' renders only your friends, hiding other avatars to optimize performance in crowded areas.
