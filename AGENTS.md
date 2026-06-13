# AGENTS.md

## Cursor Cloud specific instructions

### What this repository is

This repo is a **GitHub profile README** — it contains a single tracked file, `README.md`. There is no application source code, no dependency manifest (no `package.json`, `requirements.txt`, etc.), no build system, no automated tests, and no lint configuration. The "application" is simply the Markdown profile page that GitHub renders on the user's profile.

### Build / test / lint / run

- **Build:** none (static Markdown).
- **Test:** none.
- **Lint:** none configured.
- **Run / preview:** The only meaningful dev action is previewing `README.md`. The most GitHub-accurate local preview is [`grip`](https://github.com/joeyespo/grip), which renders Markdown via the GitHub API:
  - `python3 -m venv .venv && .venv/bin/pip install grip` (one-time; `python3-venv` system package required)
  - `.venv/bin/grip README.md 0.0.0.0:6419` then open `http://localhost:6419`
  - `grip` needs network access to `api.github.com`. External badges (shields.io) and the animated typing SVG header also load over the network, so previewing requires internet.

Because there are no dependencies to install, the startup update script is intentionally a no-op.
