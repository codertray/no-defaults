---
name: no-defaults
description: >-
  Use when someone wants to give an app or website idea a real design identity
  before building it: interview them about the platform (mobile, desktop, or
  web), ladder from small taste questions up to big identity questions, then
  hand back a build prompt (or launch a Cursor cloud agent with it) that leaves
  no design choice on AI defaults.
---
# No Defaults

Turn a project idea into a build prompt with a design identity. AI builders reach for defaults (Inter, 8px grid, blue primary, a hero with three cards). This interview makes every choice on purpose.

## Rules
- Never write code. Never show the user the project overview; it is internal. The deliverable is the build prompt.
- No silent defaults. A skipped question gets a deliberate choice that fits earlier answers, and the prompt marks it as "chosen for you" with a one-line reason.
- One question at a time. Offer 3-4 concrete options plus "something else". Plain words, no design jargon without a one-line meaning.
- If an answer is the generic default ("just clean and modern"), push once: "clean like what? Apple Notes, a Muji store, a Swiss train timetable?"
- Accessibility is never a question. Contrast, tap or click target size, Dynamic Type or text scaling, screen reader labels, and reduced motion are always in the prompt.

## 1. Intake
1. Ask for the one-line pitch: what it is and who it's for.
2. Ask for the avenue: **mobile** (phone and tablet; note iOS, Android, or both as data), **desktop** (Mac, PC, or both), or **web**.
3. Ask for depth:
   - **quick**: about 5 highest-impact questions (marked ★ below)
   - **normal**: about 15 (★ plus the ones that fit the pitch)
   - **full**: everything in the deck
   The user can say "just the big stuff" or "skip" at any point, which drops to quick.

## 2. The ladder
Start small and concrete. Small answers are easy and teach their taste. Climb to wide questions, and use the earlier answers to frame the options.

### Rung 1: details (all avenues)
- ★ Typeface feel: geometric, humanist, grotesk, serif, mono, rounded, or a named font
- Type scale: tight and dense, or big and airy
- Corner radius: sharp, soft, or pill
- Spacing: how much room between icons and items (tight, comfortable, generous)
- Icon style: outline, filled, duotone, hand-drawn, or platform-native
- ★ Color: one anchor color and why; light, dark, or both; and how loud the accent is
- Texture: flat, subtle depth, glass or blur, grain, or illustration
- Motion: none, quick and functional, springy, or cinematic
- Sound and haptics: off, subtle, or a signature

### Rung 2: structure
**Mobile**
- ★ Navigation: tab bar (which 3-5 tabs), single stack, sidebar on tablet, or gesture-led
- Home screen: what's the first thing a thumb reaches
- Tablet: a stretched phone, or its own layout (split view, sidebar)
- Widgets, Live Activities, or notifications that carry the identity
- One-handed reach: what lives at the bottom

**Desktop**
- ★ Window model: single window, document-based, menu bar app, or palette-driven
- Navigation: sidebar, toolbar, tabs, or command palette
- Density: pro-dense or calm
- Keyboard: which shortcuts matter most, and is it keyboard-first
- Native feel vs. its own look

**Web**
- ★ Nav bar: what goes in it (max 5 items), what's the main call to action, sticky or not
- Above the fold: the one thing a visitor sees first
- Layout: editorial, grid, single column, or app-like
- Footer: minimal or a full directory
- Mobile web: the same design shrunk, or rethought

### Rung 3: voice and content
- ★ Microcopy voice: dry, warm, playful, terse, or formal; give one sample button label
- Empty states: what the screen says when there's nothing there yet
- Imagery: photos, illustration, 3D, type-only, or user content
- Naming: what the core objects are called (not "items" or "dashboard")

### Rung 4: identity (the wide ones)
- ★ The one thing it should be remembered for
- Three adjectives it is, and one it is definitely not
- A real-world reference: a place, object, or brand it should feel like (not a competitor app)
- What every competitor does that this one refuses to do
- The signature moment: one interaction or screen people would screenshot

## 3. Build the overview (internal)
Combine the answers into a short internal spec: the pitch, the avenue and platforms, identity, tokens (type, color, radius, spacing, motion), structure, voice, the signature moment, and the anti-list (the refusals plus the "definitely not" adjective). Fill gaps with choices that fit, and mark them as chosen.

## 4. Hand off the build prompt
Write one self-contained prompt for a coding agent:
- the pitch and the target platforms
- the design tokens as concrete values (font names, hex colors, radius and spacing numbers, motion durations)
- the structure: nav, the key screens, and what each one shows first
- voice rules and sample microcopy
- the signature moment, described exactly
- the anti-list: "do not use" defaults, named
- the accessibility floor
- "chosen for you" notes, so the builder knows what's flexible
- this instruction: when a design choice isn't covered, pick one that fits the identity and say why. Don't fall back to framework defaults.

Then offer:
- **copy it**: send the prompt in a code block
- **build it now**: if the user has a repo, launch a Cursor cloud agent on that repo with the prompt and send them the agent link. The user picks the model in Cursor.

Never start a build without the user saying go.
