# Troubleshooting

This page provides solutions to common problems you might encounter with Aperture Viewer and answers frequently asked questions. If you don't find a solution here, please see the "Reporting Bugs and Getting Help" section at the bottom of this page.

## Common Issues and Solutions

**Problem: Viewer Crashing on Startup**

*   **Possible Causes:**
    *   **Outdated Graphics Drivers:**  The most common cause.
    *   **System Does Not Meet Minimum Requirements:** Especially the AVX processor requirement or graphics card.
    *   **Corrupted Viewer Settings or Cache:**  Sometimes viewer settings files can become corrupted.
    *   **Conflicting Software:**  Rarely, other software on your system might conflict.

*   **Troubleshooting Steps:**
    1.  **Update Graphics Drivers:**  **This is the most important step.**  Visit the website of your graphics card manufacturer (NVIDIA, AMD, or Intel) and download and install the latest drivers for your specific graphics card and operating system.  **Restart your computer after updating drivers.**
    2.  **Check System Requirements:**  Ensure your computer meets the [System Requirements](LINK_TO_YOUR_DOWNLOAD_INSTALLATION_PAGE_HERE#system-requirements) for Aperture Viewer, especially the AVX processor requirement and graphics card recommendations.
    3.  **Clear Viewer Cache:** Corrupted cache files can cause startup crashes.
        *   **Locate your Viewer Settings Folder:**  The location varies depending on your operating system. Common locations include:
            *   **Windows:** `C:\Users\[YourUsername]\AppData\Roaming\ApertureViewer\`  (Note: `AppData` is often hidden, you may need to enable "Show hidden files and folders" in File Explorer).
        *   **Delete the "cache" folder** within the ApertureViewer settings folder. **Do *not* delete the entire ApertureViewer folder unless instructed to do so by support.**
    4.  **Restart Your Computer:**  A simple restart can often resolve temporary software conflicts.
    5.  **Run as Administrator (Windows - Try as a Test):**  Right-click on `ApertureViewer.exe` and select "Run as administrator."  If this resolves the startup crash, it *might* indicate a permissions issue, but it's generally not recommended to always run as administrator.  This is primarily for testing.
    6.  **Clean Reinstall (Advanced - If other steps fail):** As a last resort, you can try a clean reinstall:
        *   **Delete the entire ApertureViewer installation folder** (if you used "Full Install") or the extracted folder (if using "Extract and Run").
        *   **Delete your Viewer Settings Folder** (as found in step 3a).
        *   **Re-download the latest Aperture Viewer release** from the [Download page](LINK_TO_YOUR_DOWNLOAD_INSTALLATION_PAGE_HERE).
        *   **Reinstall or re-extract** and try launching again.

**Problem: Login Problems - Cannot Connect to Second Life or OpenSim**

*   **Possible Causes:**
    *   **Internet Connection Issues:**  Problem with your internet connection.
    *   **Second Life/OpenSim Grid Outage:**  The Second Life or OpenSim grid itself might be experiencing temporary problems.
    *   **Incorrect Login Credentials:**  Username or password typed incorrectly.
    *   **Firewall or Antivirus Blocking Connection:**  Security software might be blocking the viewer's connection.
    *   **Server-Side Issues:**  Less common, but temporary server-side issues can sometimes prevent login.

*   **Troubleshooting Steps:**
    1.  **Check Your Internet Connection:**  Ensure your internet connection is working properly. Try opening a website in your web browser to confirm.
    2.  **Check Second Life/OpenSim Grid Status:**
        *   **Second Life:** Visit the official Second Life Status Page (usually status.secondlifegrid.net or check the Second Life Community forums) to see if there are any reported outages or issues.
        *   **OpenSim:** Check the status page or community forums for the specific OpenSim grid you are trying to connect to.
    3.  **Verify Login Credentials:**  Double-check that you are typing your Second Life username (or email) and password correctly. **Passwords are case-sensitive.** If you are unsure, try resetting your Second Life password on the Second Life website. For OpenSim, verify your OpenSim username and password are correct for that grid.
    4.  **Restart Your Router/Modem:**  Power cycle your internet router and modem by unplugging them for about 30 seconds, then plugging them back in. Wait for your internet connection to be restored.
    5.  **Temporarily Disable Firewall/Antivirus (For Testing - With Caution):**  **As a temporary test only**, try temporarily disabling your firewall or antivirus software. Then try logging in again. **If this resolves the login problem, you will need to configure your firewall/antivirus to allow ApertureViewer.exe to connect to the internet.**  Consult your firewall/antivirus software's documentation on how to add program exceptions or allow network access. **Remember to re-enable your firewall/antivirus after testing.**
    6.  **Try a Different Region (Second Life):**  If you are trying to log in to a specific region in Second Life and it's failing, try logging in to a different region first (you can sometimes choose a starting region on the login screen or use a "login URI" for a different region). If you can log in to a different region, the original region might be temporarily down.
    7.  **Wait and Try Again Later:**  If all else fails, the Second Life or OpenSim grid might be experiencing temporary server-side issues. Wait for a while (e.g., 30-60 minutes) and try logging in again later.

**Problem: Graphics Glitches, Rendering Issues, or Poor Performance**

*   **Possible Causes:**
    *   **Outdated Graphics Drivers:**  Again, very common.
    *   **Graphics Settings Too High:**  Your graphics settings might be set too high for your graphics card's capabilities.
    *   **Insufficient Graphics Card or System RAM:**  Your computer's hardware might be struggling to run the viewer at the desired settings.
    *   **Conflicts with Other Software or Background Processes:**  Other programs running in the background can sometimes impact performance.
    *   **Crashes Specifically When Taking Snapshots:**  This is often related to pushing graphics settings too high *specifically when taking snapshots*.

*   **Troubleshooting Steps:**
    1.  **Update Graphics Drivers (Again!):**  Yes, outdated graphics drivers are *that* frequent of a cause. Make sure you have the latest drivers.
    2.  **Adjust Graphics Settings:**  Reduce your graphics settings in Aperture Viewer's Preferences (`Edit` -> `Preferences` -> `Graphics` tab).
        *   **Lower Graphics Quality Preset:**  Try selecting a lower "Graphics Quality" preset (e.g., "Low" or "Medium").
        *   **Reduce Rendering Complexity:**  Lower settings like "RenderQuality," "Draw Distance," "Particles," "Shadows," "Atmospheric Shaders," and "Texture Detail." Experiment with lowering these settings one by one to see which have the biggest impact on performance.
        *   **Disable Advanced Lighting Features (Temporarily):**  Try disabling features like "Ambient Occlusion," "Deferred Rendering," and "HDR" (High Dynamic Range) to see if they improve performance.
        *   **Specifically for Snapshot Crashes: Reduce Shadow Resolution and Depth of Field (DOF) Settings:**
            *   **High Shadow Resolution** and **Extreme Depth of Field (DOF)** settings are particularly demanding when taking snapshots, especially at high resolutions.
            *   **Try lowering the "Shadows Detail" setting** in Graphics Preferences (e.g., to "Shadows Off" or a lower resolution like "Low" or "Medium") *before* taking snapshots, especially high-resolution ones.
            *   **If you are using extreme Depth of Field (DOF) in Phototools or graphics settings, try reducing or disabling DOF temporarily** before taking snapshots to see if it prevents crashes.
    3.  **Check System Requirements (Again!):**  Re-verify that your computer meets the [System Requirements](LINK_TO_YOUR_DOWNLOAD_INSTALLATION_PAGE_HERE#system-requirements), especially the graphics card recommendations. If your graphics card is below the recommended level, you may need to run at lower graphics settings.
    4.  **Close Unnecessary Programs:** Close any other programs or applications running on your computer that you are not actively using. This can free up system resources (CPU and RAM) for Aperture Viewer.
    5.  **Restart Viewer and Computer:**  Restarting both Aperture Viewer and your computer can sometimes resolve temporary performance issues.
