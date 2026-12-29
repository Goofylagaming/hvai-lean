# HVAI Lean — Listing Studio

The lean revival: ONE module from the old HVS Unified Desktop,
powered by a local Ollama model. Drafts only, nothing publishes,
nothing leaves this PC.

## Run
1. Start Ollama. First time only: `ollama pull qwen3:8b` (~5 GB).
   (Falls back to qwen2.5-coder:7b or any installed model.)
2. Right-click `run.ps1` > Run with PowerShell
   (or: `py app.py` then open http://127.0.0.1:8790)

## Use
Product name, price, audience, facts (one per line — the model
only uses these). Generate -> title options, description, tags,
social caption. Every draft auto-saves to `drafts\` as JSON.

## Rules baked in
Australian English, no hype, no invented specs, no delivery
promises (print-on-demand, intl 2-4 weeks after production).
Joshua reviews every draft before anything goes live.

Built by Muse, 29 Dec 2026. Stdlib Python only, no installs.
Server binds 127.0.0.1:8790 only — never expose it.

## Modules (v2)
- Listing Studio: merch/KDP copy drafts.
- Lore Studio: Primalbound NPC barks, item flavour, Field Guide
  entries with canon guardrails baked in.
- Forge3D: status + text-to-prop builds via the muse-queue
  folder (C:\Users\joshu\Forge3D\muse-queue). Forge3D app must
  be running (.\run.ps1 in Forge3D-Studio) for jobs to process.
  Results/thumbnails appear in the tab. Clicking Build is your
  approval - jobs write straight to the queue inbox.

## Desktop app
`build-desktop.ps1` (right-click > Run with PowerShell) builds
`dist\HVAI-Lean.exe` - a proper native-window app (pywebview +
PyInstaller, no browser, no console) and puts an "HVAI Lean"
shortcut on the Desktop. Drafts still save beside the app.
Re-run it after any app.py update to rebuild.

## Auto-update (v1.1.0)
Header shows version + "Check for updates". To publish an update:
1. Host `hvai-lean.zip` anywhere public (GitHub release asset,
   hollowvalleystudios.com, etc.) and a manifest JSON like
   `update-manifest.example.json` with the new version + zip URL.
2. Put the manifest URL in `update_url.txt` beside the app
   (one line). That file is never overwritten by updates.
3. Bump VERSION in app.py before zipping a release.
On update: app downloads the zip, stages it (drafts untouched),
closes, copies files over, rebuilds the exe, reopens.
Hosting is pre-wired: update_url.txt points at the public
Goofylagaming/hvai-lean repo manifest. Run publish.ps1 once
(needs gh CLI + gh auth login) to create the repo + first
release; re-run it for every new version.
