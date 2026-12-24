<div align="center">

# ✦ Shadows UI Motion

**Turn a brief or voice-over into a silky, Apple-style UI motion reel — built in Remotion, verified with frame-level QA.**

*A free Claude skill engineered for product promos, app concepts, and AI / SaaS launch videos.*

<p>
  <img alt="Remotion 4.x" src="https://img.shields.io/badge/Remotion-4.x-0A84FF?style=for-the-badge&logo=react&logoColor=white">
  <img alt="30fps Gold Standard" src="https://img.shields.io/badge/Gold%20Reel-1080×1080%20@%2030fps-111111?style=for-the-badge">
  <img alt="24 Reference Reels" src="https://img.shields.io/badge/Studied%20Reels-24-5AC8FA?style=for-the-badge">
  <img alt="23 Text Techniques" src="https://img.shields.io/badge/Text%20Techniques-23-0A84FF?style=for-the-badge">
  <img alt="License MIT" src="https://img.shields.io/badge/License-MIT-111111?style=for-the-badge">
</p>

**Made by [MrShadowRIFAT](https://github.com/MrShadowRIFAT) · Shadows Motion**

[Quick Start](#-quick-start) · [How It Works](#-how-it-works) · [The Motion Kit](#-the-motion-kit) · [Text & Pixel Menu](#-23-text-techniques--pixel-effects) · [QA Scripts](#-measurement--qa) · [Prompts](#-try-these-prompts)

</div>

---

## ⚡ Why This Feels Different

Most AI-generated motion looks stiff: elements move one at a time, cameras sit dead still, text jitters on slow drifts, and blur turns cards into gray smears.

**Shadows UI Motion** encodes the real mechanics behind studio-grade UI reels — distilled from a frame-by-frame study of **24 publicly posted reference reels** and calibrated against a measured **gold reel** (`ProDemo`):

| Standard | Measured Target (`ProDemo`) | Why It Matters |
|---|---|---|
| **Motion Continuity** | `0` frozen frames | Additive overlapping camera moves keep velocity alive across every beat |
| **Sub-pixel Smoothness** | `< 0.1 px` text jitter on holds | 3D-composited `CameraRig` + 2× rasterization eliminates 2D pixel snapping |
| **Shutter Motion Blur** | `180°` real sub-frame blur (10–14 samples) | Film-like streaks on fast whips & zooms — zero gray-block fake blur |
| **Energy Profile** | `0.77` median · `13.7` peak (vs pro `0.84`) | Smooth resting holds paired with punchy, motivated transitions |
| **Visual Variety** | Never repeat a text entrance twice in a row | 23 measured text techniques + local, intentional pixel accents |

---

## 🎬 How It Works

```mermaid
flowchart LR
    A["Brief or<br/>Voice-Over"] --> B["Beat Sheet &<br/>Style Guide"]
    B --> C["kit/motion-pro<br/>(Remotion + React)"]
    C --> D["Real Shutter<br/>MotionBlur Render"]
    D --> E["Python QA Scripts<br/>(energy · jitter · sheets)"]
    E -->|Refine & Re-render| C
    E -->|Passes Gates| F["Final MP4 Reel"]
```

You bring the idea, copy, or voice-over. Claude writes the beat sheet, picks distinct text & transition techniques, builds the composition using `kit/motion-pro/`, renders with true sub-frame motion blur, and runs quantitative QA scripts to catch freezes, jitter, or flat frames before handing you the final video.

---

## 📦 What's Inside

| Path | What It Contains |
|---|---|
| [`SKILL.md`](./SKILL.md) | Core workflow, setup checks, and motion-design rules Claude follows |
| [`references/`](./references) | Full style bible: `00-gold-reel.md` (the smoothness standard), design system, measured curves, transitions, pacing, idea library, 23 text techniques, pro standard, motion bible, kit API, sound design & setup guide |
| [`references/videos/`](./references/videos) | **24 frame-by-frame breakdowns** (`v01.md`–`v24.md`) of reference reels with beat tables and frame numbers *(notes & measurements only; no third-party media included)* |
| [`kit/motion-pro/`](./kit/motion-pro) | Production-ready Remotion component kit: 15 modules covering camera, curves, blur, morphs, text FX, pixels & transitions |
| [`kit/examples/`](./kit/examples) | `ProDemo.tsx` *(the 18 s "Orbit" gold reel)* and `TextLab.tsx` *(showcase of text techniques)* |
| [`scripts/`](./scripts) | Python QA suite: `energy.py`, `hold_jitter.py`, `motion_qa.py`, `frames.py` |
| [`setup/Root.tsx`](./setup/Root.tsx) | Drop-in Remotion root that registers the example compositions |

---

## 🧰 The Motion Kit (`kit/motion-pro/`)

All 15 modules are exported from [`kit/motion-pro/index.ts`](./kit/motion-pro/index.ts):

```ts
CameraRig   // 3D sub-pixel camera with additive overlapping moves + drift + blur dead zone
MotionBlur  // Real 180° shutter sub-frame accumulation with per-window sample boosts
Move        // Directional velocity-aware movement wrapper
Transitions // Match cuts, whip pans, portals, iris reveals & collapses
Type        // Core typographic primitives & caret systems
TextFx      // Scramble, liquid, converge, smear, select-replace & more
TextPro     // High-craft animated headlines, swaps, odometers & wheel pickers
Pixels      // PixelSparkle, PixelGather, PixelDust, PixelOrbit, Pixelate & PixelDissolve
Elements    // Cards, pills, cursors, click rings, rings & UI building blocks
Field       // Growing prompt/search bar with continuous spring-follow geometry
curves      // Measured After Effects ↔ CSS easing curves & springs
keyed       // Keyframe interpolation utilities
timeline    // Beat & window timing helpers
flow        // Continuous spring-follow & velocity matching
theme       // Palette, typography & elevation tokens
```

---

## ✨ 23 Text Techniques & Pixel Effects

The skill enforces the **variety rule**: *never use the same text entrance twice in a row* — a typical 15 s reel mixes 4–6 techniques matched to the meaning of each line.

<details>
<summary><strong>Expand the full menu of text & pixel effects</strong></summary>

### Text Entrances & Transitions
1. **Blur-in, no rise** (`BlurIn`) — calm, premium statements
2. **Rise + tilt** (`RiseTilt`) — energetic hooks & onboarding
3. **Liquid blob → word** (`BlobToWord`) — soft, organic brands
4. **Random-letter reveal** (`RandomReveal`) — decoding, AI, data
5. **Scramble / decode** (`Scramble`) — tech, CTAs, launches
6. **Typewriter + caret** (`TypeLine`, `TypeField`) — prompts & chat
7. **Converge** (`Converge`) — scattered words/glyphs assembling into a line
8. **Emerge from behind hero** (`Emerge`) — copy produced by a mascot/UI
9. **Object wipe** (`WipeReveal`) — soft mask trailing a moving object
10. **Select → replace** (`SelectReplace`) — contrast & "instead of" beats
11. **Word wave** (`WordWave`) — playful bounce & results
12. **Drop-in + underline** (`DropIn` + `UnderlineDraw`) — promises & emphasis
13. **Swap line word by word** (`SwapLine`) — sentences shifting meaning
14. **Word swap with dust** (`WordSwap` + `PixelDust`) — cycling adjectives
15. **Smear in / out** (`Smear`) — fast hand-offs & punctuation
16. **Tracking collapse** (`TrackIn`) — titles & headers
17. **Hard typographic cuts** (`CutSequence`) — beat-driven lockups
18. **Camera-zoomed typing → pull-back** (`TypeLine` + `CameraRig`) — long prompts
19. **Inline object in sentence** (`InlineSlot`) — icons, avatars & media slots
20. **Sweep-eat** (`Comet` + per-word suck) — closing into the logo
21. **Guide marks** (`GuideMarks`) — precision crosshairs & hairlines
22. **Lyric per beat** (`WordSwap`) — audio-synced pacing
23. **Odometer / slot roll** (`Odometer`, `SlotRoll`) — stats & option wheels

### Local, Intentional Pixel Effects
- **PixelSparkle** — grid-neighbor cells blooming *around* a hero word (never over it)
- **Pixelate** — coarse-to-fine mosaic reveal for inline media
- **PixelOrbit** — crisp squares bursting & orbiting a logo or mascot
- **PixelDust** — tiny square puffs when a word dissolves
- **PixelReveal** — cell-by-cell reveal with accent flash
- **PixelDissolve** — full-frame dissolve reserved for rare act breaks

</details>

---

## 📏 Measurement & QA

No guessing whether the reel "feels smooth" — the `scripts/` folder measures it directly:

| Script | What It Checks |
|---|---|
| `scripts/energy.py` | Frame-to-frame motion energy curve, median/peak values, freezes & flat frames |
| `scripts/hold_jitter.py` | Sub-pixel text vibration on slow drifts & holds (target `< 0.1 px`) |
| `scripts/motion_qa.py` | Velocity profile & transition peak analysis |
| `scripts/frames.py` | Contact sheets for quick visual frame-by-frame review |

Install the optional QA dependencies (no `ffmpeg` required):

```bash
pip install -r scripts/requirements.txt
```

*(Uses `numpy`, `opencv-python-headless`, and `matplotlib`.)*

---

## 🚀 Quick Start

### Requirements
- **Node.js 18+** (for Remotion)
- **Python 3.9+** *(optional, for QA scripts)*
- Works on **Windows, macOS, and Linux**

### Install the Skill
- **Claude App (claude.ai / Desktop):** Package or download the skill zip and upload it in **Settings → Skills**.
- **Claude Code:** Place the `ui-animation` folder in:
  - `~/.claude/skills/` *(available in all projects)*, or
  - `<your-project>/.claude/skills/` *(project-scoped)*.

### Automatic Project Setup
You don't need an existing Remotion project first. Just tell Claude:

> *"Set up the ui-animation skill"*

Claude follows [`references/11-setup.md`](./references/11-setup.md) to scaffold the Remotion project, install matching `remotion` + `@remotion/google-fonts` versions, copy `kit/motion-pro/`, wire `setup/Root.tsx`, and render the **Orbit** gold reel as a smoke test.

---

## 💬 Try These Prompts

> **Product Promo**
> *"Make a 15 s UI promo for a habit-tracker app called Loop. Copy: 'Your habits. / On autopilot. / Meet Loop.'"*

> **Voice-Over Reel**
> *"Here's my voice-over (attached). Make a 1:1 app reel in the Shadows UI Motion style."*

> **Motion Critique & Polish**
> *"Review this render's motion, easing, and transitions and fix what feels off."*

> **Text Technique Exploration**
> *"Render `TextLab` and show me which 5 text entrances best fit a developer-tools launch."*

---

## 🙏 Credits & Disclaimer

The motion language documented here was learned from frame-by-frame study of publicly posted reels by **dnyxstudios**, **creatoroly**, **stepanvfx**, and others. Go check out and follow their work.

*No third-party video, image, or audio assets are included in this repository — only original code, measurements, and study notes.*

---

## 📄 License

Released under the **MIT License** — see [`LICENSE`](./LICENSE) for details.

<div align="center">

<sub>Built with obsession for smoothness · <strong>Shadows Motion</strong> · <a href="https://github.com/MrShadowRIFAT/ui-animation-for-reels">Star this repo</a> if it levels up your reels.</sub>

</div>
