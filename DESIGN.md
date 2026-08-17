# Pyrallon — Design Brief (read before touching any page, mockup, or copy)

Pyrallon is the house name for the domain-agnostic autonomous agent operating system in `pyrallon-core`.
Tagline: **Intelligence that evolves.** Company: Pyrallon.AI.

## Brand rules (non-negotiable)

1. **One face.** The only typeface is **Saira** (variable: `wght` 100–900, `wdth` 50–125). No second family, no monospace fallback for IDs/hashes — use Saira at `font-stretch: 92%` with `font-variant-numeric: tabular-nums` and `letter-spacing: .02em`.
2. **Amber is metal, not decoration.** Hold Amber `#C4A574` appears where a metal detail would: hairline rules that matter, the phoenix mark, eyebrows/labels, key numerals, seals/stamps, the primary button plate, focus rings. Never as a wash, background gradient, glow field, or large fill. Never tint whole sections.
3. **Never purple.** No violet/indigo/purple hues anywhere, including charts and status colours.
4. Dark canvas only. Bone type on Near-Black. Structure comes from hairlines, not from boxes.

## Palette tokens (in `assets/css/site.css`)

| Token | Value | Use |
| --- | --- | --- |
| `--bone` | `#F4F1EA` | primary text, primary CTA fill |
| `--bone-2` | `rgba(244,241,234,.72)` | body copy |
| `--bone-3` | `rgba(244,241,234,.46)` | meta, captions |
| `--bone-4` | `rgba(244,241,234,.22)` | disabled, faint marks |
| `--ink` | `#0B0B0C` | page background |
| `--ink-2` | `#111113` | raised panel |
| `--ink-3` | `#161618` | hover / nested panel |
| `--hair` | `#2A2A2D` | hairline borders, rules |
| `--hair-2` | `#3A3A3E` | hairline on hover / emphasised |
| `--amber` | `#C4A574` | metal detail |
| `--amber-2` | `#E0C592` | metal highlight (hover, glint) |
| `--amber-3` | `#8E7550` | metal shadow (engraved) |

**Four hues, full stop.** There is no green, no red, no purple anywhere — on the site or in the product mockups. States are words, filled vs hollow marks, and opacity. In the product UI (mockups) amber means exactly one thing: *this is held for the operator* (a pending card, the awaiting step, the held band). It never appears on headers, marks, buttons, or success.

## Type scale (Saira)

| Role | Size | wdth | wght | Tracking | Case |
| --- | --- | --- | --- | --- | --- |
| Wordmark | — | 125 | 700 | .08em | UPPER |
| Eyebrow / label | 11–12px | 125 | 500 | .28em | UPPER, amber |
| Hero h1 | clamp(40px, 6vw, 84px) | 110 | 600 | −.01em | Sentence case |
| h2 | clamp(30px, 4vw, 52px) | 108 | 600 | −.005em | Sentence case |
| h3 | 22–26px | 105 | 600 | 0 | Sentence case |
| Body | 17px / 1.6 | 100 | 400 | 0 | — |
| Small / meta | 13px | 100 | 400 | .04em | — |
| Data / IDs | 12–13px | 92 | 400 | .02em, tabular | — |

Headlines are sentence case, never Title Case, never ALL CAPS (caps are reserved for the wordmark and eyebrows).

## Signature details

- **The rule-and-tick**: section rules are 1px `--hair`, and the *important* ones are 1px `--amber` ending in a short 45° tick (`.rule--amber`). It echoes the brand book.
- **Hairline grid**: content sits inside a 1200px column with hairline verticals visible at section edges on wide screens (`.grid-lines`).
- **Seals**: circular amber outline stamps (`.seal`) for “Approved”, “Signed”, “Evidence” moments in mockups.
- **Mockup frame**: `.frame` — hairline border, 12px radius, near-black chrome bar with three tonal dots (no colours), centred title in eyebrow style, 1px amber highlight along the top edge only.

## Motion

- Reveal on scroll: opacity 0→1, translateY 12px→0, 600ms cubic-bezier(.2,.7,.2,1), 60ms stagger for siblings (`.reveal`, `.reveal > *`).
- Rules draw in (scaleX) when revealed.
- No parallax, no bouncing, no infinite loops except the very slow phoenix mark glint (8s) — disabled under `prefers-reduced-motion`.

## Voice (copy)

- Human, plain, exact. Short sentences. Verbs first. No “unlock”, “supercharge”, “seamless”, “empower”, “revolutionize”, “game-changing”, “next-gen”, “leverage”, “harness”, “unleash”, “effortless”, “robust”, “cutting-edge”, “elevate”, “journey” (as marketing filler), no em-dash chains, no rhetorical triplets for their own sake, no exclamation marks.
- Say what it does. Prefer the product’s own words: pack, tenant computer, Field, Ask, Architect, habitat, wake, wake-log, run, routine, proposal, authorization card, policy gateway, connector, journey, purpose, party, record, assertion, evidence, graduation.
- Claims must be grounded in `docs/product-truth.md`. If a claim is not there, do not make it.
- Never call it a CRM, chatbot, copilot, or assistant. Never promise “fully autonomous”. Autonomy is graduated by evidence.

## Mockups (feature UI)

- Canvas 1440×900, designed as the Pyrallon product UI: bone on near-black, hairline bands, Saira at 400/500 (600 only for the screen title), **amber only on what is held for the operator**, no gradients, no glow, no shadows, no bird mark in the app chrome (wordmark text only).
- Realistic data only from `docs/product-truth.md` §4 (agent names, run states, wake kinds, card outcomes, journey/purpose names, ids, timestamps). Do not invent codes or values.
- Each mockup freezes the “moment” its spec names (a card awaiting the operator, a replay verdict beside a rejected talking pass, a refused surprise graduation…).
- Renderings of records are labelled by surface (`Habitat · t1`, `Wake log · run_9f3c…`), never as “Architect Desktop / IDE / Studio”. No chat-log or message-thread UI.
- Rendered to PNG at 2× by `scripts/render-mockups.mjs`; sources live in `mockups/*.html` and share `mockups/mockup.css`.
