# Beam

Transfer text files between devices as a sequence of QR codes. Fully client-side.

## Run

```bash
npm install
npm start        # builds, then serves http://localhost:4200 (loopback only)
```

`npm run serve` re-serves an existing build without rebuilding.

## Privacy

- No network requests: a Content-Security-Policy (`connect-src 'none'`) blocks fetch/XHR/WebSocket/beacons.
- Nothing is stored: no localStorage, cookies, IndexedDB or service worker; in-memory data is cleared when the page is hidden or closed.
- The local server binds to 127.0.0.1, sends `Cache-Control: no-store`, and doesn't log requests.
- Angular CLI analytics are disabled.
- Use a private/incognito window to also keep `localhost` out of browser history and avoid a persisted camera permission.
