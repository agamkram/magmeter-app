# magmeter-app

Web clone of the Expo **Mag Meter** app: live 3-axis magnetometer (µT), baseline, and a green circle that fills **outside → in** as metal gets closer.

## UI (matches Expo app)

- X / Y / Z / Total / Baseline
- Green ring fill from the outside in
- White percentage, red µT delta
- Reset baseline

## Sensor support

| Platform | Live magnetometer |
|----------|-------------------|
| **iPhone Safari / iOS Chrome** | **No** — Web Magnetometer API not available |
| **Some Android Chromium** | Sometimes (HTTPS + permission; may need flags) |
| **Desktop** | Only if the machine has a magnetometer |

On unsupported browsers the page shows a clear error. For reliable readings on iPhone, use the Expo app in `~/mag-meter`.

## Run locally

```bash
cd ~/magmeter-app
python3 -m http.server 8080
```

Open `http://localhost:8080` (sensor APIs generally need a secure context / HTTPS on devices).

## Deploy

Static site: `index.html`, icons, and `manifest.webmanifest`. Host on GitHub Pages, Vercel, Netlify, etc.

## Related

- Native-style mobile version: Expo project `mag-meter` (SDK 54 + `expo-sensors`)
