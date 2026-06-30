# FortiGuard audit result

## Summary

Technical cleanup completed without intentional visual redesign. Source SVG icon metadata was normalized where needed, hero responsive image candidates were refined, JS layout measurements were reduced, documentation/package metadata were cleaned, mock contacts were made consistent, and a PR quality workflow was added.

## Changed files

- `README.md` - removed public Lighthouse scores and added a clear fictional/demo disclaimer, including non-affiliation and fictional contacts.
- `package.json` - removed npm publishing metadata, moved build-only packages to `devDependencies`, and removed unused `swiper`.
- `package-lock.json` - synchronized after dependency metadata cleanup.
- `.github/workflows/quality.yml` - added non-deploying PR/push quality workflow.
- `config.js` - added the 960px hero responsive image candidate to the existing image generation rule.
- `src/shared/sections/hero.html` - added the 960w hero candidate to AVIF/WebP/PNG `srcset`.
- `src/shared/head/preload.html` - added the 960w AVIF hero candidate to preload metadata.
- `src/assets/images/icons/demo/*.svg` - normalized demo icon `fill`, `stroke`, `stroke-width`, `stroke-linecap`, and `stroke-linejoin` attributes.
- `src/scripts/modules/scrollspy.js` - cached header offset and recreated the observer only when the header measurement changes on resize.
- `src/scripts/modules/header-current-page.js` - cached header height and refreshed it on resize.
- `src/shared/layout/footer.html` - replaced placeholder contact data and kept footer contact variants consistent.
- `src/shared/sections/contacts.html` - updated visible contact email/phone and matching hrefs.
- `src/shared/sections/legal-policy-body.html` - updated legal contact email/phone and matching hrefs.
- `src/shared/sections/legal-terms-body.html` - updated legal contact email/phone and matching hrefs.
- Follow-up: replaced the visible `.invalid` mock email with the more natural `hello@fortiguard.dev` in footer, contacts, and legal source templates.

## Completed tasks

- [x] Checked source SVG icon usage, sprite icons, contact icons, social icons, and decorative icons.
- [x] Normalized demo SVG stroke/fill metadata while preserving the existing 24x24 viewBox and visual style.
- [x] Confirmed decorative SVGs in templates are hidden from screen readers; the meaningful chart SVG keeps `role="img"` and an accessible label.
- [x] Added a 960w hero image candidate and updated preload/srcset references.
- [x] Verified build generated `hero-dashboard-960` AVIF/WebP/PNG from source pipeline.
- [x] Checked forced reflow hotspots and cached safe header measurements.
- [x] Checked CSS build settings; production CSS minification is already enabled through cssnano.
- [x] Removed Lighthouse scores from README.
- [x] Added fictional/demo and non-affiliation README disclaimer.
- [x] Removed package-publishing fields from private package metadata.
- [x] Moved build-only packages to `devDependencies` and synced the lockfile.
- [x] Replaced placeholder/demo-looking contact strings with consistent fictional mock contacts.
- [x] Added a separate quality workflow for PR/push.

## Skipped / not changed

- `public/`, `dist/`, `.cache/`, `node_modules/`, `.idea/`, and `gulp/` were not edited manually.
- No SCSS blocks were removed: no confidently dead source SCSS was found.
- No service worker, cache workaround, async CSS rewrite, critical CSS inline path, image recomposition, or visual redesign was added.
- Contact/social icon set and icon artwork were not replaced.

## Checks

| Command | Result | Notes |
|---|---|---|
| `npm install --package-lock-only --ignore-scripts` | pass | Synced `package-lock.json`; npm reported existing audit advisories. |
| `npm run check` | pass | Ran lint and production build successfully; re-run after visible email follow-up. |
| `npm run build` | pass | Covered by `npm run check`. |

## Performance notes

- Hero image: added a 960w candidate between 768w and 1280w, preserving the 1600w high-DPR/original candidate and existing composition.
- Forced reflow: checked scrollspy, header current-page tracking, header scroll, overlay menu, modal, select, and scroll lock modules. Safe changes were limited to caching header measurements and recalculating them on resize.
- CSS: production build already enables cssnano. Cache warnings on GitHub Pages were intentionally not addressed with cache hacks.

## Notes for reviewer

- Generated `public/` output was produced by the check/build command and is gitignored; source changes are in `src/`, root docs/config/package files, and `.github/workflows`.
- Visible UI email is now `hello@fortiguard.dev`; it remains fictional/mock.
- README keeps the fictional/demo disclaimer and non-affiliation note.
- Mock contacts also use `+7 (495) 204-17-36` and `Москва, ул. Северная, 14, офис 27`.
- `swiper` was removed because no source/config usage was found.
