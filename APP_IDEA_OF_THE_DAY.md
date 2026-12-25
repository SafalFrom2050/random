# App Idea of the Day: Tap Trail
Date: 2026-12-26 (Japan)

## Concept
A lightweight prototype maker that connects app screenshots with clickable regions, letting a developer test a navigation flow before building every screen.

## Target users
Solo mobile developers and small teams who have screen mockups or screenshots but need a quick way to review a specific journey with another person.

## Problem
A folder of screens shows appearance but leaves reviewers guessing what happens after each tap. Creating a full interactive prototype can be disproportionate when the immediate question is simply whether someone can find a setting, finish onboarding, or return to the previous screen.

## Core workflow
1. Import a small set of screen images and name each screen.
2. Draw a clickable region over a visible control and connect it to another screen.
3. Choose a starting screen and preview the journey.
4. Ask a reviewer to complete a task using the prototype.
5. Export a self-contained walkthrough and revise confusing connections.

## MVP features
- PNG and JPEG screen import with a screen list.
- Rectangular hotspots with names and destination screens.
- A start screen, fixed navigation links, and an explicit back action.
- A preview mode that hides editing controls.
- A downloadable walkthrough plus an editable project backup.

## Hotspot and navigation rules
Require a meaningful hotspot label and a valid destination, or an explicit Back action. Reject overlapping hotspots so a tap cannot have two possible outcomes. Offer a list-based editor for adjusting position and size without dragging, and show the selected region in the canvas.

Keep the screenshot's aspect ratio in the player and apply the same letterboxing transform to the image and hotspot hit areas. Ignore taps outside the image. Give keyboard users a visible focus ring and accessible hotspot labels; the screenshot itself remains a visual mockup rather than a substitute for a fully accessible interface.

A destination link pushes the current screen onto a prototype-specific back stack. Back pops that stack; when empty, it is disabled. Restart returns to the chosen start screen and clears history. Do not rely on browser Back for prototype navigation. Deleting a referenced screen marks its links unresolved and blocks walkthrough export until they are fixed.

A tap outside a hotspot stays on the current screen. Provide an optional "Show clickable areas" hint, disabled at the beginning of a task. Reviewers can request it, but the facilitator records that task as assisted.

## Build approach
Build a desktop web editor with an image canvas and a separate prototype player. Store hotspot coordinates as fractions of image dimensions so links follow the image when scaled. Keep projects on the device and provide export from the start. Support up to 20 screens in the pilot. Forms, scrolling screens, animations, external links, accounts, and analytics are outside the MVP.

## Validation plan
Ask six mobile developers to connect a five-screen settings journey, then have six different reviewers complete two tasks each. Proceed if at least five developers finish the prototype within ten minutes without help and at least ten of twelve reviewer tasks reach their intended destination without hints.

## Biggest risk
A screenshot prototype can look more functional than it is and lead reviewers to blame missing behavior on the proposed app. Show a brief explanation of supported interactions before the task. Use findings to evaluate navigation discoverability, not performance, accessibility compliance, or whether a real form works.
