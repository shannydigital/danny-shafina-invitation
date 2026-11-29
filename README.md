# Danny & Shafina Invitation

Existing static invitation for jemputan.dannyfitri.uk. GitHub Pages publishes the root of `main`; no build or dependency installation is required.

## Baby-blue update — 29 November 2026

- Baby-blue paper envelope, CSS ivory satin-style background, existing photographic blue/white florals, ribbons and champagne DS seal.
- Retained hinged flap, letter reveal, music playback and original event information/artwork. Artwork is gently desaturated with CSS; original image bytes remain unchanged.
- Removed RSVP dialog, submission code, triggers and standalone rsvp.html. Replaced the combined location/RSVP image with a readable location card, preserving the address and Google Maps URL. The unused original location artwork is retained for archival purposes.
- Mobile navigation uses two rows to keep all six controls visible. Reduced-motion and no-JavaScript fallbacks remain supported.

## Validation

Passed JavaScript syntax and git whitespace checks, local asset existence, absence of RSVP/form submission code, desktop opening/reveal, music playback state, all five section targets, and mobile opening/location navigation at 390px and 360px in Chromium iframe viewports. Inspected both phone layouts visually. Original image and audio files and CNAME were not modified.

Limitations: phone-size checks use Chromium, not physical iPhone Safari or Android devices. Original artwork contains raster text and keeps its original blue hues softened by CSS, rather than exact recoloring of every pixel. External map destination is retained unchanged.

## Deployment and rollback

Review and merge `design/baby-blue-envelope` into `main` to publish through existing GitHub Pages configuration. No hosting migration or configuration change is needed.

Pre-change backup: `backup/pre-baby-blue-20261129`, commit `e67597962a660e185b572cf1073fde117e11abd2`. Revert the merged change to restore the previous production version without rewriting history. No RSVP responses were deleted from Google Forms.
