# CODEWORDS

A 1940s Film Noir word-espionage game adapted from the classic rules of *Codenames*, built as a **single self-contained HTML file (`codewords.html`)** with zero build steps, zero backend servers, and zero API keys required.

---

## Quick Start — Running the Game

### Option 1: Play Online via GitHub Pages
Once deployed from this repository (`https://github.com/bumblebeaver/Codewords.git`), play directly in any modern browser at:

**`https://bumblebeaver.github.io/Codewords/`**

*(Direct file URL: `https://bumblebeaver.github.io/Codewords/codewords.html`)*

### Option 2: Run Locally (Zero Install)
1. Clone or download the repository:
   ```bash
   git clone https://github.com/bumblebeaver/Codewords.git
   cd Codewords
   ```
2. Double-click **`codewords.html`** (or drag it into Chrome, Firefox, Edge, or Safari).
   - **Solo vs. AI** and the **Interactive Tutorial** work completely offline.
   - **2-Player Co-op Online** uses PeerJS over WebRTC (`https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js`), requiring an internet connection only for P2P signaling.

### Option 3: Serve Locally via HTTP (Optional)
If you prefer serving over `localhost`:
```bash
python3 -m http.server 8080
# Open http://localhost:8080/codewords.html
```

---

## Deploying with GitHub Actions

This repository includes `.github/workflows/deploy.yml`, which automatically validates `codewords.html` and publishes it to GitHub Pages on every push to `main`.

1. Push this repository to `https://github.com/bumblebeaver/Codewords.git`:
   ```bash
   git init
   git add .
   git commit -m "Initial release of CODEWORDS"
   git branch -M main
   git remote add origin https://github.com/bumblebeaver/Codewords.git
   git push -u origin main
   ```
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. Wait ~30 seconds for the **Deploy CODEWORDS to GitHub Pages** workflow in the **Actions** tab to finish. The workflow copies `codewords.html` to both `index.html` and `codewords.html` in the Pages artifact so the root URL opens the game immediately.

---

## Features & Game Modes

- **Interactive 6-Step Tutorial**: Available straight from the foyer page, with live practice cards and a Spymaster clue quiz for beginners.
- **Solo vs. AI**: Play as **Field Operative** or **Spymaster** for either faction (**◆ Crimson Syndicate** or **● Steel Division**) paired with an offline semantic AI partner against an AI rival. Includes a **Tactical Hint** pop-up button that highlights safe clue pairings or top candidate codenames.
- **2-Player Co-op Online (PeerJS)**: Share a 6-character room code to team up remotely as Spymaster and Field Operative (9 agents to find) against a simulated enemy (8 agents), including the official Spymaster end-of-turn enemy-cover mechanic and co-op rank scoring.
- **1940s Film Noir Presentation**: Venetian-blind shadows, rain-streaked glass vignette, SVG film grain, aged parchment codenames, lit starting-faction board lamps, and high-contrast shape emblems (`◆`, `●`, `—`, `✖`) so gameplay never relies on color alone.
- **Procedural Web Audio Foley**: Synthesized typewriter clacks, carriage-return dings, rubber-stamp card flips, muted noir jazz chords, Assassin tritone stings, and final-10-second sand timer ticks — zero external audio files.
- **Strict Clue Validation**: Blocks multi-word entries, non-alphabetic characters, out-of-range numbers, repeated clues, exact matches, substrings (`HORSESHOE` blocks `horse`/`shoe`), and shared stems/irregular roots (`BREAK` blocks `broken`/`breakage`) before submission with no turn penalty.

---

## Architecture

Everything required to run the game lives inside **`codewords.html`** (~5,400 lines of vanilla HTML, CSS, and modularized ES2022 JavaScript inside an IIFE):

### 1. Visual & Layout Pipeline (CSS + Inline SVG)
- **Layered Atmospheric Overlays**: Four non-interactive `pointer-events: none` fixed layers (`.noir-blinds`, `.noir-rain`, `.noir-grain` using an inline SVG `<feTurbulence>` data URI, and `.noir-vignette`) frame the desk without obstructing input.
- **Responsive Desk Grid**: A two-column desktop workspace pairs the 5×5 codename grid and bottom clue bar with a fixed-width right Dossier Sidebar (faction remaining-agent meters, optional sand timer, clue transmission form, Spymaster mini Key Card, and scrollable Case Log).
- **Accessibility**: WCAG-contrast parchment/ink cards, visible `focus-visible` brass outlines, shape + text redundancy for every faction, and `prefers-reduced-motion` support.

### 2. Procedural Sound Engine (`NoirAudio`)
- Wraps the browser **Web Audio API** (`AudioContext`), lazily unlocked on first user gesture and toggleable in the top bar (persisted in `localStorage`).
- Generates filtered noise bursts (typewriter keys, card rustle), resonant pitch-drop triangles (rubber stamp thud, bystander thud), filtered multi-oscillator minor-9th jazz chords (correct contact), descending minor seconds (rival agent), and low tritone brass swells (Assassin).

### 3. Offline Semantic Lexicon & AI Engine
- **668-Word Lexicon (`WORD_LEXICON`)**: Each codename maps to 4 ordered semantic concepts with exponentially decaying relevance weights (`0.82^idx`).
- **Clue & Synonym Graph (`CLUE_CONCEPTS`, `EXTRA_SYNONYMS`)**: Maps hundreds of natural English clues and synonyms onto the shared concept space, with stem and character-bigram fallbacks for novel human-entered clues.
- **AI Spymaster (`generateAISpymasterClue`)**: Evaluates all legal candidate clues against unrevealed cards, hard-rejects clues with Assassin affinity `>= 0.45`, maximizes friendly cluster cohesion (`k = 1..3`) minus weighted rival/bystander/Assassin penalties, and powers the Solo Spymaster **Hint** pop-up.
- **AI Field Operative (`rankCardsForOperative`)**: Ranks all unrevealed cards against the active clue plus decayed memory of prior clues (enabling smart `+1` bonus guesses), stopping early if confidence drops after the mandatory first guess.

### 4. Strict Clue Validator (`validateClue`)
- Enforces `/^[A-Za-z]{2,24}$/`, integer range `1..min(9, remainingOwn)`, and no clue repetition.
- Runs bidirectional substring checks, a rule-based suffix stemmer (`simpleStem`), and a 55-family irregular English root table (`IRREGULAR_GROUPS`) against every currently *unrevealed* codename on the board.

### 5. Host-Authoritative PeerJS Multiplayer
- Uses PeerJS (`cw-noir-v1-<6CHAR>`) for direct WebRTC data channels.
- **Anti-Cheat State Sanitization (`sanitizeStateForGuest`)**: The Host owns the authoritative board and Key Card. Whenever the Guest is the Field Operative, the Host strips `role` (`null`) from every unrevealed card before transmitting `SYNC_STATE`, revealing each card's role only when contacted or at game over.
- Guest actions (`SUBMIT_CLUE`, `GUESS_CARD`, `END_TURN`, `COVER_ENEMY`, `NEW_GAME`) include unique `actionId` tokens deduplicated on the Host to prevent duplicate execution on retries.

---

## Repository Contents

```text
.
├── codewords.html               # Complete, self-contained single-file game
├── .github/
│   └── workflows/
│       └── deploy.yml           # Validation + GitHub Pages deployment workflow
├── README.md                    # Setup, architecture, and gameplay guide
└── LICENSE                      # MIT License
```

*(Workspace template files such as `vite.config.ts` and `src/` are optional dev preview wrappers; `codewords.html` has zero dependency on them.)*

---

## Browser Compatibility

Tested on modern Chromium (Chrome, Edge, Brave), Firefox, and Safari (desktop and mobile). Requires ES2022 JavaScript, CSS Grid, Web Audio API (for sound effects), and WebRTC (for remote 2-Player Co-op).

## License

Released under the [MIT License](LICENSE). *Codenames* is a trademark of Czech Games Edition; CODEWORDS is an independent fan-built noir word-espionage adaptation for personal and educational use.
