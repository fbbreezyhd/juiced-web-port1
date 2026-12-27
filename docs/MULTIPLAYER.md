# Multiplayer plan

## Phase 1: private LAN race
- WebSocket server on the laptop
- room code
- 2-4 players initially
- fixed simulation tick
- server-authoritative race start, checkpoints and finish
- client-side interpolation for remote vehicles

## Phase 2: internet play
- expose the server through a secure tunnel or deploy it to a small VPS
- HTTPS for the web client and WSS for gameplay
- server-side validation and rate limits
- reconnect and room lifecycle handling

## Networking principle
Send compact player input/state messages, not rendered frames. Keep the authoritative race clock and checkpoint progression on the server. Do not trust a client's claimed finish time.
