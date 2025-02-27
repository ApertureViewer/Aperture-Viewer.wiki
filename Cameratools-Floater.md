This page describes the **Cameratools floater**, a dedicated panel within Aperture Viewer's Phototools designed for advanced camera control.  Cameratools provides a wide range of options for precisely adjusting your camera position, orientation, zoom, and movement behavior, catering to both mouse-based users and those with 3D mice or joysticks.

## Accessing Cameratools

To open the Cameratools floater:

1.  Open the **Phototools floater** (Tools > Phototools or Ctrl+P).
2.  Click on the **"Cam" tab** in the Phototools tab container.

The Cameratools floater will appear, offering specialized controls for fine-tuning your camera.

[**<< Back to Phototools Guide - Interface and Environment Settings](LINK_TO_PHOTOTOOLS_INTERFACE_PAGE_HERE)**

## Cameratools Interface Overview

The Cameratools floater is organized into a tabbed interface, with settings grouped into logical categories across three tabs:

*   **Cam Controls 1:** Provides quick access buttons for preset camera views, camera modes, and basic zoom/orbit/pan controls.
*   **Cam Controls 2:**  Contains settings related to mouse-based camera movement and additional camera behavior options.
*   **3D Mouse:**  Offers comprehensive configuration options for users with 3D mice or joysticks, allowing for highly customized camera control mappings and sensitivities.

Let's explore each tab and its panels in detail:

## Cam Tab - Cameratools Settings

### Cam Controls 1 Tab

This tab offers a collection of quick-access camera controls and preset views.

*   **Camera Controls Panel:**
    *   **Preset Views (Front View, Side View, Rear View):**  **(Tool Tip: Camera Presets)** - Click these icon buttons to instantly switch to preset camera angles: Front View, Side View, and Rear View.
    *   **Preset Combo Box:** **(Tool Tip: Camera Presets)** -  Allows you to select and load custom camera presets (functionality may be viewer-dependent, verify if Aperture Viewer implements custom camera presets).
    *   **Gear Button (Camera Presets):** **(Tool Tip: Camera Presets)** - May toggle the visibility of the "preset views list" panel (functionality may be viewer-dependent, verify if Aperture Viewer implements this panel toggling).
    *   **Position... Button:** **(Tool Tip: Camera Presets)** - Clicking "Position..." opens the "Advanced Camera Preferences" window, providing access to detailed camera position and angle settings.
    *   **Zoom Controls Panel:**
        *   **Cam Rotate Stick (Joystick Rotate):**  **(Tool Tip: Rotate Camera Around Focus)** - A virtual joystick control for orbiting the camera around the current focus point.
        *   **Roll Left/Right Buttons:** **(Tool Tip: Roll camera Left / Roll camera Right)** - Buttons to roll the camera left or right, tilting the camera view sideways.
        *   **Zoom +/- Buttons:** Buttons with "+" and "-" icons to zoom the camera in and out.
        *   **Zoom Slider Bar:** Controls the zoom level of the camera. **(Tool Tip: This simply moves the camera in and out. NOTE: It does not make the camera ZOOM in RL terms! It has no effect on the FOV. Use the 'View angle' slider for real zooming.)** - Note the tooltip clarifies this is camera *dolly* (moving closer/further) not true zoom (changing FOV).
        *   **Cam Track Stick (Joystick Track):** **(Tool Tip: Move camera up and down, left and right.)** - A virtual joystick control for panning the camera up, down, left, and right.
    *   **Buttons Panel:**
        *   **Presets Button:** **(Tool Tip: Preset Views)** - Toggles visibility of the "preset views list" panel (same functionality as the "Gear Button").
        *   **Pan/Orbit/Zoom Button:** **(Tool Tip: Orbit Zoom Pan)** -  Likely toggles between different camera control modes (Pan, Orbit, Zoom) for the virtual joystick/trackball (functionality may be viewer-dependent, verify if Aperture Viewer implements distinct camera control modes toggled by this button).
        *   **Camera Modes Button:** **(Tool Tip: Camera modes)** - Toggles visibility of the "camera modes list" panel (Object View, Mouselook View buttons).
        *   **Store Current Camera View Button:** **(Tool Tip: Store current camera view)** -  Saves the current camera position and rotation as a stored camera view for later recall.
        *   **Load Stored Camera View Button:** **(Tool Tip: Load stored camera view)** - Loads and applies a previously stored camera view.

### Camera Movement Settings Panel (Cam Controls 1 Tab)

This panel provides sliders and controls to adjust the overall behavior of camera movements.

*   **View angle (Zoom) Slider and "D" Button:** **(Tool Tip: In real world terms this is a Zoom feature. This will change the field of view in your viewer window. It is the same as hitting Ctrl + 0 or Ctrl+8. NOTE: This will not function if you have flycam enabled (3D SpaceNavigator).)** - Controls the camera's view angle, effectively zooming in or out by changing the Field of View (FOV). Use the "D" button to reset to the default value.
*   **Zoom Speed Slider and "D" Button:** **(Tool Tip: Controls how fast/slow the camera will zoom in and out. Higher values produce slower and smother zoom.)** - Adjusts the speed of camera zooming (FOV changes). Higher values create slower, smoother zoom transitions. Use the "D" button to reset to default.
*   **Camera Lag Slider and "D" Button:** **(Tool Tip: Amount camera lags behind avatar motion (0 = none, 30 = avatar velocity).)** - Controls the amount of camera lag or delay in following avatar movements. Higher values increase camera lag for smoother, more cinematic camera motion. Use "D" to reset.
*   **Camera Offset Slider and "D" Button:** **(Tool Tip: Controls how far the camera is offset/distance from the default point of view.)** - Adjusts the distance of the camera from the avatar's default viewpoint. Use "D" to reset.
*   **Cam. Smoothing Slider and "D" Button:** **(Tool Tip: Controls how smoothly the camera starts and stops. Higher values produce smoother (and somewhat slower) movement.)** - Controls camera movement smoothing, affecting how smoothly camera motion starts and stops. Higher values create smoother but potentially slower-feeling camera movement. Use "D" to reset.

### Cam Controls 2 Tab

This tab primarily focuses on mouse-based camera movement and related options.

*   **Mouse Movement Settings Panel:**
    *   **Mouse Sensitivity Slider and "D" Button:** **(Tool Tip: Controls responsiveness of mouse when in mouselook mode.)** - Adjusts mouse sensitivity specifically for mouselook mode. Higher values make mouselook more responsive. Use "D" to reset to default.
    *   **Display avatar & attachments in mouselook Checkbox:** **(Tool Tip: Displays avatar and attachments below neck while in mouselook. Default is OFF.)** - Toggles the visibility of your avatar's body and attachments (below the neck) when in mouselook (first-person) view.
    *   **Smooth Mouselook Movements Checkbox:** **(Tool Tip: Smooths out motion of mouse when in mouselook mode.)** - Enables or disables smoothing of mouse movements in mouselook, potentially creating a less jerky camera motion.

*   **Additional Camera Options Panel:**
    *   **Clicking your avatar keeps camera position Checkbox:** **(Tool Tip: Normally, clicking on your avatar resets the camera position. This option removes this behavior.)** - Prevents the camera from resetting its position when you click on your own avatar.
    *   **Reset camera position after teleport Checkbox:** **(Tool Tip: Normally, the camera position gets reset when teleporting (within a region). This option prevents this behavior.)** - Prevents the camera position from resetting to default after teleporting within a region.
    *   **Allow the camera to move w/o constraints Checkbox:** **(Tool Tip: Ignores the 'push' the simulator applies to your camera to keep it out of objects. REQUIRES RESTART!)** - Disables simulator-imposed camera constraints that prevent the camera from moving inside objects. Requires a viewer restart to take effect.
    *   **Reset camera position on avatar movement Checkbox:** **(Tool Tip: Resets the camera to its default position when you move the avatar)** - Automatically resets the camera to its default position whenever your avatar moves.

### 3D Mouse Tab

This tab provides extensive settings for configuring 3D mice (like 3Dconnexion devices) for camera control.

*   **3D Mouse Settings Panel 1:**
    *   **(Move L/R) Left/Right Slider:** **(Tool Tip: Adjusts the sensitivity of the Left/Right movement. If you find it difficult to move with precision, use lower scale values.)** - Adjusts sensitivity for horizontal (left/right) camera movement via the 3D mouse.
    *   **(Move U/D) Up/Down Slider:** **(Tool Tip: Adjusts the sensitivity of the Up/Down movement. If you find it difficult to move with precision, use lower scale values.)** - Adjusts sensitivity for vertical (up/down) camera movement via the 3D mouse.
    *   **(Move I/O) In/Out Slider:** **(Tool Tip: Adjusts the sensitivity of the In/Out movement. If you find it difficult to move with precision, use lower scale values.)** - Adjusts sensitivity for forward/backward (in/out) camera movement via the 3D mouse (dollying).
    *   **Pitch Slider:** **(Tool Tip: Adjusts the sensitivity of the Pitch movement. If you find it difficult to move with precision, use lower scale values.)** - Adjusts sensitivity for camera pitch (tilt up/down) via the 3D mouse.
    *   **Yaw Slider:** **(Tool Tip: Adjusts the sensitivity of the Yaw movement. If you find it difficult to move with precision, use lower scale values.)** - Adjusts sensitivity for camera yaw (rotation left/right) via the 3D mouse.
    *   **Roll Slider:** **(Tool Tip: Adjusts the sensitivity of the Roll movement. If you find it difficult to move with precision, use lower scale values.)** - Adjusts sensitivity for camera roll (sideways tilt) via the 3D mouse.
    *   **Zoom Speed Slider:** **(Tool Tip: Adjusts the sensitivity of the Zoom speed. If you find it difficult to zoom with precision, use lower scale values.)** - Adjusts zoom speed sensitivity when using the 3D mouse for zooming.
    *   **Feathering Slider:** **(Tool Tip: Setting the slider all the way to the right will make the camera very rigid, giving complete control to the joystick. Setting the slider all the way to the left will make the camera very fluid like the camera weighs a lot; good for fly-by shots, not good for framing.)** - Controls camera "feathering" or inertia for 3D mouse movements. Higher values (right) make camera movement more rigid and responsive; lower values (left) create smoother, more inertia-based movement.

*   **3D Mouse Settings Panel 2:**
    *   **Zoom Axis Mapping Spinner:** **(Tool Tip: Controls which mouse axis the zooming function is mapped to (set to work with).)** -  Determines which 3D mouse axis is mapped to the zoom function. Setting it to "4" enables zoom control via the 3D mouse.
    *   **Enable 3D Mouse Checkbox:** **(Tool Tip: This turns on the 3D Mouse.)** - Enables or disables 3D mouse/joystick support for camera control.
    *   **Enable Zoom Control Checkbox:** **(Tool Tip: In order for the zooming control to work, you must set the 'Zoom Axis Mapping' above to '4'. )** - Enables zoom control via the 3D mouse. Requires "Zoom Axis Mapping" to be set to "4" for zoom to function.
    *   **Enable Auto Leveling Checkbox:** **(Tool Tip: Enable Auto Leveling (Prevents Camera Roll))** - Enables auto-leveling, which keeps the camera horizon level and prevents camera roll.
    *   **Use the 3D Mouse to move the avatar Checkbox:** **(Tool Tip: Use the 3D Mouse to move the avatar)** -  Enables 3D mouse control for avatar movement instead of camera movement.
    *   **Use the 3D Mouse to move objects (building) Checkbox:** **(Tool Tip: Uses the 3D mouse to move objects when building and editing.)** - Enables 3D mouse control for object manipulation during building and editing.

---

**[Continue to Phototools Guide - Lighting and Shadow Settings >](LINK_TO_PHOTOTOOLS_LIGHTING_WIKI_PAGE_HERE)**
**[<< Back to Phototools Guide - Creating and Editing Environment Presets](LINK_TO_PHOTOTOOLS_PRESETS_WIKI_PAGE_HERE)**
**[<< Back to Phototools Guide Table of Contents](LINK_TO_PHOTOTOOLS_MAIN_PAGE_HERE)**
**[<< Back to Home Page](YOUR_WIKI_HOME_PAGE_URL_HERE)**