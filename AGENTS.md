# QRZ profile maintenance

## Project

This repository contains KC0ZPS’s QRZ biography as a standalone HTML page. There is no build system, package manager, or automated test suite.

- `qrz_tabs.html` is the source to publish. Copy its `<style>` element and complete `#kc0zps-bio` block into the QRZ biography HTML editor.
- `qrz_preview.html` is a browser preview of the same profile. Keep its content and styles synchronized with the publishing source; its title and initially selected tab may differ to help review the section being edited.
- `ActivatedStates6.jpg` is the current local activation map: 1200 × 800 pixels, approximately 154 KB, with the title “Activated US States.” Its uploaded URL is `https://cdn-bio.qrz.com/s/kc0zps/ActivatedStates6.jpg`.
- `README.md` provides brief project context.

## Editing conventions

- Keep the profile self-contained in HTML and CSS. Preserve the existing CSS-only tabs without adding JavaScript, frameworks, or build dependencies.
- Scope profile styles beneath `#kc0zps-bio` to avoid affecting the surrounding QRZ page.
- Preserve each tab’s adjacent `input`, `label`, and `section.q-panel` order. The display rules depend on that order. Keep input IDs unique, labels matched to their inputs, and exactly one radio input checked.
- Keep Introduction selected by default in `qrz_tabs.html` unless requested otherwise.
- Follow the existing forest-green, cream, and warm accent palette, typography, cards, and spacing.
- Maintain responsive layouts. The main mobile breakpoint is 700 px; the POTA overview stacks at 900 px. Images should retain their aspect ratio and fit their containers.
- Preserve existing biography facts, callsigns, dates, park identifiers, captions, and links unless the requested change affects them. Do not invent activation history or achievements.
- Keep changes focused; avoid reformatting unrelated compact HTML.

## Images and publishing

- Use local image paths only for previews before upload. Publishing HTML must reference the actual uploaded image URL supplied or verified for that asset; do not guess CDN filenames.
- Preserve source images when available and create separate optimized copies for upload. Choose dimensions and compression to suit the display area while keeping text and map borders legible.
- Preserve state boundaries and highlighted states when editing activation maps. Check the result against the supplied map.
- Provide descriptive alt text. When adding width and height attributes, use the image’s actual dimensions so the browser reserves the correct aspect ratio.
- The normal workflow is to prepare files and previews locally, let the user upload images, then insert the supplied URLs. A local edit does not update the live QRZ biography.
- Leave unrelated files and user changes intact. Do not include `.DS_Store` in commits.

## Validation

- Run `git diff --check` and inspect the diff for unintended changes.
- For HTML changes, check tab input/label relationships, the single default selection, retained sections, and updated image references. Ensure publishing HTML contains no temporary local asset paths.
- For layout changes, inspect the affected tab in a browser at desktop and mobile widths when browser access is available. Check wrapping, image proportions, gallery alignment, and horizontal overflow. External statistics embeds may scroll within their containers.
- If browser access or remote images cannot be checked, report that limitation clearly; do not claim visual verification.
- Do not add a test framework for routine profile edits. Use lightweight checks appropriate to the change.
