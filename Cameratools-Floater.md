The Cameratools floater is organized into a tabbed interface, with settings grouped into logical categories across three tabs:

*   **Cam Controls 1:** Provides quick access buttons for preset camera views, camera modes, and basic zoom/orbit/pan controls.
*   **Cam Controls 2:**  Contains settings related to mouse-based camera movement and additional camera behavior options.
*   **3D Mouse:**  Offers comprehensive configuration options for users with 3D mice or joysticks, allowing for highly customized camera control mappings and sensitivities.

Let's explore each tab and its panels in detail:

---


### Camera Controls Panel

*   **Front View** (Button with Icon)
    Front View

*   **Side View** (Button with Icon)
    Side View

*   **Rear View** (Button with Icon)
    Rear View

*   **Preset Views Dropdown** (UI label: "Use preset")
    Use preset

*   **Camera Presets Gear Button** (Icon Button)
    Camera Presets

*   **Position...** (Button)
    Camera Position...

---

### Camera Modes Panel

*   **Object View** (Button with Icon)
    Object View

*   **Mouselook View** (Button with Icon)
    Mouselook View

---

### Zoom Panel

*   **Orbit camera around focus** (Joystick Rotate Area - Left Quadrant)
    Orbit camera around focus

*   **Roll Camera Left** (Button - Left Arrow Icon)
    Roll camera Left

*   **Roll Camera Right** (Button - Right Arrow Icon)
    Roll camera Right

*   **Zoom In** (Button - Plus Icon)
    (No tooltip in XML, but likely function is Zoom In)

*   **Zoom Slider** (Vertical Slider)
    This simply moves the camera in and out. NOTE: It does not make the camera ZOOM in RL terms! It has no effect on the FOV. Use the 'View angle' slider for real zooming.

*   **Zoom Out** (Button - Minus Icon)
    (No tooltip in XML, but likely function is Zoom Out)

*   **Move camera up and down, left and right.** (Joystick Track Area - Right Quadrant)
    Move camera up and down, left and right.


---

### Buttons Panel

*   **Preset Views Button** (Icon Button - Avatar Icon)
    Preset Views

*   **Orbit Zoom Pan Button** (Icon Button - Pan/Orbit Icon)
    Orbit Zoom Pan

*   **Camera Modes Button** (Icon Button - Freecam Icon)
    Camera modes

*   **Store current camera view** (Button - Save Icon)
    Store current camera view

*   **Load stored camera view** (Button - Load Icon)
    Load stored camera view

---

### Camera Movement Settings

*   **Camera Movement Settings**
    Camera Movement Settings (Section Header)


### Zoom Settings 

*   **View angle**
    In real world terms this is a Zoom feature. This will change the field of view in your viewer window. It is the same as hitting Ctrl + 0 or Ctrl+8. NOTE: This will not function if you have flycam enabled (3D SpaceNavigator).

*   **Zoom Speed**
    Controls how fast/slow the camera will zoom in and out. Higher values produce slower and smother zoom.

*   **Camera Lag**
    Amount camera lags behind avatar motion (0 = none, 30 = avatar velocity).

*   **Camera Offset**
    Controls how far the camera is offset/distance from the default point of view.

*   **Cam. Smoothing**
    Controls how smoothly the camera starts and stops. Higher values produce smoother (and somewhat slower) movement.

---

### Mouse Movement Settings

*   **Mouse Movement Settings**
    Mouse Movement Settings (Section Header)

---

### Mouse Movement Settings Controls 

*   **Mouse Sensitivity**
    Controls responsiveness of mouse when in mouselook mode.

*   **Display avatar in mouselook**
    Display avatar and attachments below neck while in mouselook. Default is OFF.

*   **Smooth Mouselook Movements**
    Smooths out motion of mouse when in mouselook mode.

---

### Additional Camera Options Panel

*   **Addtional Camera Options** (Typo in XML: "Addtional")
    Addtional Camera Options (Section Header)

---

### Additional Camera Options Controls 

*   **Clicking your avatar keeps camera position**
    Normally, clicking on your avatar resets the camera position. This option removes this behavior.

*   **Reset camera position after teleport**
    Normally, the camera position gets reset when teleporting (within a region). This option prevents this behavior.

*   **Allow the camera to move w/o constraints**
    Ignores the 'push' the simulator applies to your camera to keep it out of objects. REQUIRES RESTART!

*   **Reset camera position on avatar movement**
    Resets the camera to its default position when you move the avatar.

---

### 3D Mouse Tab

*   **Move L/R**
    Adjusts the sensitivity of the Left/Right movement. If you find it difficult to move with precision, use lower scale values.

*   **Move U/D**
    Adjusts the sensitivity of the Up/Down movement. If you find it difficult to move with precision, use lower scale values.

*   **Move I/O**
    Adjusts the sensitivity of the In/Out movement. If you find it difficult to move with precision, use lower scale values.

*   **Pitch**
    Adjusts the sensitivity of the Pitch movement. If you find it difficult to move with precision, use lower scale values.

*   **Yaw**
    Adjusts the sensitivity of the Yaw movement. If you find it difficult to move with precision, use lower scale values.

*   **Roll**
    Adjusts the sensitivity of the Roll movement. If you find it difficult to move with precision, use lower scale values.

*   **Zoom Speed**
    Adjusts the sensitivity of the Zoom speed. If you find it difficult to zoom with precision, use lower scale values.

*   **Feather** (UI label: "Feather")
    Setting the slider all the way to the right will make the camera very rigid, giving complete control to the joystick. Setting the slider all the way to the left will make the camera very fluid like the camera weighs a lot; good for fly-by shots, not good for framing.

---

### 3D Mouse Tab

*   **Zoom Axis Mapping**
    Controls which mouse axis the zooming function is mapped to (set to work with).

*   **Enable 3D Mouse**
    This turns on the 3D Mouse.

*   **Enable Zoom Control (See Tool Tip!)**
    In order for the zooming control to work, you must set the 'Zoom Axis Mapping' above to '4'.

*   **Enable Auto Leveling (Prevents Camera Roll)**
    (No tooltip in XML)

*   **Use the 3D Mouse to move the avatar**
    (No tooltip in XML)

*   **Use the 3D Mouse to move objects (building)**
    Uses the 3D mouse to move objects when building and editing.

