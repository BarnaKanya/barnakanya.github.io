# barnakanya.github.io

Link host for the What To Watch iOS app (`tv_tracker`).

- `.well-known/apple-app-site-association` tells iOS that links under
  `/show/` belong to the app (team `EFXD3LSJP8`, bundle
  `com.bluefulmar.tvtracker`), so tapping one opens the app.
- `show/index.html` is the fallback for people without the app: it redirects
  `/show/?id=<tvmaze id>` to that show's TVmaze page.
- `.nojekyll` stops GitHub Pages from skipping the `.well-known` folder.

If the bundle id, team id or link path changes, update the association file
and `lib/services/deep_links.dart` in the app together.
