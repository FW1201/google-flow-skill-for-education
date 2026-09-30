# Google Flow Skill

Private, evidence-grounded Codex skill for producing and reviewing Google Flow media in the user's browser.

Current package: **0.3.0**. The workflow covers direct image/video generation, text-only model comparisons, image start-frame conditioning, project assets, scenes, custom tools, downloads, recovery, budget control and local verification. The live 2026-09-30 experiment submitted six videos, spent **252 of an authorized 500 Flow credits**, exported a selected eight-second scene and verified its file. See [validation](references/validation.md) for exactly what was tested and what remains uncertain.

Install the skill contents into `~/.codex/skills/google-flow/`; keep repository-only evidence and this README outside the installed skill if desired. Invoke `$google-flow` with a concrete creative brief and a credit budget.

Example: “Use $google-flow in my open Flow tab to create a cinematic 8-second landscape film, compare focused revisions within 500 credits, then download the best tested clip.”

`scripts/inspect_media.py FILE --decode` uses local ffprobe/ffmpeg to report media properties and detect decode failures. It does not score creative quality or verify what the audio contains. The experiment's original MP4s remain in the user's local artifact folder; this repository contains only small visual evidence images.
