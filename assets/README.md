# Assets

This folder holds visual assets for the Study Guide. It is kept separate from
session content so the repo root stays tidy.

## Logo

The current logo is `assets/logo.jpg` (the @AMB mark, 152 KB JPG). It is
referenced from the main `README.md` `<img>` tag and displayed at 180 px wide.

If you replace it, keep the filename `logo.jpg` (lowercase) so the README
reference continues to resolve — case matters on the filesystem GitHub uses.
PNG with a transparent background is also fine; if you switch formats, update
the `<img src="...">` line in `README.md` to match the new extension.

## Other visual assets

If you later add a cover image, brand mark, social-card image, or session
illustrations, keep them here. Suggested naming:

| File | Purpose |
|------|---------|
| `logo.png` | Main study-guide logo (square) |
| `cover.png` | Wide cover/banner (e.g. for social cards) |
| `favicon.png` | Browser-tab icon if you host the repo as a site |

Reference any image from inside session files using a relative path, e.g.
`../assets/cover.png` from a session, or `assets/cover.png` from the README.
