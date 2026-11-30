# Linux selection and focus-inspector acceptance for Sprints 03–04

This acceptance run exercises the integrated desktop package against a temporary SQLite catalog and a 13-photo JPEG fixture. It is designed for the Linux Xvfb runner and never targets the developer's active display. The fixture includes matching focus-chart frames in positions 11 and 12: one sharp and one Gaussian-blurred. The input driver uses OCR for controls and `xdotool` for deterministic card coordinates because the current gallery cards do not show filename labels, including on hover. A failure retains the screenshots and OCR boxes for diagnosis.

The sequence is: prepare the fixture and package, seed a disposable catalog, start the staged desktop under Xvfb/Openbox, select cards and apply KEEP/REJECT with mouse and keyboard, inspect the blurred and sharp focus-chart frames at the 100% baseline, measure their rendered edge detail, verify each selection returns to the same grid position, correct an earlier decision, mark the second-page photo KEEP, verify the visible KEEP filter, close and reopen the package, then check persistent decisions, IDs, counts and unchanged JPEG hashes. SQLite snapshots and OCR output are retained alongside screenshots.

The workflow runs this after building the feature branch package. It requires the selection controls and global decision summary integrated from Sprint 03's counts/UI feature.

## Acceptance assertions

- Two distinct first-page photos and the second-page photo are selected by their actual catalog order and identities.
- KEEP on one photo and a keyboard correction from KEEP to REJECT on another yield KEEP=1, REJECT=1, UNRATED=11, total=13.
- After correcting the first decision to REJECT and marking the second-page photo KEEP, the catalog and visible summary have KEEP=1, REJECT=2, UNRATED=10, total=13.
- The KEEP filter shows only the actual second-page photo, identified by its catalog ID.
- The same decisions, IDs, counts and KEEP result are present after normal close and reopen.
- All 13 source JPEG hashes match the fixture manifest after the run.
- The focus chart has one sharp and one blurred frame; both inspector captures report 100%, and the sharp capture has at least 1.6 times the blurred frame's center-crop edge energy.
- Returning from either inspector retains the same card at its prior grid location and the catalog decision.
- Artifacts include screenshots, OCR box JSON, desktop logs, database snapshots, and a JSON run manifest with the tested source SHA, IDs and source JPEG hashes.

Imported photo IDs are content-derived, so the API cursor's `photo_id` order differs from filenames. The desktop sorts each loaded page by filename descending because the fixture images have no EXIF capture time. The runner reads the first API page from SQLite, mirrors that display sort, and targets cards by their grid position. The second-page assertion derives its expected filename from the catalog cursor order, then checks that the visible UI reaches it.
