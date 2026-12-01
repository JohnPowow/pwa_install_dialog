# PWA Install Dialog Test

A standalone page for checking how Microsoft Edge displays a long app name in its native PWA install dialog. No build step or external dependencies are required.

Serve this directory over localhost or HTTPS (for example, run `python3 -m http.server` here), then open it in Edge. When Edge offers the install prompt, use the centered **Install app** button. Otherwise, use the address-bar install icon or **Settings and more > Apps**. The browser may not offer installation if the app is already installed or does not meet its installability criteria.

Record where the ellipsis appears and whether Edge's own “app” suffix remains visible. Compare the result with the expected design rather than assuming either middle or end truncation is correct.
