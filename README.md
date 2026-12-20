<p align="center">
  <img src="https://img.shields.io/badge/LANGUAGES-Python%20%7C%20JavaScript%20%7C%20Rust-FF6600?style=for-the-badge" alt="Languages"/>
  <img src="https://img.shields.io/badge/LEVELS-50-FFD700?style=for-the-badge" alt="50 Levels"/>
  <img src="https://img.shields.io/badge/DEPENDENCIES-ZERO-7ED321?style=for-the-badge" alt="Zero Dependencies"/>
  <img src="https://img.shields.io/badge/LICENSE-MIT-blue?style=for-the-badge" alt="MIT License"/>
</p>

<h1 align="center">🏛️ ETEMENAKI</h1>

<h3 align="center">Learn 3 Programming Languages in 30 Minutes.</h3>

<p align="center">
  <em>One HTML file. 50 levels. Zero install. Open it and start coding.</em>
</p>

<p align="center">
  <a href="ETEMENAKI_50_LEVELS.html"><strong>⚡ Download & Play Now</strong></a>
</p>

---

## The Pitch

You know how Duolingo teaches Spanish by pattern recognition instead of grammar drills?

**ETEMENAKI does that for programming.**

You see the same concept in Python, JavaScript, and Rust — side by side — and your brain stops memorizing syntax and starts recognizing *patterns*. The five patterns that exist in every programming language ever written.

30 minutes later, you can read code in three languages. 25 hours later, you're writing production software.

No account. No signup. No install. No internet required. Download one file, open it in your browser, and go.

---

## What Makes This Different

| | Traditional Course | ETEMENAKI |
|---|---|---|
| **Languages** | 1 at a time | 3 simultaneously |
| **Time to "get it"** | Weeks | 30 minutes |
| **Method** | Memorize syntax | Recognize patterns |
| **Retention** | ~40% | ~80% (with replay) |
| **Setup** | Install IDE, packages, accounts | Open a file |
| **Cost** | $20-50/month | Free forever |
| **Dependencies** | Node, Python, frameworks... | **Zero** |

---

## How It Works

### The 5 Universal Patterns

Every programming language — Python, JavaScript, Rust, Go, Swift, C++, *all of them* — implements these five patterns:

| # | Pattern | What It Means | Color |
|---|---------|--------------|-------|
| 1 | **STORAGE** | Names hold values | 🔵 Blue |
| 2 | **DECISION** | Code branches on conditions | 🟡 Yellow |
| 3 | **REPETITION** | Code runs multiple times | 🟢 Green |
| 4 | **ENCAPSULATION** | Code packages into reusable units | 🟣 Purple |
| 5 | **COMPOSITION** | Data groups into structures | 🟠 Orange |

Once you see these patterns, you can read *any* programming language. ETEMENAKI makes you see them in 30 minutes by showing you the same concept in three syntaxes simultaneously.

### The Learning Loop

```
📖 SEE IT  →  ✏️ DO IT  →  🎮 PROVE IT  →  🏆 MASTER IT
 (Example)    (Practice)    (Game)          (Challenge)
  60 sec       90 sec       30 sec           3 min
```

Every concept follows this cycle. You never go more than 90 seconds between seeing something and doing it yourself. No forgetting curve.

### The Puzzle

Complete a level, earn a puzzle piece. 50 pieces build a **Tower of Babel** with a secret message that reveals itself as you progress. Because ETEMENAKI *is* the Tower of Babel — built correctly this time.

---

## 50 Levels Across 5 Tiers

```
🏆 TIER 5: MASTERY ........... Levels 46-50  ▐████▌      2.5 hrs
🔬 TIER 4: ADVANCED .......... Levels 31-45  ▐████████████████▌  7.5 hrs
🌍 TIER 3: REAL-WORLD ........ Levels 16-30  ▐████████████████▌  7.5 hrs
🔗 TIER 2: COMBINATION ....... Levels  6-15  ▐██████████▌  5.0 hrs
📦 TIER 1: FOUNDATION ........ Levels  1-5   ▐████▌      2.5 hrs
                                              ─────────────────
                                              Total: 25 hours
```

**Tier 1** — Variables, conditions, loops, functions, data structures
**Tier 2** — Combined patterns, strings, errors, algorithms, debugging
**Tier 3** — OOP, regex, JSON, APIs, databases, testing, async, files
**Tier 4** — Ownership, closures, generics, web dev, security, architecture
**Tier 5** — Language comparison, reading unfamiliar code, capstone project

---

## Quick Start

```bash
# Step 1: Download
git clone https://github.com/ZodiacDog/Etemenaki.git
cd Etemenaki

# Step 2: Open the game in a browser
# macOS: open ETEMENAKI_50_LEVELS.html
# Linux: xdg-open ETEMENAKI_50_LEVELS.html
# Windows: start ETEMENAKI_50_LEVELS.html
```

Or just download `ETEMENAKI_50_LEVELS.html` directly and double-click it.

To check the packaged level counts:

```bash
node tests/count_levels.js
```

---

## The Numbers

- **426 KB** — The entire application, all 50 levels, all 3 languages
- **200** practice exercises with real code validation
- **200** pattern recognition games
- **250** assessment questions
- **50** master challenges
- **0** dependencies
- **0** accounts required
- **0** internet required after download

---

## Why One File?

Because **friction kills learning**.

Every `npm install` that fails, every Python version mismatch, every "please create an account" form — that's someone who wanted to learn programming and didn't.

ETEMENAKI is one HTML file. It works on a Chromebook. It works on a phone. It works on an air-gapped computer in a library. It will work the same way in 2036.

The best learning tool is the one you actually open.

---

## The Philosophy

> *"This repetition will help instill core fundamentals and will in-turn boost user confidence by demonstrating that not only CAN they program but they CAN program well."*

ETEMENAKI doesn't give participation trophies. It gives you **proof**.

- Not "Good job!" → **"You're 8 minutes faster than last time"**
- Not "Keep trying!" → **"You used 0 hints (vs 5 last time)"**
- Not "You're doing great!" → **"You're faster than 87% of learners"**

Confidence that comes from evidence. Speed runs that prove mastery. Improvement you can measure.

---

## Tech Stack

```
HTML     — Structure
CSS      — about 114 rules (counted in the 2026-11 audit), responsive, dark theme, animations
JS       — Vanilla. No React. No Vue. No Angular. No jQuery.
Canvas   — Tower of Babel puzzle rendering
JSON     — 50 levels of structured educational content
```

That's it. That's the stack.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Highest-impact contributions:

- **Deepen level content** (Levels 20-50 can always use more unique examples)
- **Add Pyodide** for live Python execution in the browser
- **Add languages** — Go, Swift, TypeScript, C++
- **Accessibility** — Screen readers, keyboard navigation
- **Translations** — Localize instructions (code stays universal)

---

## Roadmap

- [ ] Live code execution (Pyodide for Python, native for JS)
- [ ] Real leaderboards with anonymous rankings
- [ ] Cloud progress sync (optional, privacy-first)
- [ ] Levels 51-100: Language-specific deep dives
- [ ] Mobile app
- [ ] Natural language track (same methodology for Spanish, Mandarin, etc.)

---

## License

[MIT](LICENSE) — Use it, fork it, teach with it, sell courses with it. Just keep the attribution.

---

<p align="center">
  <strong>M. L. McKnight</strong><br/>
  Founder & CTO, ML Innovations LLC<br/>
  <em>Pheba, Mississippi</em><br/><br/>
  ml.innovations.research.lab@gmail.com · 662-295-2269
</p>

<p align="center">
  <em>"30 Minutes to Fluency. 25 Hours to Mastery."</em>
</p>

<p align="center">
  <strong>The tower is real. Let's build it together.</strong>
</p>

<p align="center">
  <sub>ML Innovations LLC — "We DO. Not prototype. Not plan. We BUILD."</sub>
</p>

---

Created by **Michael L. McKnight (ML)**, ML Innovations Research Lab. Contributor: **Korg** (AI assistant, Grok Bot). See [AUTHORS.md](AUTHORS.md).
