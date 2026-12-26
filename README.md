# TENNIS ASSAULT

**Gladiator Cannon Defense**

A pseudo-3D arena shooter inspired by American Gladiators' Assault event. You operate a tennis ball cannon from a fixed platform while waves of contestants charge through a metal-cage battleground to take you down. Survive all 12 waves to become the Arena Champion.

## Play

Open `tennis_assault.html` in any modern browser. No install, no dependencies, no build step — it's a single self-contained HTML file.

Or host it anywhere that serves static files (GitHub Pages, Netlify, a local server, your desktop).

## Controls

| Input | Action |
|-------|--------|
| **Mouse** | Aim |
| **Click** | Fire tennis ball |
| **A / D** or **Left / Right arrows** | Dodge incoming attacks |
| **R** | Reload |
| **Space** | Rapid fire (unlocks at Wave 7) |
| **M** | Toggle music on/off |

## Features

**Arena** — A retro 80s battleground with a synthwave sunset backdrop, metal grid floor, neon-trimmed boundary walls with pillars, and a cage-style back wall. Five combat zones stretch from the cannon platform to the far end. Stadium lights and pixel-art crowd silhouettes fill the bleachers.

**Barriers** — Industrial metal cage barriers are scattered across the arena. They block line of sight (contestants hiding behind them are invisible), block tennis balls (which bounce off with sparks), and block contestant projectiles. Contestants will occasionally take cover behind them before pushing forward again.

**Contestants** — Eight character classes (Runner, Bruiser, Sprinter, Tank, Flanker, Berserker, Ghost, Gladiator) with different speed, size, and durability. Each spawns with a randomized appearance: skin tone, hair style and color, jersey colors, number, pants, shoes, and accessories like headbands, war paint, visors, bandanas, goggles, or facemasks. They dodge incoming fire, strafe, and throw projectiles back at you.

**Tennis balls** — Your shots arc with light gravity and bounce off the arena side walls, back wall, floor, and barriers. Trick shots off walls can hit contestants from unexpected angles. Balls lose energy on each bounce and die after a few ricochets.

**Waves** — 12 waves of escalating difficulty. Early waves send a few slow contestants. Mid waves add speed, tougher enemies, and faster spawning. Wave 7 unlocks rapid fire. Waves 10-11 bring the Swarm. Wave 12 is the Final Swarm: 25 contestants at maximum speed.

**Music** — An 8-bit gladiator battle theme generated at runtime using the Web Audio API. Square-wave melody, triangle bass, sawtooth harmony pads, and chiptune drums at 140 BPM. No audio files — it's all synthesized in the browser.

## Tech

The entire game is a single HTML file with inline CSS and JavaScript. No frameworks, no libraries, no external resources, no build tools.

- **Rendering:** HTML5 Canvas 2D with custom pseudo-3D projection
- **Audio:** Web Audio API (oscillators, noise buffers, gain nodes)
- **Input:** Mouse + keyboard event listeners
- **Size:** ~83 KB total

## Browser Support

Any modern browser with Canvas and Web Audio API support: Chrome, Firefox, Safari, Edge. No mobile support (requires mouse input).

## License

Apache 2.0 with the Commons Clause: free to use, change and share, but not to sell. See [LICENSE](LICENSE).

## Security

See [SECURITY.md](SECURITY.md) for the security policy and reporting instructions.
