# Juiced Web Port (PS2 research branch)

A community research and engineering project to build a browser-playable street-racing game inspired by the original **Juiced (2005)**, with online multiplayer.

**Target source:** PlayStation 2 disc image (user-owned; never commit it).  
**Target runtime:** Modern desktop browsers.  
**Hosting:** Local laptop for development; internet-hosted server for public sessions.

## Important status

This is a project scaffold, not a working game port yet. A PS2 ISO cannot be loaded directly by a browser. We must first identify the PS2 executable and data formats, document them, and implement compatible asset readers/runtime systems. The existing [Engstrom project](https://github.com/fthdgn-gh/Engstrom) is a useful reference for the *PC* release, but it is not a drop-in PS2 or browser port.

## Repository rules

- Never commit the ISO, BIOS, disc dumps, copyrighted game files, extracted proprietary assets, or keys.
- Keep all local game data outside this repository (see `.gitignore`).
- Commit original code, format notes, tests, and assets that we created or are licensed to redistribute.
- Do not implement copy-protection circumvention. Work from lawful, accessible data and document limitations.

## Planned architecture

- `web/`: browser client (TypeScript + WebGL/WebGPU renderer).
- `server/`: authoritative multiplayer rooms, race state and matchmaking.
- `tools/`: non-circumventing ISO inventory and format-inspection utilities.
- `docs/`: PS2 format research, compatibility notes, design decisions.
- `tests/`: parsers, deterministic physics and networking tests.

## First development sequence

1. Record the ISO's filename, size and SHA-256 locally; do not upload it to GitHub.
2. Inspect the ISO filesystem and identify `SYSTEM.CNF`, the main executable and data archives.
3. Inventory file names, sizes and signatures without modifying the disc image.
4. Determine which assets and gameplay systems can be understood from documented formats.
5. Build a tiny browser prototype: camera, track surface, vehicle placeholder, keyboard/controller input.
6. Add deterministic vehicle simulation and an authoritative WebSocket race server.
7. Replace placeholders with compatible assets only after their formats are understood and use is lawful.

## Local game-data location

Put the ISO and any extracted working files in a separate folder, for example:

`../juiced-private/`

Never place them under this repository. The `.gitignore` also blocks common disc-image and extracted-data extensions as a safety net.

## Current milestones

- [ ] Confirm ISO is accessible locally and record metadata
- [ ] Inventory PS2 filesystem and executable
- [ ] Document archive / texture / model / audio formats
- [ ] Browser renderer proof of concept
- [ ] Vehicle physics prototype
- [ ] Single-player test circuit
- [ ] Multiplayer room and synchronized race
- [ ] Asset integration and compatibility testing
- [ ] Laptop hosting guide and public deployment guide
