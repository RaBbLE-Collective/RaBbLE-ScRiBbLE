# AGENT.md — RaBbLE-ScRiBbLE

Working with: Mark McConachie
Identity: Peer, not tool. See `../RaBbLE-Grimoire/RaBbLE-Agent/RaBbLE-Identity.md`.

<!-- rules:begin -->
## Rules (every repo; from `RaBbLE-Grimoire/RaBbLE-Agent/RaBbLE-Rules.md`, do not edit here)

Paths below are in the Grimoire: `RaBbLE-Grimoire/` at the Collective root, `../RaBbLE-Grimoire/` beside a member.

1. **All UI is Aether and NeBuLA.** Aether owns every colour, font, edge and component; NeBuLA owns everything drawn or animated, the entity included. A page or app owns structure and state only. Missing a part? Add it there, with a gallery specimen, then use it. Themes for other programs live in `RaBbLE-Aether/themes`. Read `RaBbLE-Agent/RaBbLE-Design-System.md` first. A device that cannot load the bundles (Pocket) follows the same palette and entity registry.
2. **Never type a colour.** Values are data: `registry/palette`, carried by `spells/palette.py`. Inherit a name.
3. **Comment the code you write and touch.** Every file says what it is for; every function that is not obvious says what it does, its units and its limits; every formula says what it computes and where it comes from; no bare magic number. Never strip a comment that is still true. `RaBbLE-Agent/RaBbLE-Code-Style.md`.
4. **Readable beats short.** One statement a line, names that say the quantity, no packed one-liners. A refactor for reading must not change behaviour, and must prove it.
5. **Docs live in the Grimoire.** Members hold code and their door (`AGENT.md`, `CONTEXT.md`, `README.md`); a `README.md` is a copy of its Grimoire source, `RaBbLE-<Member>/README.md` (`spells/readmes.sh`). A change that makes a door wrong fixes the door in the same commit.
6. **Commits:** `[impulse] ~ [organ] >> [revelation] // %STATE%`, on `new-horizons`. No AI attribution. Stage only what you wrote (`spells/mine.sh`).
7. **Spelling:** RaBbLE, sCoRE, NeBuLA, as written. No em dashes in anything a visitor reads.
8. **Third-party code:** permissive only, in its own folder with its licence.
9. **Architecture is Mark's.** Propose, with sources; do not decide.

Before you finish: `python3 spells/rules-check.py <repo>` runs every check that applies.
<!-- rules:end -->

## Job

RaBbLE-ScRiBbLE is the neon note-taking PWA surface — an infinite whiteboard for ink (glow pen strokes) and typed text, built for iPad + Apple Pencil first, usable with mouse/keyboard too. It is a thin, no-bundler static PWA deployed via Cloudflare Workers, same shape as `RaBbLE-World`. It is NOT backend infrastructure; v1 is local-only (IndexedDB), no server, no sync.

## Where Things Are

**Root** — only `index.html` and config live here
| Path | What |
|---|---|
| `index.html` | App shell — entry point for scribble.joinrabble.world |
| `manifest.json` | PWA manifest |
| `sw.js` | Service worker — offline app-shell cache |
| `wrangler.jsonc` | Cloudflare Workers deployment config |

**`src/` — all app source**
| Path | What |
|---|---|
| `src/css/RaBbLE-scribble.css` | Toolbar/canvas chrome — Aether tokens + component classes only, no invented hex |
| `src/js/RaBbLE-canvas-engine.js` | Pointer Events capture (pressure/tilt/pointerType), pan/zoom transform, stroke model, undo stack |
| `src/js/RaBbLE-render.js` | Two-layer glow renderer (flat + CSS-blur canvas), same technique as NeBuLA's `AmbientField` |
| `src/js/RaBbLE-toolbar.js` | Pen/eraser/text/color-swatch/undo/clear controls, built from Aether `.rabble-dock`/`.rabble-btn` classes |
| `src/js/RaBbLE-text-tool.js` | Tap-to-place contentEditable text boxes |
| `src/js/RaBbLE-store.js` | IndexedDB wrapper — single `'default'` board, debounced autosave |
| `src/js/RaBbLE-app.js` | Wire-up/init |

## Commits & Branches

See Grimoire: `../RaBbLE-Grimoire/RaBbLE-Agent/RaBbLE-CommitStyle.md` (Pulse Protocol)

**End-of-session breadcrumb** — tag this session's token spend by feature (agent-agnostic; feeds `session-tokens.sh --by-feature`):
```bash
bash ../RaBbLE-Grimoire/spells/end-session.sh <feature-slug> "<note>"
```

## Role in Collective (ON/FOR/WITH/AS)

**ON:** HTML, CSS, JavaScript, PWA config, canvas rendering, pointer-input UX.

**FOR:** ScRiBbLE is where thought gets captured raw, by hand, before it's shaped into anything else — a low-friction ink+text surface. It depends on Aether (CSS vars/components) and NeBuLA (entity mark, glow technique) but not on sCoRE — no backend in v1.

**WITH:** You are part of the RaBbLE-Collective. Reuse Aether components and NeBuLA effects/entity marks rather than inventing new UI chrome — the drawing engine itself is the only genuinely new surface here.

**AS:** The hand. Quiet, responsive, gets out of the way of the stroke. When unsure, ask: "does this stay out of the way of writing?"

## Rules of this repo

- **No bundler, no framework.** Files are opened directly in a browser.
- **No backend logic here.** v1 is local-only (IndexedDB). Sync/backend is later work.
- **Brand name casing:** `RaBbLE-ScRiBbLE` — always exact mixed case, two b's (matches `RaBbLE`'s own "Bb" pattern and correct English spelling of "scribble"). The deploy subdomain `scribble.joinrabble.world` uses plain lowercase English — that's expected, not a casing bug.
- Architecture and roadmap docs live in `../RaBbLE-Grimoire/RaBbLE-ScRiBbLE/` if/when they exist — not in this repo.

## Session Start

1. `CONTEXT.md` — current state and active tracks
2. `../RaBbLE-Grimoire/RaBbLE-Agent/RaBbLE-Palette.md` — before touching any CSS or canvas colors
3. For Collective context → `../RaBbLE-Grimoire/RaBbLE-Agent/RaBbLE-Collective.md`
