# App Idea of the Day: Bead Budget
Date: 2026-12-10 (Japan)

## Concept
A browser tool that turns a small image into a counted bead-art grid using only colors the maker has selected from their own supplies.

## Target users
Hobbyists making small fuse-bead designs from their own drawings or photos.

## Problem
An image-to-pattern converter may produce dozens of subtly different colors that the maker does not own. Manually replacing them makes it easy to lose track of how many beads each color requires.

## Core workflow
1. Import an image and choose a small grid size.
2. Define an available palette with color names and representative screen swatches.
3. Preview the reduced pattern and replace individual cells or whole colors.
4. Export a printable grid and counts for gathering supplies.

## MVP features
- Image crop and grid-size preview.
- User-defined palette and automatic nearest-color assignment.
- Cell painting and global color replacement.
- Symbol-labeled print grid with counts per color.

## Build approach
Build a local browser app with canvas-based image sampling, editable grid data, and client-side print export. Keep source images on the device. Start with square grids up to 50 by 50 cells, manual palette entry, and a JSON project backup.

## Validation plan
Recruit eight bead-art hobbyists to convert a small original image, edit the result, and assemble a sample from the printed grid. Record setup effort, corrections, and discrepancies between counts and cells.

## Biggest risk
Screen swatches may resemble real beads poorly, giving an unhelpful pattern despite correct arithmetic. Treat generated colors as suggestions and encourage a small physical sample before committing to the full design.
