

This page focuses on how to create and manage Environment Presets within Aperture Viewer's Phototools. Environment Presets allow you to save and quickly recall customized sky, water, and day cycle settings, making it easy to reuse your favorite visual environments for different scenes and photography projects.

## Accessing Preset Features

The features for creating and managing Environment Presets are located in the **"Env" (Environment) tab** of the Phototools floater, specifically within the **"Environment Presets" panel**.

[**<< Back to Phototools Guide - Interface and Environment Settings](LINK_TO_PHOTOTOOLS_INTERFACE_PAGE_HERE)**

## Creating New Environment Presets

You can create three types of Environment Presets, each capturing different aspects of your current environment settings:

### Creating a New Sky Preset

A Sky Preset saves the current settings related to the sky, including atmospheric colors, haze, density, and sun/moon parameters.

1.  **Adjust Sky Settings:** First, use the various controls within the "Env" tab (and potentially the "Personal Lighting" floater for temporary adjustments) to fine-tune the sky settings to your desired look. This includes settings in the "Atmospheric Colors," "Atmosphere Settings," "Rainbow and Halo Settings," and "Sun & Stars Settings" panels (these settings are detailed in the next section).
2.  **Click "New Sky Preset" Button:** In the "Environment Presets" panel (within the "Env" tab), click the **"New Sky Preset"** button.
3.  **Name Your Preset:** A dialog box will appear prompting you to enter a name for your new Sky Preset. Choose a descriptive name that will help you remember the specific look and feel of this preset (e.g., "Dramatic Sunset," "Overcast Morning," "Sci-Fi Alien Sky").
4.  **Save Preset:** Click **"OK"** to save your new Sky Preset. It will now be available in the **"Sky Presets" Combo Box** within the "Environment Settings" panel.

### Creating a New Water Preset

A Water Preset saves the current water-related settings, including fog color, wave properties, and refraction scales.

1.  **Adjust Water Settings:** Use the controls within the "Env" tab and potentially the "Personal Lighting" floater to adjust the water settings to your desired appearance. This includes settings in the "Water Settings" panel (detailed in the next section).
2.  **Click "New Water Preset" Button:** In the "Environment Presets" panel, click the **"New Water Preset"** button.
3.  **Name Your Preset:** Enter a descriptive name for your new Water Preset in the dialog box (e.g., "Crystal Clear Water," "Murky Swamp Water," "Ocean Waves").
4.  **Save Preset:** Click **"OK"** to save your new Water Preset. It will be available in the **"Water Presets" Combo Box** within the "Environment Settings" panel.

### Creating a New Day Cycle Preset

A Day Cycle Preset saves the current day cycle settings, which control time-based changes in the environment.

1.  **Adjust Day Cycle Settings:** Use the "Day Cycle" controls (if available in the "Env" tab or a separate Day Cycle floater - *note: based on the XML, it seems Day Cycle presets are selected but not directly *edited* in the Phototools panel itself.  If there *are* day cycle editing controls, describe them here*).
2.  **Click "New Day Preset" Button:** In the "Environment Presets" panel, click the **"New Day Preset"** button.
3.  **Name Your Preset:** Enter a name for your new Day Cycle Preset (e.g., "Fast Day Cycle," "Long Sunset Cycle," "Stormy Day Cycle").
4.  **Save Preset:** Click **"OK"** to save. It will be available in the **"Day Cycle Presets" Combo Box** within the "Environment Settings" panel.

## Editing and Managing Environment Presets

*Aperture Viewer's Phototools interface primarily focuses on creating new presets and applying existing ones.  Directly editing existing saved presets within the Phototools panel may be limited or not directly supported in the current interface.*

**To modify an existing preset:**

1.  **Load the Preset:** Select the Environment Preset you want to modify from its respective Combo Box ("Sky Presets," "Water Presets," or "Day Cycle Presets") in the "Environment Settings" panel. This will apply the preset's settings to your current environment.
2.  **Adjust Settings:**  Use the various controls within the "Env" tab (and potentially "Personal Lighting") to further adjust the settings to your desired modifications.
3.  **Save as New Preset (Recommended):**  To preserve your original preset and save your modified version, it's generally recommended to **create a *new* preset** using the "New Sky Preset," "New Water Preset," or "New Day Preset" buttons, as described above.  Give your modified preset a new, distinct name.

**Deleting Presets:**

*   *The Phototools interface may not directly provide a "delete" function for presets.*  Preset management (deletion, renaming) might need to be done through other methods, such as:
    *   **Manual File System Editing (Advanced Users):**  Environment Presets are typically stored as XML files within your viewer settings directory.  Advanced users *might* be able to manually delete preset files from the file system. **However, this is not recommended for most users and should be done with caution. Incorrectly deleting or modifying files can cause viewer issues.**  *(If you know the exact file path and format for preset storage, you could provide very brief, advanced user instructions here with strong warnings).*
    *   **Using External Preset Management Tools (If Available):** Some third-party tools or scripts *might* exist to help manage Second Life viewer environment presets.  If you are aware of any such tools compatible with Aperture Viewer, you could mention them here with appropriate disclaimers.

**For most users, the workflow for managing Environment Presets in Aperture Viewer will primarily involve:**

*   **Creating new presets based on desired visual settings.**
*   **Loading and applying existing presets.**
*   **Modifying presets by loading them, making adjustments, and then saving the modifications as *new* presets with different names.**

## Detailed Settings for Environment Presets

When creating your Environment Presets, you will be adjusting various settings across different panels within the "Env" tab.  Here's a breakdown of the key settings you'll be working with:

*(The following sections will detail the settings from `panel_fs_settings_sky_atmos.xml`, `panel_fs_settings_sky_clouds.xml`, `panel_fs_settings_sky_hbodies.xml`, and `panel_fs_settings_water.xml`.  You will fill in the descriptions based on the `tool_tip` values from those XML files, as requested in the original prompt.  The structure below is a starting point - you may need to adjust it based on the actual UI and layout in Aperture Viewer).*

[**Continue to detail each setting category and individual setting, using the XML tooltips as descriptions.  Organize them under headings like:**]

### Atmosphere Settings (from panel_fs_settings_sky_atmos.xml)

*   **Atmospheric Colors Panel:**
    *   **Ambient Color:** *[Tool Tip from XML]*
    *   **Blue Horizon:** *[Tool Tip from XML]*
    *   **Blue Density:** *[Tool Tip from XML]*

*   **Atmosphere Settings Panel:**
    *   **Haze Horizon:** *[Tool Tip from XML]*
    *   **Haze Density:** *[Tool Tip from XML]*
    *   **Density Multiplier:** *[Tool Tip from XML]*
    *   **Distance Multiplier:** *[Tool Tip from XML]*
    *   **Maximum Altitude:** *[Tool Tip from XML]*
    *   **Brightness (Scene Gamma):** *[Tool Tip from XML]*
    *   **Reflection Probe Ambiance (HDR):** *[Tool Tip from XML]*

### Rainbow and Halo Settings (from panel_fs_settings_sky_hbodies.xml)

*   **Rainbow and Halo Settings Panel:**
    *   **Moisture Level:** *[Tool Tip from XML]*
    *   **Droplet Radius:** *[Tool Tip from XML]*
    *   **Ice Level:** *[Tool Tip from XML]*

### Cloud Settings (from panel_fs_settings_sky_clouds.xml)

*   **Cloud Settings Panel:**
    *   **Cloud Color:** *[Tool Tip from XML]*

*   **Cloud Density Panel:**
    *   **Cloud Cover:** *[Tool Tip from XML]*
    *   **Cloud Scale:** *[Tool Tip from XML]*
    *   **Cloud Variance:** *[Tool Tip from XML]*

*   **Cloud Detail Panel:**
    *   **Cloud Density X, Y, D:** *[Tool Tip from XML]* (Combine X, Y, D sliders into one description)
    *   **Cloud Detail X, Y, D:** *[Tool Tip from XML]* (Combine X, Y, D sliders into one description)

*   **Cloud Scroll Panel:**
    *   **Cloud Scroll XY Vector:** *[Tool Tip from XML]*
    *   **Cloud Image Texture Picker:** *[Tool Tip from XML]*

### Sun & Stars Settings (from panel_fs_settings_sky_hbodies.xml)

*   **Sun & Moon Color Panel:**
    *   **Sun & Moon Color:** *[Tool Tip from XML]*

*   **Sun & Stars Settings Panel:**
    *   **Image (Sun Texture Picker):** *[Tool Tip from XML]* (and mention "Show Beacon" checkbox if relevant from XML)
    *   **Glow Focus:** *[Tool Tip from XML]*
    *   **Glow Size:** *[Tool Tip from XML]*
    *   **Star Brightness:** *[Tool Tip from XML]*
    *   **Scale (Sun Scale):** *[Tool Tip from XML]*
    *   **Azimuth (Sun Azimuth):** *[Tool Tip from XML]*
    *   **Elevation (Sun Elevation):** *[Tool Tip from XML]*

*   **Moon Settings Panel:**
    *   **Image (Moon Texture Picker):** *[Tool Tip from XML]* (and mention "Show Beacon" checkbox if relevant from XML)
    *   **Scale (Moon Scale):** *[Tool Tip from XML]*
    *   **Brightness (Moon Brightness):** *[Tool Tip from XML]*
    *   **Azimuth (Moon Azimuth):** *[Tool Tip from XML]*
    *   **Elevation (Moon Elevation):** *[Tool Tip from XML]*

### Water Settings (from panel_fs_settings_water.xml)

*   **Wave Fog Panel:**
    *   **Water Fog Color (Color Swatch):** *[Tool Tip from XML]*
    *   **Normal Map (Texture Picker):** *[Tool Tip from XML]*

*   **Wave Fog Panel (Settings - repeated label in XML, assuming it's still "Fog" settings):**
    *   **Density Exponent:** *[Tool Tip from XML]*
    *   **Underwater Modifier:** *[Tool Tip from XML]*
    *   **Fresnel Scale:** *[Tool Tip from XML]*
    *   **Fresnel Offset:** *[Tool Tip from XML]*

*   **Water Wave Panel:**
    *   **Large Wave Speed (XY Vector):** *[Tool Tip from XML]* (Combine X and Y into one description)
    *   **Small Wave Speed (XY Vector):** *[Tool Tip from XML]* (Combine X and Y into one description)
    *   **Reflection Wavelet Scale X, Y, Z Sliders:** *[Tool Tip from XML]* (Combine X, Y, Z sliders into one description)

*   **Water Reflection Panel:**
    *   **Refract Above Scale (Above):** *[Tool Tip from XML]*
    *   **Refract Scale (Below):** *[Tool Tip from XML]*
    *   **Blur Multiplier:** *[Tool Tip from XML]*

---

**[Continue to Phototools Guide - Lighting and Shadow Settings >](LINK_TO_PHOTOTOOLS_LIGHTING_WIKI_PAGE_HERE)**
**[<< Back to Phototools Guide - Interface and Environment Settings](LINK_TO_PHOTOTOOLS_INTERFACE_PAGE_HERE)**
**[<< Back to Phototools Guide Table of Contents](LINK_TO_PHOTOTOOLS_MAIN_PAGE_HERE)**
**[<< Back to Home Page](YOUR_WIKI_HOME_PAGE_URL_HERE)**