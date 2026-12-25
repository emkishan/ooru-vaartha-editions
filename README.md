# Ooru Vaartha — editions

Published daily editions for the Ooru Vaartha hyperlocal news app
(Telugu + English civic briefs, Visakhapatnam first). Static files only:
the app fetches `manifest.json`, then the locality `index.json`, then
the dated edition JSON. Layout: `<locality>/<yyyy>/<yyyy-mm>/<date>.json`
with brief images under `images/` beside each edition.

Brief images are SVG files wrapping a resized JPEG (base64 data URI) —
a publishing-tool constraint, not a format choice; captions in the
edition JSON say when a photo is representative, and generated images
are labelled illustrations. No source/provenance detail is published
here by design.
