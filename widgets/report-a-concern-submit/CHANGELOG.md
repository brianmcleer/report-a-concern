# Changelog

Newest first. Every release bumps `manifest.json` and `package.json` together.

## 3.3.2 (2026-12-28)

- Accessibility (WCAG 1.3.1, 2.4.6): the header title is now an `<h1>` (it was a plain `<span>`), so the page has a level 1 heading above the step headings. Size, weight and alignment are unchanged.

## 3.3.1 (2026-12-28)

- Accessibility (WCAG 1.4.3): muted text was `#767676`, which is 4.01:1 on the app background `#f4f0ef` (needs 4.5:1). It is now `#595959` (6.19:1). This covers the step labels, "Search by address", "or use the map" and the hint lines.
- Accessibility (WCAG 2.1 AA): the widget now loads the shared accessibility patch (`src/shared/a11y-patch.ts` 1.0.0) once per page. It corrects markup in Esri's own parts that fails axe 4.10.2 scans and has no setting: the builder Window (`aria-modal` on `role="document"`, dialog named only "Window"), the Views Navigation and Menu widgets (`role="menu"` around a tab list), nested group layers in the layer list (`treegrid` inside `rowgroup`), unnamed dropdown buttons, and Text widgets that scroll with no keyboard access. It does not run in the builder. Set `window.__cgjA11yPatchOff = true` to switch it off. Re-check after each Experience Builder upgrade.
- Fixed: the Next and Review buttons showed the raw text `&rarr;` instead of an arrow, because the strings are rendered as plain text. `nextDetailsRarr`, `nextContactRarr` and `reviewRarr` now hold the arrow character in `default.ts` and in all 39 translation files. Machine translation had mangled the entity in most languages (for example `& rarr;`, `&rrr;`, `( R);`); those leftovers are removed. Two strings that had lost their word (`reviewRarr` in `et` and `sl`) fall back to English. A few others are still only partly translated (for example `reviewRarr` in `es`, `ar`, `cs`, `lt`, `th`) and need a fresh run of exb-i18n-kit.

## 3.3.0 (2026-10-15)

- Added: interface and settings panel strings localized into 39 languages with exb-i18n-kit (`translatedLocales` in `manifest.json`, `src/runtime/translations/*.js`, `src/setting/translations/*.js`, `i18n-t.ts` in each part). The app language drives the widget; English is the fallback. Dates and numbers format in the app locale.
- Changed: `package-lock.json` brought in line with `manifest.json` and `package.json` (it still said 3.1.4).
- Changed: placeholder phone numbers in the settings panel and `config.ts` use the fictional 555 exchange instead of a real local number.

## 3.2.0 (2026-09-25)

- Added: `src/runtime/theme.ts`, the family's shared token reader (byte copy of the reference). `resolveTheme()` in the widget and `panelColors()` in the settings panel now read the same theme paths (primary, surface, background, text, hint, divider, error) with the previous fallbacks; hard-coded hex colors in `widget.tsx` and `setting.tsx` replaced with theme fields where one fits. No visual change on the default theme.
- Added: node test harness. `tests/transpile.js` (syntax and emit of every source file), `tests/validators.test.js`, `tests/profanity.test.js`, `tests/categoryBoundaries.test.js`; `npm test` runs them.
- Changed: the email and phone validators, the profanity filter and `CATEGORY_BOUNDARY_MAP` moved unchanged from `widget.tsx` into `src/runtime/lib/` so they can be unit tested; the widget imports them.
- Accessibility: one visually hidden polite live region at the widget root announces step changes, address search results, copy confirmation and submit results; keyboard focus moves to the step heading on every step change; address suggestions are keyboard operable (Tab, Enter, Space); the photo file inputs are visually hidden instead of `display:none` so they are reachable by keyboard and screen reader; the photo grid is a labelled group; the Search button keeps its accessible name while the spinner shows; Remove photo has a `title`; a visible focus ring for every control and a reduced motion rule now apply to the whole widget, not only the Location step.
- Docs: `docs/handover/` (README, CODE_STRUCTURE, MAINTENANCE, TROUBLESHOOTING), README "Developer checks" section, `AUDIT.md` (playbook audit record).
- Not changed: version numbers. Bump `manifest.json` and `package.json` together at release.

## 3.1.9 (2026-09-25)

- Changed: no built-in default for `commentsTableUrl`; configure it (or add the comments table to the web map) for the status view to show public comments.
- Changed: neutral defaults for the outside-boundary message and header image alt text; placeholders in the settings panel use example values.
- Changed: moved into the report-a-concern mono-repo.

## 3.1.8 (2026-09-18)

- Security: the beacon's session id now falls back to `crypto.getRandomValues` and then to a clock value instead of `Math.random`, which CodeQL flags as insecure randomness (shared beacon 1.1.1). The id only groups one page load's events; it is never a secret or a credential.
- Build: `tsconfig.json` is `jsx: react-jsx` with `jsxImportSource: @emotion/react`, matching the Experience Builder client. ts-loader reads the widget tsconfig, and the previous classic `jsx: react` setting made the settings panel and runtime fail with "Cannot convert undefined or null to object" after a full rebuild. No functional change.

## 3.1.7 (2026-09-18)

- Added: anonymous usage and error telemetry (shared beacon module; off unless the portal publishes an exb-beacon-sink table; telemetry: false in config disables it).

## 3.1.6 (2026-09-17)

- Packaging: the Visual Studio editor shims are no longer in the release zip. `publish.ps1` strips them from a staging copy (`$ReleaseOnlyExclude`) and refuses to zip if any ambient `declare module` of react, jimu or esri survives. The shims stay in the GitHub repo; clone users delete them before building.

## Earlier releases

See the GitHub releases page and the changelog section of the README, if any.
