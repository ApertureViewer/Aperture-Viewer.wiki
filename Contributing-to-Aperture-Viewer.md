# Contributing to Aperture Viewer

First off, thank you for considering contributing to Aperture Viewer! We aim to significantly push the boundaries of visual fidelity and creator workflow efficiency in virtual worlds, and every contribution helps us achieve that goal.

This document provides guidelines for contributing to the Aperture Viewer project, with a primary focus on code contributions. Please read it carefully to ensure a smooth and effective collaboration.

## Table of Contents

*   [Project Vision](#project-vision)
*   [How Can I Contribute?](#how-can-i-contribute)
*   [Getting Started with Code Contributions](#getting-started-with-code-contributions)
    *   [Prerequisites](#prerequisites)
    *   [Forking and Cloning](#forking-and-cloning)
    *   [Branching Strategy](#branching-strategy)
*   [Making Changes (Code Contributions)](#making-changes-code-contributions)
    *   [Coding Conventions](#coding-conventions)
    *   [Commit Message Guidelines (Strictly Enforced)](#commit-message-guidelines-strictly-enforced)
    *   [Local Testing](#local-testing)
*   [Submitting a Pull Request (PR)](#submitting-a-pull-request-pr)
    *   [PR Checklist](#pr-checklist)
    *   [What to Expect After Submitting](#what-to-expect-after-submitting)
*   [Relationship with Upstream (Firestorm)](#relationship-with-upstream-firestorm)
*   [License](#license)
*   [Questions?](#questions)

## Project Vision

Our vision is "Nothing Is Not Possible" – delivering cutting-edge, exclusive visual features and advanced photographic/videographic tools integrated directly into the viewer. We prioritize innovation, visual excellence, performance, and a creator-focused approach.

## How Can I Contribute?

There are many ways you can help Aperture Viewer:

*   **Reporting Bugs:** If you find a bug, please first search our [GitHub Issues](https://github.com/ApertureViewer/Aperture-Viewer/issues) to ensure it hasn't already been reported. If not, [open a new issue](https://github.com/ApertureViewer/Aperture-Viewer/issues/new) using the "Bug report" template if available. Provide a clear title, detailed description, and precise steps to reproduce the issue. Include Aperture Viewer version, OS, graphics card, and screenshots/logs if helpful.
*   **Suggesting Enhancements or New Features:** We welcome ideas! Please check [GitHub Issues](https://github.com/ApertureViewer/Aperture-Viewer/issues) for existing suggestions. If your idea is new, [open a new issue](https://github.com/ApertureViewer/Aperture-Viewer/issues/new) using the "Feature request" template if available. Clearly describe the proposal, its benefits (especially for photography/videomaking, but also general usability), and potential use cases.
*   **Contributing Code:** While the core Aperture Viewer development often emphasizes advancements in visual creation, photography, videomaking, rendering quality, and the Phototools suite, we warmly welcome and encourage code contributions of **all types** that are beneficial to the broader Second Life and OpenSimulator user community. This can include performance improvements, UI/UX refinements, bug fixes, privacy enhancements, or new general-purpose features. If your contribution improves the viewer experience, we're interested! Please see [Getting Started with Code Contributions](#getting-started-with-code-contributions) below for technical guidelines.
*   **Improving Documentation:** Our Wiki needs your help! For details on suggesting documentation changes or reporting errors, please see our [Wiki Contribution Guide](https://github.com/ApertureViewer/Aperture-Viewer/wiki/Contributing-to-the-Wiki) *(Note: Create this page on your Wiki if it doesn't exist, or update the link)*.
*   **Testing and Providing Feedback:** Your feedback, especially on alpha/beta releases, is invaluable. Please submit feedback via [GitHub Issues](https://github.com/ApertureViewer/Aperture-Viewer/issues) or our official community channels.

## Getting Started with Code Contributions

### Prerequisites

*   Familiarity with C++, GLSL shaders, and Git.
*   A working build environment for Second Life viewers (CMake-based). Refer to general Firestorm or Second Life viewer build guides for initial setup if needed. *(Consider linking to a `BUILDING.md` in your repo if you create one with Aperture-specific setup notes).*
*   An IDE or text editor of your choice.

### Forking and Cloning

1.  **Fork** the `ApertureViewer/Aperture-Viewer` repository to your own GitHub account.
2.  **Clone** your fork to your local machine:
    ```bash
    git clone https://github.com/YOUR_USERNAME/Aperture-Viewer.git
    cd Aperture-Viewer
    ```
3.  **Add the upstream repository** to keep your fork synced:
    ```bash
    git remote add upstream https://github.com/ApertureViewer/Aperture-Viewer.git
    ```

### Branching Strategy

*   **ALL Aperture-specific development happens on branches created from `dev`.**
*   Before starting any new work, ensure your local `dev` branch is up-to-date with `upstream/dev`:
    ```bash
    git checkout dev
    git fetch upstream
    git rebase upstream/dev # Preferred to keep history clean, or use 'git merge upstream/dev'
    git push origin dev --force-with-lease # If rebased, otherwise 'git push origin dev'
    ```
    *(Note: `rebase` rewrites history. If you're collaborating on a `dev` branch with others on your fork, coordinate or use `merge`.)*
*   Create a new feature or fix branch from `dev`:
    *   For new features: `git checkout -b feature/your-descriptive-feature-name`
    *   For bug fixes: `git checkout -b fix/issue-number-or-description`
*   **NEVER commit directly to `master` or `dev` in your local repository if you intend to PR from it. Always use a feature/fix branch.** The `master` branch in `ApertureViewer/Aperture-Viewer` is for pristine upstream Firestorm code.

## Making Changes (Code Contributions)

### Coding Conventions

1.  **Aperture Commenting Style (Mandatory for all Aperture-specific code):**
    *   Multi-line Aperture-specific code blocks:
        ```cpp
        // <AP:YOUR_TAG>
        // Your new code or detailed explanation here...
        // ...more lines if needed.
        // </AP:YOUR_TAG>
        ```
        Replace `YOUR_TAG` with your initials or GitHub username (e.g., `<AP:JD>` for John Doe). The project lead uses `<AP:WW>`.
    *   Single-line Aperture-specific changes:
        ```cpp
        int example = oldValue; // <AP:JD/> Changed for new feature X.
        ```
    *   When modifying/replacing existing Firestorm/Linden Lab code, comment out the original within `<FS:YOUR_TAG>...</FS:YOUR_TAG>` blocks:
        ```cpp
        // <FS:JD>
        // original_firestorm_code_line_1();
        // original_firestorm_code_line_2();
        // </FS:JD>
        // <AP:JD>
        my_new_aperture_code();
        // </AP:JD>
        ```
    *   **Rationale:** Clear attribution and differentiation of Aperture code from upstream code is critical for maintainability, understanding, and potential future merges or PRs.
2.  **General Code Style:**
    *   Follow the existing style in the Firestorm codebase (indentation, spacing, naming conventions) for consistency.
    *   When in doubt, prioritize clarity and readability.
    *   For general good practices in viewer development, we also recommend reviewing the [Firestorm Pull Request Guidelines](https://github.com/FirestormViewer/phoenix-firestorm/blob/master/doc/FS_PR_GUIDELINES.md), though Aperture-specific guidelines in *this* document (especially commit messages and Aperture commenting) take precedence.
3.  **File Type Specific Commenting (General Comments):**
    *   `.cpp`, `.h`, `CMakeLists.txt`, `.rc`: Use `//`
    *   `.py`: Use `#`
    *   `.sh`: Use `#`
    *   `.nsi`: Use `;` or `#`

### Commit Message Guidelines (Strictly Enforced)

We require detailed and consistently formatted commit messages. This is crucial for project history, changelog generation, and understanding changes.

**Format:**