# AudPlay Audio Editor --- Requirements and Development Specification

**Document purpose:** This is the persistent requirements document for
the AudPlay audio editor. Use it as the source of truth throughout
development. Before starting a new development stage, read this document
from the project's GitHub repository and verify that the proposed work
complies with it.

**Project:** AudPlay --- a standalone, modular, browser-based audio
editor\
**Current test site:** https://audplay.podberimuzyku.ru/\
**Current baseline:** Version 0.1.0

## 1. Core Project Goals

Continue development from the existing working version. Do not start
over and do not rewrite the functioning audio engine without a clear
technical reason.

The current version is a promising first result, but it is not yet the
required final editor. Preserve working features, improve the interface,
restore missing elements, and implement the required editing and musical
tools.

The product must be a **fully functional responsive website** for
Desktop, Laptop, and Mobile. It is not a mobile app, and mobile must not
be treated as a reduced or secondary product.

The previous editor is a functional and visual reference. The new editor
should retain familiar interface elements and workflows while using the
new modular architecture and WaveSurfer-based engine.

## 2. Interface and Visual Requirements

The current visual direction is generally acceptable, but the layout and
interaction model need further work.

-   Restore and retain the **Frequencies** and **Spectrum** windows.
    They were removed without the user's request or approval.
-   Do not remove existing windows, panels, tools, or features at your
    own discretion.
-   Panels and windows must be showable and hideable.
-   The interface must adapt to different screen sizes while keeping
    essential functions accessible.
-   Keep the established visual style consistent. Do not arbitrarily
    redesign individual controls that already fit the agreed design.
-   The editor must remain suitable for embedding in a website page,
    with the website shell (header, navigation, advertisements,
    description, FAQ, and footer) kept separate from the editor itself.

## 3. Timeline

The Timeline must be positioned **above the waveform**.

Provide the following display modes:

-   **Time** --- time displayed in minutes.
-   **Second** --- time displayed in seconds.
-   **Time & Frames** --- time displayed in a video-style time/frame
    format.
-   **Bars & Beats** --- musical bars and beats.

The Timeline must stay synchronized with the actual audio position,
playback cursor, selection, and waveform zoom.

## 4. Mandatory Musical Grid and Snap to Grid

This is a critical requirement.

Displaying Bars & Beats alone is not sufficient. When the musical
Timeline is selected, the waveform area itself must also display a
usable **musical Grid**.

The Grid must be calculated from the current **Tempo (BPM)** and **time
signature**.

Implement all of the following:

1.  Display vertical musical grid lines directly over the waveform area.
2.  Clearly distinguish bar boundaries from beat and subdivision lines.
3.  Allow the user to select the grid subdivision, including at least:
    -   whole-note interval;
    -   half-note interval;
    -   quarter-note interval;
    -   eighth-note interval;
    -   sixteenth-note interval;
    -   other useful musical subdivisions where practical.
4.  Implement **Snap to Grid**.
5.  When Snap is enabled, allow the playback/edit cursor to move and
    snap to musical grid positions.
6.  When Snap is enabled, selection boundaries must also snap to the
    selected grid subdivision.
7.  Allow the user to turn snapping off and work freely.
8.  Keep the Grid correct when waveform zoom, Tempo, or time signature
    changes.
9.  Keep the Grid visually clear without obscuring or making the
    waveform difficult to read.

**Bars & Beats, Tempo, Grid, and Snap to Grid must operate as one
integrated musical editing system.** The Grid is not a decorative
overlay. It is an essential editing tool. Without it, Bars & Beats and
Tempo would be of little practical use.

## 5. Analyzer Windows

Provide an adaptive analyzer area below the waveform.

Required analyzers:

-   Peak Meter
-   Phase Scope
-   Spectroscope
-   Loudness Meter
-   True Peak Meter

Requirements:

-   Each analyzer window can be shown or hidden.
-   If one analyzer is active, it uses the available analyzer area.
-   If two analyzers are active, divide the area evenly between them.
-   When more analyzers are enabled, distribute the available space
    adaptively.
-   Analyzers must respond to the actual audio being played; they must
    not be static visual placeholders.

## 6. File Menu and Web Storage

Review and complete the File menu.

Required functions:

-   Open an audio file.
-   Import MP3, WAV, and FLAC.
-   Insert audio at the cursor position.
-   Export and download the edited result.
-   **Open Web Storage.**
-   **Save Web Storage.**

The two Web Storage commands are mandatory and are missing from the
current version.

Verify export and save options carefully. Do not break existing working
formats or export functionality.

## 7. Selection and Playback

Selection behavior in the current version is not fully correct.

Review and fix:

-   creating and adjusting a selection;
-   selection start, end, and duration;
-   selecting a fragment by double-clicking the waveform;
-   selection interaction with the cursor and markers;
-   selection behavior when waveform zoom changes.

All Playback menu functions must have keyboard shortcuts.

Document the shortcuts and avoid unnecessary conflicts with browser or
operating-system shortcuts.

## 8. Effects

Improve the effects section.

Required:

-   Graphic Equalizer.
-   Parametric Equalizer.
-   Ability to enable and disable an effect.
-   **Preview** --- audition the processing before committing it.
-   Correct processing of the selected audio region when an effect is
    applied to a selection.

The appearance and workflow of the equalizers should be close to the
previous editor's interface.

Do not remove existing effects without the user's prior approval.

## 9. Markers

Improve marker behavior:

-   Fix selecting a region by double-clicking in the marker area.
-   Add a command to delete a marker directly from its properties
    window.
-   Verify marker movement and synchronization with the cursor and
    selection.

## 10. Tools Menu

Add the following mandatory tools:

-   **Tempo** --- detect and/or set the BPM.
-   **Metadata (ID3 Tags)** --- view and edit audio metadata.

Tempo must be connected to the musical Timeline, Bars & Beats, Grid, and
Snap to Grid.

Changing Tempo must correctly recalculate musical grid positions.

## 11. Technical Quality and Regression Prevention

Keep the project modular and preserve the current architecture.

-   Do not turn the project into a monolithic JavaScript file.
-   Do not duplicate existing modules.
-   Inspect current implementations and dependencies before changing a
    feature.
-   Preserve the existing functioning features, including audio import,
    playback, selection, editing, markers, effects, and MP3/WAV export.
-   Test on Desktop, Laptop, and Mobile.
-   Real iPhone testing may be used for additional Safari, Web Audio,
    file-picker, touch, and viewport compatibility checks. It must not
    be the sole product target or the only testing environment.
-   Do not consider a task complete merely because the project builds.
    Verify the actual behavior of the implemented features.

## 12. Development Workflow

Before each development stage:

1.  Read this requirements document from the project's GitHub
    repository.
2.  Review the current project state and the user's latest comments.
3.  Identify the relevant modules and dependencies.
4.  Provide a concise implementation plan.
5.  Implement the changes in the working project.
6.  Test the changes and fix regressions.
7.  Update documentation and prepare a new build.

Also review the user's detailed comments:

https://raw.githubusercontent.com/progmvp/audio-editor.ru/refs/heads/main/Comments_on_the_editor.md

Do not merely describe a plan. Proceed with implementation after
reviewing the current code and requirements.

## 13. User Authorization and Restrictions

-   Do not connect to the user's server.
-   Do not deploy to or modify the test or production websites.
-   Do not modify existing repositories or push changes to GitHub
    without separate explicit authorization.
-   Perform development in your own project workspace.
-   Do not remove functionality or interface elements without the user's
    approval.
-   If a requirement cannot be implemented within the current
    architecture, explain the technical reason and propose a solution
    before removing or weakening any existing feature.

## 14. Delivery Requirements

At the end of the development stage, provide:

-   An updated project archive.
-   A list of changed files.
-   A concise report of implemented features.
-   Test results, including any remaining known limitations.
-   Clear manual deployment instructions for the user.

This document is the persistent requirements baseline. Re-check it
during future development and do not silently omit or reinterpret its
mandatory requirements.
