# Linux selection and focus-inspector acceptance for Sprints 03–04

This acceptance run exercises the integrated desktop package against a temporary SQLite catalog and a 13-photo JPEG fixture. It is designed for the Linux Xvfb runner and never targets the developer's active display. The fixture includes matching focus-chart frames in positions 11 and 12: one sharp and one Gaussian-blurred. The input driver uses OCR for controls and `xdotool` for deterministic card coordinates because the current gallery cards do not show filename labels, including on hover. A failure retains the screenshots and OCR boxes for diagnosis.

The sequence is: prepare the fixture and package, seed a disposable catalog, start the staged desktop under Xvfb/Openbox, select cards and apply KEEP/REJECT, inspect the blurred and sharp focus-chart frames at the 100% baseline, measure their rendered edge detail, verify the selection returns to the same grid position, then verify the visible KEEP filter, reach the thirteenth photo, close and reopen the package, and check persistent decisions, IDs, counts and unchanged JPEG hashes. SQLite snapshots and OCR output are retained alongside screenshots.

The workflow runs this after building the feature branch package. It requires the selection controls and global decision summary integrated from Sprint 03's counts/UI feature.

## Acceptance assertions

- Two distinct photos on the first 12-photo API page receive KEEP and REJECT, yielding KEEP=1, REJECT=1, UNRATED=11, total=13.
- The KEEP filter shows exactly the kept photo and omits the REJECT photo.
- The next-photo control reaches the catalog identity at the second-page cursor boundary.
- The same decisions, IDs, counts and KEEP result are present after normal close and reopen.
- All 13 source JPEG hashes match the fixture manifest after the run.
- The focus chart has one sharp and one blurred frame; both inspector captures report 100%, and the sharp capture has at least 1.6 times the blurred frame's center-crop edge energy.
- Returning from either inspector retains the same card at its prior grid location and the catalog decision.
- Artifacts include screenshots, OCR box JSON, desktop logs, database snapshots, and a JSON run manifest with the tested source SHA, IDs and source JPEG hashes.

Imported photo IDs are content-derived, so the API cursor's `photo_id` order differs from filenames. The desktop sorts each loaded page by filename descending because the fixture images have no EXIF capture time. The runner reads the first API page from SQLite, mirrors that display sort, and targets cards by their grid position. The second-page assertion derives its expected filename from the catalog cursor order, then checks that the visible UI reaches it.
