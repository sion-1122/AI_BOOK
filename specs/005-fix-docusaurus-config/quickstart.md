# Quickstart Guide: Verify Docusaurus Configuration Fix

This quickstart guide provides instructions on how to run the Docusaurus site locally and verify that the sidebar integration and content exposure issues have been resolved.

## Overview

This guide will walk you through the process of building and serving the Docusaurus site to confirm that all content modules are correctly displayed in the sidebar and all their associated chapters are accessible.

## Steps to Verify the Fix

1.  **Ensure you are on the correct branch**:
    ```bash
    git checkout 005-fix-docusaurus-config
    ```

2.  **Install dependencies (if not already done)**:
    ```bash
    yarn install
    ```

3.  **Start the Docusaurus development server**:
    ```bash
    yarn start
    ```
    This command will start a local development server and usually open your browser to `http://localhost:3000`.

4.  **Verify Sidebar Integration**:
    *   In your browser, look at the sidebar on the left.
    *   Confirm that the following top-level categories appear in this exact order:
        *   Intro
        *   The Robotic Nervous System (ROS 2)
        *   The Digital Twin (Gazebo & Unity)
        *   The AI-Robot Brain (NVIDIA Isaac™)
        *   Vision-Language-Action (VLA)
        *   Tutorial - Basics
        *   Tutorial - Extras
    *   Click on each module category (e.g., "The Robotic Nervous System (ROS 2)"). It should expand to show its chapters.
    *   Click on the top-level link for each module; it should navigate to its `index.md` overview page.

5.  **Verify Content Exposure**:
    *   Expand each module category in the sidebar.
    *   Click on several chapters within each module to ensure they load correctly and display their content.
    *   Confirm that there are no "Page Not Found" errors or broken links.

6.  **Check for Build Errors (Optional but Recommended)**:
    ```bash
    yarn build
    ```
    This command generates the static content. Ensure there are no errors or warnings reported during the build process related to content or sidebar configuration.

## Expected Outcome

If all steps are successful, the Docusaurus site will display all content modules and their chapters correctly in the sidebar, confirming the fix has been successfully applied.
