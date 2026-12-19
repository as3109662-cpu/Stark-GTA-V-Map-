# Ocean Drive — Mobile Build

A mobile-playable mirror of the MIT-licensed [Ocean Drive](https://github.com/StarKnightt/ocean-drive) open world, with the original traffic, sunrise sky/cloud/haze weather, ocean, GLB car models, Mixamo NPCs, vehicles, mission, audio, minimap, and touch controls preserved.

## Play on a phone

Open this URL in Chrome, Edge, or Safari:

**https://raw.githack.com/as3109662-cpu/Stark-GTA-V-Map-/gh-pages/index.html**

For full-screen play, use the browser menu → **Add to Home Screen**. The build includes a web app manifest, app icon, safe-area handling, and landscape full-screen launch.

## Mobile controls

- Left thumb: floating joystick for walking / steering
- Drag anywhere else: look around
- **Jump** button: jump on foot; brake / handbrake in a vehicle
- **Ride / Enter / Exit** button: mount the bike or ATV, or enter / leave a car
- **Camera** button: first-person / third-person, or driver / chase view
- **Radio** button: cycle the car radio stations
- **Mute** button: toggle synthesized audio

Phones automatically use the `low` quality tier. Force a tier with `?quality=low`, `?quality=medium`, or `?quality=high` if needed.

## What is included

- Procedural Art Deco district, beach, ocean, surf, sky, clouds, haze and sunrise lighting
- Moving traffic, parked cars, convertible, beach cruiser, ATV, and drivable traffic cars
- NPC crowd, joggers, cyclists, beach walkers, birds, and exiting drivers
- Synthesized spatial audio, footsteps, waves, gulls, wind, radio, and vehicles
- Mission, minimap, fast travel, day/sunrise look, quality tiers, and touch controls
- Original GLB car and character models in `public/models/`

## Automatic publishing

Every push to `main` runs `.github/workflows/deploy.yml`, builds with Vite, injects the mobile manifest metadata, and publishes `dist/` to the `gh-pages` branch.

## Optional GitHub Pages URL

If you want `https://as3109662-cpu.github.io/Stark-GTA-V-Map-/`, open repository **Settings → Pages**, choose **Deploy from a branch**, and select **gh-pages / (root)**. No rebuild is required.

## Attribution

Original project: [StarKnightt/ocean-drive](https://github.com/StarKnightt/ocean-drive), MIT License. The original `LICENSE`, `README.md`, and `CHANGELOG.md` are preserved in this repository.
