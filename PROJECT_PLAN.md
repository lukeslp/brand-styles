# Brand Styles Project Notes

## Supported Entry Point

I use `brand-reference.css` as the supported stylesheet for new integrations. `brand-guidelines/style-guide.html` loads it directly and serves as the interactive demo. The repository consists of static CSS, HTML, and inline JavaScript with no build step or configured test runner.

The root Slate modules imported by `index.css` and the numbered `brand-guidelines/01-07-*.css` files remain as legacy references for existing integrations. Their selectors and tokens overlap with the supported stylesheet, so load only one system. Migration requires checking markup and overrides rather than assuming compatibility.

## Cleanup: 2026-12-02

Source: this repository's `brand-reference.css`, `brand-guidelines/style-guide.html`, legacy modules, and Git history.

- Added the MIT license with a 2025-2026 copyright range based on the first commit.
- Added ignore rules for macOS metadata and editor backup/swap files. No tracked junk remained to remove.
- Documented the supported entry point and retained the legacy sources for compatibility.
- Removed the unused commented focus rule and the reference to an absent `styles.css`.
- Changed both demo message renderers to insert typed text with `textContent`.
- Synchronized theme button styling and `aria-pressed` state.
- Scaled the large-text type tokens by 20% so rem-sized headings and controls grow along with body text.
- Removed the Open Dyslexic demo toggle because no font is bundled or loaded. The optional CSS helper remains for integrations that supply the font.
- Replaced blanket accessibility and performance claims with specific behavior and testing limits.

## Review Follow-up: 2026-12-02

I added large-text overrides at the 768px and 480px breakpoints in `brand-reference.css`. The body-level desktop values previously overrode the responsive values inherited from `:root`. Each breakpoint now keeps its normal type scale and enlarges all nine type tokens by 20%. At 480px, the largest heading changes from 2.074rem to 2.4888rem.

I removed the stale uncommitted-status sentence above. The original cleanup is recorded in commit `fadc454`.

## Verification and Remaining Work

The repository has no test runner, type check, or build pipeline. Cleanup verification is performed offline; Google Fonts imports are not fetched. External fonts are third-party resources with separate licenses.

Checks on 2026-12-02 in the local cleanup checkout:

- `node --check /private/tmp/brand-styles-demo.js`: passed for the extracted inline demo script.
- `python3 /private/tmp/verify-brand-styles.py`: passed local HTML/Markdown link and legacy CSS import checks, and extracted the script for syntax checking.
- `node /private/tmp/verify-brand-styles-dom.cjs`: passed simulated DOM checks for literal message rendering, concurrent replies, blank input, click/Enter submission, input clearing, and repeated theme toggles. The check also rejected a version with the unsafe interpolations restored.
- `python3 /private/tmp/verify-brand-styles-css.py`: parsed the changed CSS and inline demo CSS with an already installed parser; confirmed that all nine large-text tokens are 1.2 times their defaults.
- `python3 /private/tmp/verify-brand-styles-responsive.py`: reproduced the responsive scaling failure before the follow-up, then passed source cascade checks for all nine tokens at 320, 479, 480, 481, 767, 768, 769, 1024, and 1440px. These checks cover both sides of each breakpoint and confirm 20% enlargement; they do not measure rendered browser sizes.
- `git diff --check` and `git check-ignore`: passed whitespace and macOS/editor ignore checks.

The verification scripts are temporary local files, not project dependencies. Chrome and the cached headless Chromium browser both failed to launch inside the sandbox; Chromium reported a denied Mach port registration. Rendered font sizes and real browser interaction remain unverified. The DOM simulation does not establish browser or assistive-technology behavior.

Full keyboard, screen-reader, contrast, zoom/reflow, and responsive testing across browsers remains open. No WCAG conformance or performance result is claimed. Legacy stylesheets remain separate and do not inherit fixes made to the supported stylesheet.

## Rollback

The cleanup changes only source and documentation. Revert the cleanup patch to restore the earlier behavior; no generated assets, dependencies, services, or deployment state need restoring. Existing Git history is preserved.

## License

[MIT](LICENSE), copyright (c) 2025-2026 Luke Steuber.
