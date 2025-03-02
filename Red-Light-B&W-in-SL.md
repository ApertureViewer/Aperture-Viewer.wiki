## Red Light B&W in SL

> [!NOTE]
> **Version Notice:** Please be aware that this tutorial was originally created using an earlier version of Phototools. While the core principles and techniques remain highly relevant and effective in newer versions, some interface elements or specific settings might appear slightly different.  An updated version of this tutorial demonstrating the latest Phototools features will be available soon.  The fundamental concepts of red light black and white photography, as outlined here, are timeless and will continue to enhance your virtual photography.

This tutorial will guide you through a unique technique for creating compelling black and white photographs in Second Life.  We will use a specialized windlight setting with **only red light** to pre-visualize luminance values and then convert the image to black and white in post-processing software like Photoshop for optimal results.  This method allows for more predictable and artistic black and white conversions.

[![Black and White Conversion in Photoshop](https://img.youtube.com/vi/NzmxMrWtNuY/0.jpg)](https://www.youtube.com/watch?v=NzmxMrWtNuY)

**(This tutorial is based on a video demonstration. While watching the video is beneficial, this page provides a complete text-based guide for users who prefer written instructions.)**

**Why Use Red Light for Black and White Photography?**

> [!IMPORTANT]
> **Pre-visualize Luminance:**  The key advantage of the red light technique is that it allows you to **pre-visualize the luminance (brightness) values** of your scene as they will appear in the final black and white image, directly in Second Life.

When creating black and white images from color sources, the desaturation process in image editing software determines the grayscale intensity based on the original colors. By lighting your Second Life scene solely with red light, we eliminate color casts and chroma distractions. This allows you to focus purely on **luminance values (brightness and shadows)** in your scene as they will translate directly to your final black and white image.  Using red light pre-visualizes the tonal range you'll have in your final black and white photograph, giving you more control over the outcome.

**Step 1: Setting Up a Red Light Windlight Preset**

We will start by creating a new windlight preset that uses only red light for both ambient and sunlight, and removes sky lighting.

1.  **Set Sky Lighting to Noon:** In your viewer's Windlight settings, first select a standard "Noon" sky preset as a starting point. This provides a neutral base for our adjustments.

2.  **Create a New Sky Preset:** Click the "New Sky Preset" button to create a new, editable windlight preset based on the "Noon" settings.  This will open the Windlight Editor floater.

3.  **Disable Cloud Lighting:**
    *   Navigate to the "Clouds" tab in the Windlight Editor.
    *   Set the "Cloud Light" slider to **zero (0)**. This removes any light contribution from clouds, ensuring only our sun and ambient settings illuminate the scene.

    > [!NOTE]
    > **Eliminate Cloud Light:** Disabling cloud light is crucial to ensure that only your red sun and ambient light sources are influencing the scene's illumination.

4.  **Create a Black Sky:**
    *   Go to the "Haze" tab.
    *   Set "Blur Haze Color" to **white**.
    *   Set "Blue Density" to **black** (and reduce all other color values in "Blue Density" to zero if necessary).
    *   Reduce all values under "Density" (Cloud Density, Detail Density, Distance Density, Density Multiplier) to **zero**.
    *   Increase the "Haze Density" slightly (e.g., to a value of **1** or adjust to taste) to create a completely black sky. This ensures no unwanted sky light affects your scene.

    > [!TIP]
    > **Black Haze for Pure Red Light:** A black haze ensures that no ambient sky color interferes with your pure red lighting setup, giving you cleaner luminance data.

5.  **Set Sunlight to Pure Red:**
    *   Navigate to the "Sun" tab.
    *   In the "Color" section (often labeled "Sun/Moon Color" or similar), set the RGB values as follows:
        *   **Red:** `255` (maximum red value)
        *   **Green:** `0` (zero green value)
        *   **Blue:** `0` (zero blue value)
    *   This creates a pure red sunlight.

6.  **Set Ambient Light to Pure Red:**
    *   Navigate to the "Ambient" tab.
    *   In the "Color" section, set the RGB values to:
        *   **Red:** `255`
        *   **Green:** `0`
        *   **Blue:** `0`
    *   This creates a pure red ambient light.

7.  **Adjust Ambient Light Luminosity:**
    *   The initial pure red ambient light might be too intense.
    *   In the "Ambient" tab, reduce the "Ambient Level" (luminosity) to a more natural-looking level. A starting value of around **13** (as mentioned in the video) can be a good starting point, but adjust to your scene's needs.  Experiment to find a base ambient level that provides a good starting point for shadows and highlights.

8.  **Adjust Sunlight Luminance for Detail:**
    *   Go to the "Sun" tab.
    *   Reduce the "Sun and Moon Color" Luminance (brightness) slider until highlights on your subject's skin or bright areas are no longer "blown out" (losing detail). A value around **15-16** (as mentioned in the video) might be suitable, but fine-tune based on your scene and desired look.  The goal is to retain detail in the bright areas while still having sufficient light.

9.  **Save Your Red Light Preset:** Give your new windlight preset a descriptive name (e.g., "Red Light B&W Base") and save it.

    > [!TIP]
    > **Save Your Preset:** Remember to save your newly created red light windlight preset! This allows you to easily reuse it for future black and white photography sessions and build a library of specialized lighting setups.

**Step 2: Optimizing Ambient Occlusion and Shadows for Red Light**

Ambient occlusion and shadow settings play a crucial role in the depth and realism of your black and white images.

1.  **Ambient Occlusion Settings:**
    *   Navigate to the "Light" tab in Phototools (or your viewer's graphics settings if not using Phototools).
    *   **Set Effect to Negative One:**  Crucially, for red light photography, set the "Ambient Occlusion Effect" slider (or directly input the value if a slider isn't present) to **-1.0** (negative one).  This is a specific trick for red light techniques.

    > [!CAUTION]
    > **Negative Ambient Occlusion - Red Light Specific:** Setting Ambient Occlusion Effect to -1 is a technique specifically for red light black and white photography.  Using this setting for general color photography is **not recommended** and will likely produce undesirable results.

    *   **Avatar Radius:** Set "Avatar Radius" to approximately **8.50** (or 850 if it's a percentage).
    *   **Max Distance:** Set "Max Distance" to **10000**.
    *   **Strength:** Set "Strength" to **250**.
    *   **Bias:**  You can leave "Bias" at a default value (e.g., 0.5) or adjust slightly if needed.

2.  **Shadow Settings:**
    *   In the "Light" tab, locate the shadow settings.
    *   **Shadow Softness:** Reduce "Shadow Softness" to a very low value to create sharper, more defined shadows. Experiment to find the sharpest setting without excessive jaggedness.
    *   **Shadow Resolution:** If your graphics card allows, increase "Shadow Resolution" to **4** for higher quality shadows. If performance is an issue, leave it at **1**.

    > [!NOTE]
    > **Performance vs. Shadow Quality:** Higher Shadow Resolution settings improve shadow quality but increase demands on your graphics card. Adjust this setting based on your system's capabilities.

    *   **Shadow Clarity:** Fine-tune "Shadow Clarity" to further sharpen shadow edges. Observe details like straps or lines on clothing to judge sharpness.
    *   **Shadow Bias:** Adjust "Shadow Bias" to connect shadows more closely to the subject's body, reducing "floating" shadows and improving realism.

> [!NOTE]
> **Shadow Sharpness vs. Jaggedness - Finding the Balance:**  Finding the right balance between shadow sharpness and minimizing jaggedness is key to realistic shadows.  Experiment with "Shadow Softness" and "Shadow Clarity" to achieve the desired look for your scene.

**Step 3: Capturing Your Red Light Image**

Once your windlight and settings are configured, position your camera and subject as desired. Take a snapshot in Second Life.  There is no need for depth of field or other special effects at this stage, as the primary goal is capturing a well-lit base image focusing on luminance for black and white conversion.

**Step 4: Converting to Black and White in Photoshop (or Similar Software)**

1.  **Open Your Snapshot in Photoshop:** Open the Second Life snapshot (the red-lit image) in Adobe Photoshop.

2.  **Add a Black & White Adjustment Layer:** In Photoshop's "Adjustments" panel (or through the "Layer" menu), add a "Black & White" adjustment layer.

3.  **Set Reds Slider to 100:** In the "Properties" panel for the Black & White adjustment layer, locate the color sliders (Reds, Yellows, Greens, Cyans, Blues, Magentas). Set the **"Reds" slider to 100**.  This effectively converts the red-lit image into a grayscale image based solely on the red luminance values captured in Second Life.

    > [!IMPORTANT]
    > **Reds Slider at 100% - The Conversion Key:** Setting the "Reds" slider to 100% in the Black & White adjustment layer is **essential** for a proper conversion. This ensures you are using the luminance information from the red light channel to create your grayscale image.

4.  **(Optional) Histogram Analysis for Luminance Range - Maximizing Tonal Depth:**
    *   Open the "Histogram" panel in Photoshop (Window > Histogram).
    *   Analyze the histogram of your black and white converted image. Ideally, you want the histogram to span the full range of luminance values (from near black to near white - 0 to 255) for maximum tonal depth and detail.

    > [!TIP]
    > **Histogram Check for Full Luminance Range:**  Checking the histogram is a valuable step to ensure you've captured the widest possible tonal range in Second Life, resulting in richer black and white images.

    *   If the histogram doesn't reach the full range (e.g., stops before 255), you can slightly increase the "Sun and Moon Color" Luminance value in your windlight settings in Second Life, retake the snapshot, and re-convert in Photoshop to maximize the luminance range and ensure you are working with the full potential of Second Life's lighting.

**Step 5: Optional Post-Processing Refinements - Fine-Tuning Your Image**

*   **Selective Color Adjustments for Tonal Control:**  For subtle tonal enhancements and nuanced adjustments, you can experiment with "Selective Color" adjustment layers in Photoshop after the initial Black & White conversion.  In particular, gently adjusting the "Blacks," "Neutrals," and "Whites" channels in Selective Color can provide fine-grained control over the shadow, midtone, and highlight areas of your image, offering a non-destructive way to refine the overall tonality. However, for many images created with the red light technique, the initial Black & White conversion provides a strong and balanced base without needing extensive further color adjustments.
*   **Adding Grain for Film Aesthetic:** To enhance the film-like aesthetic and visual texture of your black and white photography, consider adding a subtle amount of grain or noise in Photoshop or other image editing software. This can add a classic, artistic touch to your digital black and white conversions.

**Experiment and Explore - Unleash Your Creative Vision!**

This tutorial provides a robust foundation for creating compelling black and white images using the red light technique. Now, the most exciting part begins! Experiment with different sun positions, ambient light levels, shadow settings, camera angles, and post-processing adjustments to achieve your unique artistic vision. The red light method offers a truly unique and controllable way to approach black and white photography in Second Life, opening up new creative possibilities for your virtual world imagery.

---
**(Remember to ensure the YouTube video is embedded at the top of this page for users who prefer video instruction.)**