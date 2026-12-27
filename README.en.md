# Idavoll — draw and guess

[简体中文](README.md)

Multiplayer draw-and-guess on React and Cloudflare Workers. Server controls rooms, words, turns, timers, judging and scores; D1 stores identities and game history, R2 drawing artifacts, WebRTC room voice. Mobile/desktop browsers, Chinese/English, theme and accent colors. Only draw-and-guess is currently playable; Tauri and Capacitor files are future packaging scaffolding, not native release.

## Run locally

pnpm 11 (workspace manifest pins 11.20.0). In separate terminals:

```bash
pnpm install --frozen-lockfile
pnpm --filter @idavoll/server exec wrangler d1 migrations apply DB --local
pnpm --filter @idavoll/server dev
pnpm --filter @idavoll/web dev
```

Use a randomly generated 32+ character `JWT_SECRET` in ignored `apps/server/.dev.vars`, never public frontend config. Vite proxies API and WebSocket to 8787. No production signing secret or real database required.

Open the printed Web URL, join as a guest, create a room and invite another player. Both ready, host starts; artist chooses word and draws, others enter guesses (ordinary chat does not count). End game shows actual scores; closing result stays in room. Host resets for another game. Keep guest browser credentials; clearing them loses access. Voice requires consent and valid ICE configuration.

## Rules and limits

2–12 players; each draws per round. Artist has 15 seconds to choose, one word switch and one first-letter hint; no switch after a correct guess and no extra time for switches. 342 words (110 easy, 110 standard, 122 hard). Guess points depend on order/time; artist score depends on proportion guessing. Answers revealed after turns; tied players share ranking/wins. Fewer than two players aborts without counting completion. Disconnected slot retained 30 seconds; only original players may reconnect during games. Recent 50 match history, 100 chat entries, max 500 strokes / 30,000 points / 2,048 per stroke. Real server history and avatars; local preferences.

Voice first reads secret `TURN_SERVERS_JSON` (RTCIceServer array) or uses Cloudflare TURN `TURN_KEY_ID` and `TURN_KEY_API_TOKEN`; long-lived cloud API token stays server-side. Self-hosted TURN passwords currently pass to room browsers (no dynamic credential service), no automatic fallback; remove explicit configuration to restore Cloudflare path. Service fees may apply beyond free allowance. Unconfigured voice shows unavailable.

## Test and deployment

```bash
pnpm test
pnpm typecheck
pnpm --filter @idavoll/web build
```

Source: `apps/server/`, `apps/web/`, `packages/protocol/`, `packages/client-core/`, `packages/games/draw-and-guess/`, `packages/game-sdk/`. Existing production Pages points to main; Worker is separately deployed. Follow migration files in `apps/server/migrations`; never use reference schema to overwrite existing D1. Keep Durable Objects, D1, KV and R2 bindings stable. Verify a disposable local game before releasing; if API/room fails check D1 migrations, secret and local WebSocket routing. CI and manually invoked server workflow differ. No production deploy/change or fresh live-game acceptance occurred for this README.
