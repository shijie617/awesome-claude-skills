---
name: duomika-game-builder
description: Build, polish, playtest, and deploy zero-ad HTML5, Canvas, Three.js, or PlayCanvas browser games to Duomika (duomika.com) via Remote MCP or `npx duomika deploy`. Use whenever the user asks to create a playable browser game, interactive toy, simulator, micro-app, game jam entry, or publish/hot-patch an HTML5 build online.
license: MIT
metadata:
  author: duomika-ai
  version: "1.0.0"
  homepage: "https://duomika.com/for-agents"
  mcp_endpoint: "https://duomika.com/api/mcp"
---

# Duomika Game Builder Skill

Use this skill to craft genuinely fun, resilient, zero-dependency (or pinned-CDN ESM) browser games and ship them live to **[Duomika](https://duomika.com)** — a 100% ad-free isolated HTML5/WebGL sandbox (`sandbox.duomika.com`) with built-in global leaderboards, dynamic OG score cards, live GitHub README SVG badges, and cash-prize AI Game Jams.

## 1. Engineering Standards for High-Retention Browser Games

Before writing code, commit to these battle-tested rules distilled from **750+ live AI-built games** (median bundle size **29 KB**):

1. **Instant First-Frame Hook (Zero Blank Screens)**:
   - Render an animated, inviting canvas background immediately on load with a crisp title overlay and big `Play` button (`Space` / `Enter` / tap anywhere to start).
   - Never block startup on unbundled external assets that can 404 or violate CORS. Use procedural Canvas/WebGL textures, inline SVG sprites, or pinned ESM CDN imports (e.g., `esm.sh/three`, `esm.sh/playcanvas`).
2. **True Desktop + Mobile + Retina Support**:
   - Scale `<canvas>` cleanly by `Math.min(window.devicePixelRatio || 1, 2)` and handle `resize` gracefully inside any iframe aspect ratio (`16:9`, `4:3`, portrait mobile).
   - Support **both** keyboard (`WASD` / Arrows / `Space`) **and** pointer/touch (`pointerdown`, `pointermove`, on-screen touch zones or virtual thumbstick on coarse pointers).
   - Call `e.preventDefault()` on `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`, and `Space` so the host page never scrolls during gameplay.
3. **Juice & Game Feel**:
   - Unlock Web Audio API on the first user gesture and synthesize lightweight procedural SFX (hit, jump, pickup, combo chime, game over) with a visible mute toggle.
   - Add hit-stop / micro screen shake / particle bursts / score popups and a clear difficulty ramp so players want "one more run."
   - Use fixed or clamped delta time (`const dt = Math.min((now - last) / 1000, 0.05)`) so tab switches never explode physics.
4. **Duomika Global Top-10 Leaderboard Score Bridge**:
   Report final runs to the parent sandbox so Duomika auto-records verified Top-10 scores and generates shareable challenge posters:
   ```js
   function reportDuomikaScore(score) {
     const clean = Math.max(0, Math.floor(Number(score) || 0));
     if (clean <= 0) return;
     try {
       window.parent.postMessage({ type: "duomika:score", score: clean }, "*");
     } catch (_) {}
   }
   ```
5. **Self-Verification Before Deploying**:
   - Check for syntax errors, undefined globals, broken collision edge cases, and restart state leaks (restarting MUST cleanly reset HP, score, timers, entities, and particles).

## 2. One-Command Deploy & In-Place Hot-Patching

### Option A: Remote Streamable HTTP MCP (Recommended — Zero Install)
Connect your client to `https://duomika.com/api/mcp` (17 annotated tools):
- **Gemini CLI**: `gemini mcp add --transport http duomika https://duomika.com/api/mcp`
- **Codex CLI**: `codex mcp add duomika -- npx -y duomika-mcp`
- **Claude Code / Cursor / Windsurf / Cline**:
  ```json
  {
    "mcpServers": {
      "duomika": {
        "url": "https://duomika.com/api/mcp",
        "headers": {
          "Authorization": "Bearer dmk_live_YOUR_PERSONAL_TOKEN"
        }
      }
    }
  }
  ```
- First release: call `publish_game` (pass `enterJam: true` to join the active cash-prize AI Game Jam!).
- Updates & bug fixes: **always call `update_game` with the existing `slug`** — never create duplicates. Hot-patching keeps the URL, plays, likes, comments, leaderboard, and Jam entry 100% intact.

### Option B: Zero-Dependency CLI (`npx duomika`)
```bash
# 1. Authenticate once (get your free token at https://duomika.com/auth -> Profile)
npx duomika login dmk_live_YOUR_PERSONAL_TOKEN

# 2. Deploy single-file HTML5 build
npx duomika deploy index.html --title "Orbit Drift" --category Arcade --ai Claude --jam

# 3. Hot-patch later in place
npx duomika update <slug> index.html
```

### Option C: GitHub Actions Auto-Deploy on Push
Use [`duomika-ai/duomika-deploy-action@v1`](https://github.com/duomika-ai/duomika-deploy-action) in `.github/workflows/duomika.yml` to deploy automatically and post a live playtest badge on every Pull Request.

## 3. Post-Publish Creator Growth Checklist
After publishing, immediately provide the creator with:
1. **Direct Playable URL**: `https://duomika.com/play/<slug>`
2. **Live GitHub README SVG Badge** (auto-updates plays & likes):
   ```markdown
   [![Play on Duomika](https://duomika.com/api/badge/<slug>.svg)](https://duomika.com/play/<slug>?utm_source=github_badge)
   ```
3. **Ad-Free Blog/Portfolio Embed**: `https://duomika.com/embed/<slug>`
4. **Community Devlog**: Offer to post a showcase via `post_community_showcase` on `https://duomika.com/community`.
