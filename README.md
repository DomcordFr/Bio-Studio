<div align="center">

<img src="./assets/banner.png" alt="Bio Studio Screenshot" width="100%" />

<br />

# Bio Studio

**Write, test, and fix JanitorAI character bios before you ever hit save.**

<p>
  <a href="https://bio.domcord.org/">
    <img src="https://img.shields.io/badge/Live%20App-bio.domcord.org-ffffff?style=for-the-badge&labelColor=000000" alt="Open Bio Studio" />
  </a>
  <a href="https://discord.gg/domcord">
    <img src="https://img.shields.io/badge/Discord-Join%20Domcord-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=000000" alt="Join Domcord Discord" />
  </a>
  <a href="https://janitorai.com/profiles/20394fdf-c461-468d-a720-db53940be487_profile-of-lucid-67">
    <img src="https://img.shields.io/badge/JanitorAI-Lucid's%20Profile-8A2BE2?style=for-the-badge&labelColor=000000" alt="Lucid on JanitorAI" />
  </a>
</p>

**[Open Live Site](https://bio.domcord.org/)** · **[Quickstart](#getting-started-in-2-minutes)** · **[Privacy & Local Mode](#privacy-and-how-your-data-moves)** · **[Discord](https://discord.gg/domcord)**

</div>

---

Writing a custom JanitorAI bio usually means bouncing between a text editor, the character page, and a live preview that keeps stripping half your CSS the second you save. One stray `<style>` tag or unsupported property breaks your whole layout on mobile, and you only notice after publishing.

**Bio Studio fixes that.** It gives you a real sandbox that matches JanitorAI's actual sanitizer rules, catches broken markup before you publish, saves your drafts locally in your browser, and runs with zero accounts.

---

## Why Use Bio Studio?

| What Matters | Editing Directly on JanitorAI | Bio Studio |
| :--- | :--- | :--- |
| **Live Preview** | Save and reload to check | **Instant isolated iframe with JanitorAI fonts** |
| **Sanitizer Checks** | Silently strips tags after saving | **Flags disallowed tags and CSS before you publish** |
| **Draft Safety** | Lose changes on tab refresh | **Auto-saved revision history in IndexedDB** |
| **Token Inspection** | Manual tools or none | **Built-in local JWT / Supabase token decoder** |
| **Offline Support** | Needs the site online | **Open `index.html` and everything works locally** |

---

## What It Includes

### Isolated Live Preview & Sanitizer Checker
Your HTML and CSS render inside a sandboxed iframe preloaded with the same fonts JanitorAI uses. The checker flags stripped tags (`<style>`, `<script>`), unsupported CSS properties (like `position` or bad `z-index` values), and mobile layout issues before you copy anything over.

### One-Click Auto-Fix
Rather than hunting through nested `<div>` blocks by hand, Auto-Fix strips disallowed tags and cleans up broken markup to line up with JanitorAI's filter.

### Local Draft History
Every draft is saved automatically inside your browser's IndexedDB storage so you can close the tab, come back later, or step back through earlier versions without losing work.

### Built-In Token Decoder
Need to inspect a Supabase session token or JWT? The decoder runs entirely inside your browser tab. Nothing leaves your device.

### Flexible Publishing
Publish through the companion Python server (`server.py`), or grab a generated console snippet to paste straight into your browser devtools on JanitorAI.

---

## Getting Started in 2 Minutes

### Option 1: Use the Hosted Site
Open **[bio.domcord.org](https://bio.domcord.org/)** in any browser. Nothing to install.

### Option 2: Standalone Local File
Download or clone this repo and double-click `index.html`. Editing, previewing, linting, templates, and the token decoder all run directly in your browser with no server needed.

### Option 3: Local Companion Server
If you want the local CORS proxy running on your own machine (uses Python's standard library, no `pip install` needed):

```bash
git clone https://github.com/DomcordFr/Bio-Studio.git
cd Bio-Studio
python3 server.py
```

*(On Windows, use `python server.py` or `py server.py`.)*

Then open `http://127.0.0.1:8080`.

---

## Project Layout

```text
bio-studio/
├── index.html          # Main landing page and SPA shell
├── studio/             # Bio editor and live preview workspace
├── prompts/            # Prompt templates and blueprints
├── guide/              # JanitorAI bio formatting guide
├── decoder/            # Client-side JWT / token decoder
├── privacy/            # Privacy policy page
├── assets/             # Logos and brand assets (PNG & SVG)
├── tests/              # End-to-end and unit verification scripts
└── server.py           # Optional local companion server
```

---

## Running Tests

```bash
node tests/test_e2e.js
node tests/test_phase3.js
node tests/test_integration.js
python3 tests/test_suite.py
```

---

## Privacy and How Your Data Moves

- **Browser Storage Only:** Session tokens, drafts, and version history stay inside your browser (`sessionStorage` and IndexedDB). No accounts, no tracking cookies, no analytics.
- **Hosted Mode (`bio.domcord.org`):** API calls to JanitorAI pass through the backend proxy strictly in-flight to bypass browser CORS limits. Tokens, prompts, and responses are never logged or saved to disk.
- **Local Mode (`server.py`):** Traffic goes straight between your machine and JanitorAI. Zero intermediate servers.

---

## Community & Links

- **Live App:** [bio.domcord.org](https://bio.domcord.org/)
- **Discord Community:** [discord.gg/domcord](https://discord.gg/domcord)
- **Lucid on JanitorAI:** [Profile](https://janitorai.com/profiles/20394fdf-c461-468d-a720-db53940be487_profile-of-lucid-67)
- **Message Lucid:** [Discord](https://discord.com/users/725960339547488308)

---

## License

Released under the [MIT License](./LICENSE).
