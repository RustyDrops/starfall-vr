# STARFALL VR

A WebXR space shooter for the Meta Quest 3, built by Meta's Ember 1.1 in Muse Code.

One self-contained HTML file. No build step, no assets to download, everything is in `index.html`: procedural ships, asteroids and textures, and the sound set is embedded in the file.

## Play it

Open the GitHub Pages site for this repo in Quest Browser and tap **Enter VR**.

Or download `index.html` and serve it over HTTPS or localhost (WebXR will not start from a plain local file).

## Controls

- **Quest controllers:** trigger to fire, thumbstick to fly, grip squeeze to barrel roll
- **Desktop:** mouse to steer (click for pointer lock), Space or click to fire, WASD/QE to move, Shift to roll
- **Phone:** drag to steer, tap to fire

## The game

Waves of fighters, bombers and drones, gold rings, and power-ups (twin blasters, shield, repair) from a retro phosphor-green cockpit, STARFALL '86 style. Wingman Pip keeps up a running commentary on the radio line.

## What's new in v9

- Distinct fighter, bomber and drone designs with engine-glow trails, hit flashes, shockwave explosions and shield ripples
- A boss every 5th wave, and kamikaze drones that dive at you
- Between waves, pick 1 of 3 upgrades: fire rate, hull, or pickup magnet (keys 1-3, or squeeze to cycle and trigger to confirm in VR)
- Controller haptics and positional audio: shots, explosions and pickups sound like they come from where they are
- Hi-score saved between sessions, a comfort vignette toggle (off by default), and dynamic resolution in VR to hold frame rate
- Cockpit damage states: sparks and a cracked canopy when your hull runs low

Status: plays in the Quest Browser. Real-headset frame rate and controller feel are still being tested, reports welcome.
