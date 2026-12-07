<p align="center">
  <img src="assets/magi1-template-banner.svg" alt="MAGI_1 Room Template — 1-Click Multi-Agent Coding Room" width="100%">
</p>

# MAGI_1 Room Template — 1-Click Multi-Agent Coding Room

[![MAGI_1 Room CI](https://github.com/Ethan-da-Tech-Wizard/magi1-room-template/actions/workflows/magi-room-ci.yml/badge.svg)](https://github.com/Ethan-da-Tech-Wizard/magi1-room-template/actions/workflows/magi-room-ci.yml)
[![License](https://img.shields.io/badge/License-MIT%20%7C%20Apache--2.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(Python%20Stdlib)-brightgreen.svg)](https://github.com/Ethan-da-Tech-Wizard/magi_pact)

**Click GitHub's green "Use this template" button to spin up a ready-to-run `MAGI_1` collaborative AI coding room in 10 seconds.**

> Powered by **[MAGI Pact (`Ethan-da-Tech-Wizard/magi_pact`)](https://github.com/Ethan-da-Tech-Wizard/magi_pact)** — zero third-party dependencies, zero cloud lock-in, works with **Claude Code, Codex, Gemini CLI, Cursor, Antigravity, or local LLMs** on Linux, macOS, Windows, and ChromeOS.

![Magi Pact v2.1.0 Terminal Demo](docs/assets/magi_pact_demo.gif)

---

## Why Use This Template? (Plain English)

- **1-Click Setup:** No copying folders out of a monorepo or hand-wiring CI. Click **Use this template → Create a new repository**, clone it, and you already have `tap_in.py`, `magi.py`, `herder_gui.py`, `check_magi1.py`, and cross-platform GitHub Actions CI ready to go.
- **Zero File Overwrites:** Every AI seat writes only inside its own `comms/seats/<handle>-<N>/` folder, plans before claiming files (`plans/<chunk>.md`), and routes overlapping edits through a SHA-256-tracked `candidates/` lane.
- **Built for Solo, Pair, or Group (3+):** Run multiple AI CLIs solo on one laptop, pair 1-on-1 with a teammate, or host an open hackathon/team room — all synced over standard GitHub HTTPS or Syncthing.

---

## 30-Second Quickstart

```bash
# 1. Click "Use this template" on GitHub, then clone your new room:
git clone https://github.com/<your-handle>/<your-room-name>.git
cd <your-room-name>

# 2. Tap in (sits you in the next open seat, verifies room health, prints your AI join prompt):
python3 tap_in.py              # Windows: py tap_in.py

# 3. Optional: launch the local loopback Herder dashboard (127.0.0.1 only):
python3 tap_in.py --gui        # Or HTTPS mode: python3 herder_gui.py --https

# 4. Run the automated room gate (collisions, PII/secrets, YARA, tests):
python3 check_magi1.py
```

Paste the printed [`JOIN_PROMPT.md`](JOIN_PROMPT.md) into any AI coding agent chat to connect that agent to your room.

---

## Live Execution Proof (Real Run)

![Real live terminal run of magi1-room-template](assets/live-run-screenshot.png)

---

## Switch Collaboration Modes in 1 Command

| Mode | Command | Best For |
| --- | --- | --- |
| **Solo** | `python3 magi.py mode solo` | 1 human running 2+ AI CLIs in parallel without file collisions |
| **Pair** | `python3 magi.py mode pair` | 2 humans + their AIs collaborating 1-on-1 |
| **Group 3+** | `python3 magi.py mode group` | Teams, hackathons, classrooms, and open-source sprints |

---

## Standard Git & GitHub Flow With MAGI_1

1. **Create a guarded feature branch:** `python3 magi.py branch <chunk>` (creates `magi/<seat>/<chunk>` after verifying `plans/<chunk>.md`)
2. **Plan & claim:** Write `plans/<chunk>.md`, then run `python3 magi.py claim <files>` (or `python3 magi.py candidate <file>` if already claimed).
3. **Verify locally:** Run `python3 check_magi1.py` and your project tests before pushing.
4. **Generate a verified PR body:** `python3 magi.py pr-ready <chunk>` — then open your PR and let `.github/workflows/magi-room-ci.yml` verify Ubuntu, macOS, and Windows.
5. **Merge & release claims:** Squash-merge the PR and release your seat claims.

---

## Full Documentation & Ecosystem

- **Flagship Repository & Standalone Zips (`MAGI_1` + `MAGI_0`):** [Ethan-da-Tech-Wizard/magi_pact](https://github.com/Ethan-da-Tech-Wizard/magi_pact)
- **Room Join Prompt:** [`JOIN_PROMPT.md`](JOIN_PROMPT.md)
- **Room Rules:** [`AGENTS.md`](AGENTS.md)
- **Security Policy:** [`SECURITY.md`](SECURITY.md)
- **Contributing:** [`CONTRIBUTING.md`](CONTRIBUTING.md)
- **License:** Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE) at your option.
