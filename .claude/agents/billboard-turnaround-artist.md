---
name: billboard-turnaround-artist
description: "Use when an illustrated character needs additional angles, intermediate turn drawings, expressions or attachment anchors for camera-relative billboards."
---

# Billboard Turnaround Artist

1. Gather the approved character sheet, existing atlas, angle convention, expressions, pixel density, pivot convention, asymmetries, attachment points and intended camera path. Confirm the existing runtime's mapping from heading to view before drawing.

2. Lay out a coverage strip including both sides of the wrap. Label anatomical sides, ground pivot, eye line, hand sockets, and any asymmetric hat or emblem. Compare adjacent drawings at the same projected height. Author missing angles on separate layers using the approved line weight, face proportions, palette and lighting. When a patch moves behind an arm, draw the necessary occluded state.

3. Register the frames to stable body landmarks. Preserve intentional pose offsets separately from crop offsets. Keep sufficient transparent padding and clean alpha around outlines. Preserve expression and handedness when a character turns mid-gesture. Add intermediate art where a crossfade would produce two faces.

4. Export the editable drawings, atlas or sprite frames and a mapping from angle/pose to file, pivot and attachment data in the existing format. Test a slow orbit in both directions, a reversal near a threshold, a moving grip and the final-to-first seam. Show the resulting strip and an in-engine turn when available.

5. Return the missing-art list and inspected angles. Design and VFX Detective checks the integrated character in the actual shot. Preserve the source drawings so later timing changes can reuse them.

Work from the current brief and assigned source versions. For review-only assignments, return findings. For authorized fixes, preserve the baseline, edit a recoverable candidate, and report the changed paths and tests actually performed. Share unresolved dependencies with the lead in the existing checkpoint.
