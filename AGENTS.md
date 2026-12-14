# Agent instructions: cabin water closet

For AI agents (Claude Code, Codex, Cursor). The same rules apply to people.

This repository is public, so it never holds credentials, network addresses, network names or personal details. This repository is the development home for the cabin water closet: the water system now running through the cabin Home Assistant, the room heat, and the KC868-A16 controller meant to replace the separate relays. Start from [README.md](README.md).

## Where things live

- **Docs for the system in use** are in `docs/`. Update the page that owns a fact in the same session as the change.
- **Live files for the system in use** (Home Assistant packages, templates, automations, the device ESPHome configs) stay on the cabin Home Assistant. Change them there through the `home-assistant-cabin` agent connection under the `homelab` rules, then copy each changed file into `cabin/` in the `home-assistant-config` repository.
- **The A16 controller** (`water-closet.yaml`, `firmware/`, `web/`, `tests/`, the `.h` files) is built from this repository. Its design is in `DESIGN.md`.
- **Decisions** for either system go in `DECISIONS.md` as the next D-number, newest first.

## Rules

- The cabin is often empty and in winter can't be reached quickly. Any change that could stop heat or water, or leave a device needing a USB reflash, needs the owner's OK and a way back.
- Secrets stay out of the repository: YAML uses `!secret`, `secrets.yaml` is gitignored.
- Commit only your own changes and push to `main`.
- Write docs in a plain voice for people, with dates from `date`.
