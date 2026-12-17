# Velocity X

A browser-based 3D arcade racing game built with Three.js and Vite.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Deploy

Push to `main`. GitHub Actions builds the app and publishes the generated `dist/` folder to GitHub Pages at `https://hariaahil.github.io/games/`.

In **Settings → Pages → Build and deployment**, the source must be **GitHub Actions**.

## Controls

- **W / ↑** accelerate
- **S / ↓** brake
- **A / ←** steer left
- **D / →** steer right
- **Space** handbrake
- **C** switch chase / cockpit camera
- **Esc** pause

Mobile: use the on-screen steering and throttle controls.

The first release is a playable arcade-racing foundation with a procedural futuristic city, traffic rivals, camera switching, quick race and career progression. Vehicle visuals now include a third-party CC0 GLB asset served from Mint; the city and remaining scene elements are still generated procedurally. The car asset is credited in the source history.
