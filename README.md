# Ouroboros Payloads (355 games)

Recovered per-game sources for **Ouroboros Hub** (`getouroboros.xyz`), captured by
replaying the hub's own delivery chain in a sandboxed environment logger.

## What this is

| Item | Value |
| --- | --- |
| Hub website | https://getouroboros.xyz (Vite SPA, 355-game catalog prerendered in /games) |
| Universal loader | `loadstring(game:HttpGet("https://flowauth.net/v1/ui/2e31bcde4daddac08f93224fc3e13f97.lua"))()` |
| Downstream chain | FlowAuth UI (56,781 B, ChaCha-encrypted) -> real loader (14,942 B, UA-gated) -> bootstrapper (1,363,453 B) -> protocol-3 auth -> per-game payload |
| Auth protocol | challenge -> script -> 4 payload chunks (lz4 + x2base64) -> precheck -> start; session `decryption_key` issued per run |
| Per-game mapping | `/v1/auth/script` body carries `game_id` + `place_id`; response `context.script_id` is unique per game (355 distinct ids observed, range 8638..22425) |

## Contents

- `payloads/NNN_<Game>.lua` - 355 recovered sources (one per catalog game)
- `payloads/_catalog.tsv` - idx, game, place_id, universe_id, file, bytes, sha256 for every payload
- `docs/getouroboros_website_analysis.txt` - full capture chain analysis

Each payload is the **decrypted Luraph v15 source** for that game: the FlowAuth
encryption layers are removed; the Luraph VM body remains as authored.
Verification per file: byte length equals the server-issued
`context.source_bytes`, LRM header at head, VM-dispatch tail.

`LRM_TotalExecutions` / `LRM_SecondsLeft` are live session fields and differ
per capture run; the VM body of each payload is deterministic for its game.

## Method

Each game was captured with the site's own launch flow inside the LeakD env
logger: seed `script_key`, `HttpGet` the loader, `loadstring`, run - all auth
steps completed live (all 200), payloads decrypted in-sandbox and extracted
from the logger's string capture. 355/355 captured, 355 distinct sha256,
262,324,800 bytes total.
