# App Idea of the Day: Frame Ghost
Date: 2026-12-24 (Japan)

## Concept
A simple tabletop stop-motion camera that overlays the previous captured frame on the live preview, helping hobbyists move objects a little at a time and export an ordered image sequence.

## Target users
Adult craft hobbyists and beginner animators making short clips with paper cutouts, toys, or handmade objects on a fixed tabletop setup.

## Problem
Small camera bumps and inconsistent object movement are hard to notice while shooting individual photographs. Switching between the camera and a photo gallery interrupts the process, and manually numbering the resulting images adds cleanup work.

## Core workflow
1. Create a project, choose a camera, and capture a test frame.
2. Set the previous-frame overlay opacity and arrange the scene.
3. Move an object, capture the next frame, and compare it with its predecessor.
4. Preview the sequence at a chosen frame rate and retake mistakes.
5. Export numbered images with a project manifest for use in a video editor.

## MVP features
- Live camera preview with adjustable previous-frame overlay.
- Deliberate single-frame capture and an optional short countdown.
- A frame strip with reorder, replace, and undo.
- Local sequence preview at 6, 12, or 24 frames per second.
- ZIP export containing ordered JPEG frames and a JSON manifest.

## Capture and editing rules
Align the live preview, overlay, and saved frame to the same orientation and aspect ratio. Show the final capture crop in the preview. Mirroring must apply consistently to preview and output, with an explicit setting rather than an unexplained difference.

Use a capture lock while a frame is being saved; repeated taps must not queue extra captures. A countdown can be canceled and must stop when the page is hidden. When the camera is interrupted, return paused and require a fresh test preview before resuming.

Selecting a frame for replacement shows its immediate predecessor as the overlay reference and labels the action "Replace frame" prominently. Preserve the replaced image until undo expires or the project is closed with confirmation. Reordering changes the sequence order, not the underlying frame IDs. Overlay opacity and guides are viewing aids and must never appear in saved photographs.

## Build approach
Build a web app for one tested tablet/browser combination first. Use a camera preview, a canvas overlay, and a local project database. Request camera access only when the user opens capture mode. Save a captured frame before allowing the next capture. Keep automatic object tracking, audio, cloud accounts, generated frames, and direct video encoding outside the MVP.

## Media storage and export design
Store projects, stable frame IDs, image blobs, and sequence order separately. Capture at a fixed project output size chosen during the test frame; support one landscape and one portrait preset initially. Changing the capture camera requires a new alignment check, and changing output dimensions starts a new project.

Set a pilot limit of 120 frames and a 100 MB stored-image budget per project. Display usage and block a capture that would exceed the limit without deleting existing frames. Commit a new image and its sequence reference in one database transaction. If saving fails, keep the preview available for retry and show that the frame has not been added.

Export JPEGs named frame-0001.jpg onward from a frozen sequence snapshot. Include dimensions, chosen playback rate, and the original stable frame IDs in the manifest. Check file counts before offering the ZIP. Treat this ZIP as an export; also support project restore from the app's own manifest and images after validating dimensions, IDs, and order. Restore into a new project, and explain that browser storage can be cleared before users rely on it as their only copy.

## Validation plan
Run six beginner sessions on the supported tablet/browser combination with a fixed camera stand. Each participant builds a 24-frame sequence, replaces a misaligned shot, reorders two frames, and previews the result.

| Check | Method | Pass criterion |
| --- | --- | --- |
| First project | Observe setup through the first five saved frames | At least five participants complete it within five minutes without help |
| Alignment | Capture a stationary grid in both supported orientations | Preview, overlay, and saved image use the same crop and orientation |
| Overlay isolation | Inspect exported frames with opacity set to 100% during capture | No overlay or guide pixels appear in output |
| Capture integrity | Rapidly tap capture, interrupt a countdown, and simulate a save failure | No queued duplicate frames, lost saved frames, or false success state |
| Editing | Replace one frame and undo, then reorder two frames | Images and order match the expected sequence after reopening |
| Export and restore | Export all 24 frames, restore the ZIP, and import into an editor | Frame count, order, dimensions, and content match exactly |

At least five participants must finish the full workflow and choose to make another short sequence. Observe whether the overlay helps them notice misalignment before capture; record task outcomes and voluntary feedback without collecting their photographs.

If the alignment or integrity checks fail, fix capture consistency before adding device support. If setup is slow, simplify project settings and repeat the beginner task. Broaden support only after repeating the technical checks on each additional device/browser combination.

## Biggest risk
A helpful overlay cannot compensate for an unstable camera or shifting focus and exposure. Show a test capture before starting and let users judge its consistency. Evaluate the workflow with a fixed camera support; avoid promising that every browser exposes manual camera controls.
