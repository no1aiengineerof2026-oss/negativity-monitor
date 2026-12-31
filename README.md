 package.json
├── capacitor.config.json
├── www/
│ ├── index.html <-- Your cleaned full Negativity Monitor HTML file
│ ├── manifest.json <-- App name, colors, and icon info for stores
│ ├── sw.js <-- Service worker for offline caching
│ └── icons/
│ └── icon.svg <-- Red STOP sign app icon
└── android/ <-- Auto-generated later by `npx cap add android`
node_modules/
android/app/build/
android/.gradle/
android/local.properties
android/key.properties
*.jks
*.keystore
*.aab
*.apk
*.msix
.DS_Store
package.json
{
 "name": "negativity-monitor",
 "version": "1.0.0",
 "private": true,
 "description": "Flags 'oh my God' and negative talk, buzzard alert, red stop sign, replace it with 
three positives.",
 "scripts": {
 "sync": "npx cap sync android",
 "open:android": "npx cap open android"
 },
 "dependencies": {
 "@capacitor/android": "^7.0.0",
 "@capacitor/core": "^7.0.0"
 },
 "devDependencies": {
 "@capacitor/cli": "^7.0.0"
 }
}
{
 "appId": "com.scarredstars.negativitymonitor",
 "Negativity Buzzard Monitor": "Negativity Monitor",
 "webDir": "www",
 "bundledWebRuntime": false,
 "android": {
 "allowMixedContent": false
 }
}
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
 <rect width="512" height="512" rx="96" fill="#0e5f4a"/>
 <polygon points="176,72 336,72 440,176 440,336 336,440 176,440 72,336 72,176"
 fill="#d92323" stroke="white" stroke-width="14"/>
 <text x="256" y="292" font-family="Arial,sans-serif" font-size="104"
 font-weight="bold" fill="white" text-anchor="middle">STOP</text>
</svg>
{
 "name": "Negativity Monitor",
 "short_name": "Negativity Monitor",
 "description": "Flags 'oh my God' and negative talk. Buzzard alert, red stop sign, replace it with 
three positives.",
 "start_url": "./index.html",
 "scope": "./",
 "display": "standalone",
 "orientation": "portrait",
 "background_color": "#e9f4ef",
 "theme_color": "#0e5f4a",
 "icons": [
 {
 "src": "./icons/icon.svg",
 "sizes": "any",
 "type": "image/svg+xml",
 "purpose": "any maskable"
 }
 ]
}
const CACHE_NAME = "negativity-monitor-v1";
const ASSETS = ["./", "./index.html", "./manifest.json", "./icons/icon.svg"];
self.addEventListener("install", (event) => {
 event.waitUntil(caches.open(CACHE_NAME).then((cache) => cache.addAll(ASSETS)));
 self.skipWaiting();
});
self.addEventListener("activate", (event) => {
 event.waitUntil(
 caches.keys().then((keys) =>
 Promise.all(keys.filter((k) => k !== CACHE_NAME).map((k) => caches.delete(k)))
 )
 );
 self.clients.claim();
});
self.addEventListener("fetch", (event) => {
 event.respondWith(caches.match(event.request).then((cached) => cached || fetch(event.request)));
});
# Privacy Policy — Negativity Monitor
**Effective date:** December 30, 2026
Only two things are ever saved by Negativity Monitor:
1. The flagged moment (the phrase that tripped the monitor, with the time).
2. Your three positives.
Everything else you say is checked in the moment and thrown away — never saved by this app.
The log lives only on your device (localStorage), and you can clear it inside the app at any time.
To turn your voice into words, your phone or browser's own speech-recognition service may process
your voice online. This app itself sends and stores nothing beyond the flagged moments and
positives stored locally on your device.
