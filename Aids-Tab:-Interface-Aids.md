## Phototools - Aids Tab: Interface and Debugging Tools

The **Aids (Interface Aids)** tab in Phototools provides a collection of visual debugging and analysis tools, as well as interface enhancements for Second Life.

---

### Interface Aids

*   **Show Bounding Boxes for All Lights in Scene**
    Displays wireframe boxes around all light sources in the scene, helping to visualize the placement and range of lights for debugging or scene setup.

*   **Show Light Radius for Selected Light(s)** 
    Displays the effective radius of selected light sources, allowing you to see how far the light reaches in the scene. Useful for fine-tuning lighting setups.

*   **Show Bounding Boxes for Objects in Scene** 
    Enables wireframe bounding boxes around all objects in the scene. This aids in identifying object boundaries for alignment, scaling, or troubleshooting rendering issues.

*   **Show the Statistics Bar** 
    Displays real-time performance statistics, including frame rate (FPS), network data, and rendering metrics. Useful for monitoring viewer performance and identifying bottlenecks.

*   **Show Detailed Camera Position Data** 
    Displays detailed information about the camera's position, orientation, and movement in the scene. Useful for precise camera work in photography, machinima, or building.

*   **Show Detailed Texture Loading Information**
    Opens the texture console, showing real-time information on how textures are loaded, including their sizes, load times, and memory usage. Helps diagnose texture-related performance issues.

*   **Show RGB-I Color Values Under Cursor** 
    Displays the RGB (Red, Green, Blue) and intensity (I) color values of the pixel directly under your cursor. Useful for color matching, design work, or debugging lighting issues.

*   **Highlight Transparent Objects in Red** (UI label: "Highlight Transparent Objects in Red")
    Highlights transparent objects in red, making them easier to identify. This is especially helpful for locating invisible prims or hidden objects when building or troubleshooting scenes.

*   **Show the Scene as Wireframe** 
    Renders the entire scene in wireframe mode, displaying the underlying geometry of objects without textures or shading. Useful for analyzing object structure, LOD (level of detail), and mesh topology.

*   **Show the HUD attached to Your Avatar**
    Displays all HUD (Heads-Up Display) attachments currently worn by your avatar. Disabling this hides HUDs, which can be useful for reducing screen clutter or improving performance.

*   **Slow-mo Animation - Your Avatar and Viewer** 
    Slows down avatar animations in your viewer, allowing you to observe movement in detail. This setting does not affect how others see your avatar.

*   **Force Appearance Update (Rebake)** 
    Forces the viewer to rebake or refresh your avatar's appearance textures. This can fix issues like blurry skins, clothing not loading properly, or other texture-related problems.

*   **Set Window Viewer Size...** 
    Opens a dialog to set the exact dimensions of your viewer window. Useful for creating screenshots at specific resolutions or for matching window size requirements in machinima.

*   **Show Debug Settings Menu** 
    Opens the debug settings menu, allowing access to advanced viewer settings not available in the standard preferences. Use with caution, as changes can affect performance and stability.

---

### Quick Stats

*   **Quick Stats** 
    Displays real-time system performance statistics to help you gauge the viewer's efficiency. You can expand or collapse individual metrics by clicking their labels. *(Note: Individual stats within this section are described below)*

    *   **Frames Per Second (fps)** 
        Shows how many times per second the screen is refreshed. Higher FPS indicates smoother performance. Typical rates are 12-15 FPS for basic animations, 24 FPS for movies, and 25-30 FPS for television.

    *   **Bandwidth**
        Displays the current data transfer rate between your computer and the virtual world. Higher values indicate active data flow. A consistent 0 Kbps may signal a partial disconnection.

    *   **KTris Drawn per Frame (/fr)** 
        Represents the number of triangles (the basic 3D building block) drawn per frame. A higher count suggests more detailed 3D models are being rendered.

    *   **KTris Drawn per Sec (/sec)** 
        Indicates the total number of triangles drawn every second. This helps measure the overall complexity of the scene being rendered.

    *   **Total Objects** 
        Shows the total number of objects currently visible in the scene, including avatars, prims, terrain patches, and other entities.

    *   **New Objects (/sec)** 
        Displays how many new objects are being loaded into the scene per second, reflecting asset streaming activity.

    *   **Texture Count** 
        Indicates the total number of unique textures currently loaded in the viewer, which impacts video memory usage.