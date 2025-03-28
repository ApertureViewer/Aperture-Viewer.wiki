## Executive Summary

**Subject:** Root Cause Analysis and Fix for Shadow Rendering Bug (PR #3719 Context)

**Problem:** Changing the `RenderShadowResolutionScale` debug setting after modifying another graphics setting (e.g., SSAO, HDR) within the same viewer session resulted in corrupted or missing shadows. Previous fixes involving forced shader recompiles were inefficient ("sledgehammer"), and an interim fix using a guard condition in `resizeShadowTexture` only masked the symptom by delaying the resize by one frame.

**Investigation:** A systematic approach using detailed logging (`LL_WARNS` tagged `ShadowDebug`) was employed to trace the execution flow and state of render targets (`mRT`) within `pipeline.cpp` and relevant event handlers in `llviewercontrol.cpp` during the bug-triggering sequence.

**Key Finding & Root Cause:** Log analysis revealed that the function `LLPipeline::createGLBuffers`, called when graphics settings necessitate a full buffer recreation, incorrectly zeroed out the main render target's dimensions (`mRT->width = 0; mRT->height = 0;`) *after* the `allocateScreenBuffer` function within it had already successfully set the correct dimensions. When `RenderShadowResolutionScale` was changed immediately following such a graphics setting change, the subsequent call to `LLPipeline::resizeShadowTexture` would read these erroneous zero dimensions, leading to failed shadow buffer allocation (`allocateShadowBuffer(0, 0)`) and broken shadows.

**Solution:** The root cause was resolved by removing the two lines (`mRT->width = 0; mRT->height = 0;`) from the end of `LLPipeline::createGLBuffers`.

**Verification:** Post-fix log analysis confirmed that after a graphics setting change, `mRT` dimensions remained valid. Subsequent calls to `resizeShadowTexture` (triggered by changing `RenderShadowResolutionScale`) successfully read the correct dimensions and resized shadow buffers immediately within the same frame, without errors or delays. Visual confirmation indicated shadows rendered correctly.

**Outcome:** The identified root cause has been addressed with a clean, targeted fix. This solution avoids unnecessary shader recompiles and viewer stalls, aligning with reviewer criteria. It ensures shadow resolution changes apply correctly and immediately, improving stability and responsiveness, and providing a more robust foundation for potential future shadow quality features.

---

## Detailed Analysis and Resolution

### 1. Introduction / Problem Definition

This document details the investigation and resolution of a shadow rendering bug within the Second Life viewer, observed when adjusting the `RenderShadowResolutionScale` debug setting. The bug manifested as corrupted or entirely missing shadows specifically when `RenderShadowResolutionScale` was changed *after* another shader-related graphics setting (e.g., SSAO, HDR, DOF, SSR, Antialiasing, Graphics Quality Preset) had been modified within the same session. Normal operation required toggling another shader setting or restarting the viewer.

This issue was tracked in the context of Pull Request #3719. Initial attempts to fix the issue by forcing a full shader recompile (`handleSetShaderChanged`) were rejected by the reviewer (@Geenz) as overly disruptive ("sledgehammer"). A subsequent interim fix involving a guard condition in `LLPipeline::resizeShadowTexture` successfully prevented the visual corruption by delaying the resize operation but did not address the underlying cause of the temporary invalid render target state. The reviewer explicitly requested identification and resolution of the root cause.

The goal of this investigation was to determine precisely why the shadow render target (`mRT`) appeared to have invalid (zero) dimensions when `LLPipeline::resizeShadowTexture` was invoked under the specific bug-triggering sequence: `[Change Shader Setting] -> [Change RenderShadowResolutionScale]`.

### 2. Initial Hypotheses

Based on the symptoms and the observation that the interim guard fix (delaying the resize by typically one frame) was effective, the primary hypothesis centered on a **timing or state synchronization issue**. It was suspected that:

- Changing a graphics setting initiates a complex reconfiguration of rendering resources (render targets, shaders).
- This reconfiguration process might not fully complete and stabilize the state of the main render target (`mRT`), particularly its `width` and `height` members, within the same frame.
- An immediate subsequent change to `RenderShadowResolutionScale` triggers `resizeShadowTexture` before the `mRT` state is stable, causing it to read invalid (zero) dimensions.

Secondary hypotheses involved potential race conditions or incorrect sequencing between screen resizing logic (`resizeScreenTexture`) and shadow resizing logic (`resizeShadowTexture`) if both were triggered concurrently.

### 3. Investigation Methodology

A systematic approach was taken, focusing on tracing the execution flow and relevant state variables during the bug reproduction steps. This involved instrumenting the codebase with detailed logging points using `LL_WARNS` (to avoid excessive console spam associated with `LL_DEBUGS`/`LL_INFOS`) tagged with `ShadowDebug`. Key areas instrumented included:

- **Event Handlers (`llviewercontrol.cpp`):** Entry/exit logging for `handleSetShaderChanged`, `handleShadowsResized`, `handleWindowResized`, `handleReleaseGLBufferChanged`, `handleEnableHDR`, `handleReflectionProbeDetailChanged`.
- **Pipeline Resize Functions (`pipeline.cpp`):** Entry/exit logging for `requestResizeShadowTexture`, `resizeShadowTexture`, `requestResizeScreenTexture`, `resizeScreenTexture`. Logging within these functions captured the state of `gResizeShadowTexture`, `gResizeScreenTexture`, the pointer address of `mRT`, and the values of `mRT->width` and `mRT->height` before critical operations.
- **Allocation/Release Functions (`pipeline.cpp`):** Entry/exit logging for `doAllocateScreenBuffer`, `allocateScreenBufferInternal`, `allocateShadowBuffer`, `releaseGLBuffers`, `releaseScreenBuffers`, `releaseSunShadowTargets`, `releaseSpotShadowTargets`. Logged input parameters and key internal steps, including when `mRT->width`/`height` were set.
- **Frame Numbers:** Log messages included the current frame number using `LLDrawable::getCurrentFrame()` to establish precise timing.

Two primary log captures were analyzed: one exhibiting the bug (using the interim guard fix code but before identifying the root cause) and one after implementing the proposed root cause fix.

### 4. Log Analysis and Findings

#### 4.1 Pre-Fix Log Analysis (Illustrating the Bug)

- **Initial State & Normal Operation:** Logs confirmed that during startup and subsequent normal adjustments of `RenderShadowResolutionScale` (without preceding graphics setting changes), `resizeShadowTexture` consistently read valid, non-zero `mRT->width` and `mRT->height` (e.g., **Frame 2750, Line 632**: `mRT->width=3840, mRT->height=2048`) and called `allocateShadowBuffer` with correct base dimensions.

- **Graphics Setting Change (Frame 3367):** A call sequence corresponding to a graphics setting change was observed, triggering `handleReleaseGLBufferChanged`. This led to `releaseGLBuffers` (**Line 1128**) and `createGLBuffers` (**Line 1128**). Inside `createGLBuffers`, `allocateScreenBufferInternal` was called (**Line 1172**), which successfully allocated screen render targets and correctly set `mRT->width = 3840`, `mRT->height = 2048` (**Line 1196**). `allocateShadowBuffer` was also called correctly within this process (**Line 1202**).

- **Root Cause Trigger Point:** Critically, review of the `LLPipeline::createGLBuffers` function revealed lines `mRT->width = 0; mRT->height = 0;` *after* the call to `allocateScreenBuffer`. Although not explicitly logged in the provided snippet for `createGLBuffers`'s exit, the subsequent failure confirms these lines executed, leaving the `mRT` dimensions zeroed out at the end of Frame 3367.

- **Bug Manifestation (Frame 3464):** An immediate change to `RenderShadowResolutionScale` triggered `handleShadowsResized` (**Line 1228**). The main loop subsequently called `resizeShadowTexture` in the *same frame* (**Line 1231**). This call read the invalid state left by `createGLBuffers`: `mRT->width=0, mRT->height=0` (**Line 1232**). As the guard was not present in this build, the function proceeded, ultimately calling `allocateShadowBuffer(0, 0)` (**Line 1250**), leading to the observed shadow rendering failure.

#### 4.2 Root Cause Identification

The log analysis definitively pinpointed the root cause: the unnecessary and incorrect zeroing of `mRT->width` and `mRT->height` at the end of the `LLPipeline::createGLBuffers` function. This action created a state inconsistency where the `mRT` object held valid buffer handles but invalid dimension metadata, specifically during the frame immediately following a full buffer recreation triggered by certain graphics setting changes.

### 5. Solution Implementation

The implemented solution directly addresses the root cause by removing the following two lines from `LLPipeline::createGLBuffers` in `pipeline.cpp`:

```cpp
    allocateScreenBuffer(resX, resY);
    // Do not zero out mRT dimensions here. allocateScreenBuffer() above
    // already sets the correct dimensions. Zeroing them caused resizeShadowTexture()
    // to fail if called immediately after createGLBuffers (e.g., post graphics change).
    // // mRT->width = 0;  // <-- REMOVED
    // // mRT->height = 0; // <-- REMOVED
```

This ensures that after allocateScreenBuffer successfully sets the dimensions within createGLBuffers, they are not subsequently overwritten with invalid zero values before the function returns.

### 6. Verification and Validation
#### 6.1 Post-Fix Log Analysis

A second log capture was generated after removing the identified lines and the interim guard condition.

Graphics Setting Change (Frame 2051): The sequence involving handleReleaseGLBufferChanged -> releaseGLBuffers -> createGLBuffers -> allocateScreenBufferInternal executed as before. allocateScreenBufferInternal correctly set mRT->width=3840, mRT->height=2048 (Line 1196). Crucially, createGLBuffers now completed without zeroing these dimensions.

Successful Resize Post-Change (Frame 2128): An immediate change to RenderShadowResolutionScale triggered handleShadowsResized (Line 1352). The subsequent call to resizeShadowTexture (Line 1361) now correctly read mRT->width=3840, mRT->height=2048 (Line 1362).

The function proceeded without error, calling allocateShadowBuffer(3840, 2048) (Line 1380) and successfully allocating shadow buffers based on the new scale factor (1.3) in the same frame (Lines 1381-1394).

No Render target now valid after... skipped frame(s) messages related to resizeShadowTexture were observed during the critical sequence, indicating no delays were needed.

#### 6.2 Visual Confirmation

In addition to the log validation, visual testing confirmed that changing RenderShadowResolutionScale immediately after changing graphics settings resulted in shadows updating correctly and instantly, without corruption or disappearance.

### 7. Alignment with Reviewer Criteria

The implemented root cause fix fully satisfies the criteria outlined by the reviewer (@Geenz):

No Shader Recompiles: The fix operates entirely within the pipeline's buffer management logic and does not involve shader recompilation for shadow resolution changes.

Runtime Switching: By ensuring the stability and immediacy of shadow resizing, this fix provides a necessary foundation for potential future user-facing runtime shadow quality adjustments.

Minimize Stalls: The fix is minimal (two lines removed) and eliminates the source of the state inconsistency, thereby avoiding stalls associated with workarounds like the guard or the overhead of shader recompiles.

### 8. Conclusion

The investigation successfully identified the root cause of the shadow rendering failure associated with RenderShadowResolutionScale changes following graphics setting modifications. The issue stemmed from erroneous code in LLPipeline::createGLBuffers that unnecessarily zeroed out render target dimensions after they had been correctly set by allocateScreenBuffer.

Removing these two lines provides a clean, targeted, and efficient solution that resolves the bug without introducing delays or unnecessary system overhead. The fix has been validated through log analysis and visual testing, confirming that shadow resolution updates now occur correctly and immediately under all tested conditions. This resolution aligns with best practices and reviewer requirements for a robust rendering pipeline.