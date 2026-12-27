# Architecture

## Browser client
TypeScript application using WebGL first, with WebGPU as an optional future backend. The browser owns presentation, input sampling, audio playback and interpolation of remote racers.

## Simulation
Keep vehicle simulation deterministic and independent from rendering. The server validates race state and authoritative inputs; clients predict locally and reconcile to server snapshots.

## Multiplayer server
Use WebSockets for low-latency room communication. Initial scope:
- room creation / join code
- ready state and player roster
- fixed-tick race state
- authoritative start, checkpoint and finish validation
- reconnect handling

Do not add accounts, ranking, anti-cheat or matchmaking until a stable private-room race works.

## PS2 data research
The PS2 disc is an input for local inspection only. The web client cannot execute the PS2 binary or read the ISO as a game runtime. We need format-specific parsers/converters and original runtime code.

## Engstrom reference
Engstrom reimplements the PC release and documents useful game concepts and PC data formats. Its PC data readers should not be assumed to support PS2 archives. Keep PS2 findings separate and verify every format against the PS2 disc.
