# Star Racer — PWA Package

Files included:
- `index.html` (your game with PWA manifest & service worker hooks)
- `manifest.json` (app name, fullscreen display, colors, icons)
- `sw.js` (offline caching service worker)
- `icon-192.png` & `icon-512.png` (home screen icons)

Note: The HTML pasted in the chat message appeared to be truncated mid-file inside `CAR_SPRITES.turbo911`. Replace `index.html` with your full `Star Racer 4_6.html` file (keeping the `<link rel="manifest" href="manifest.json">` and the service worker registration snippet) before hosting or installing!

## Head tags to keep in `index.html`:
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#bfe6ff">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<link rel="apple-touch-icon" href="icon-192.png">

## Service worker snippet before `</body>`:
<script>
  if ('serviceWorker' in navigator) {
    window.addEventListener('load', () => {
      navigator.serviceWorker.register('./sw.js');
    });
  }
</script>
