# Google Flow Skill

Private, evidence-grounded Codex skill for producing and reviewing Google Flow media in the user's browser.

Current package: **0.6.0**. The workflow covers direct image/video generation, text-only model comparisons, image start-frame conditioning, project assets, scenes, custom tools, downloads, recovery, budget control and local verification. The live 2026-09-30 experiment submitted six videos, spent **252 of an authorized 500 Flow credits**, exported a selected eight-second scene and verified its file. See [validation](references/validation.md) for exactly what was tested and what remains uncertain.

Install the skill contents into `~/.codex/skills/google-flow/`; keep repository-only evidence and this README outside the installed skill if desired. Invoke `$google-flow` with a concrete creative brief and a credit budget.

Example: “Use $google-flow in my open Flow tab to create a cinematic 8-second landscape film, compare focused revisions within 500 credits, then download the best tested clip.”

`scripts/inspect_media.py FILE --decode` uses local ffprobe/ffmpeg to report media properties and detect decode failures. It does not score creative quality or verify what the audio contains. The experiment's original MP4s remain in the user's local artifact folder; this repository contains only small visual evidence images.


Version 0.4.0 adds multi-scene narration/caption handoff, literal visual anchors, pronunciation samples before full production, separate provider budget units, partial-revision preservation, paragraph-level re-timing and project-ZIP recovery. The 2026-10-06 retrospective is conversation-derived; Chen v4 pronunciation was subsequently confirmed by the user for this case; independent assistant listening and broader model comparisons remain unverified. See [production handoff](references/production-handoff.md).

Version 0.4.1 adds [character/object continuity and scene logic](references/continuity.md): stable identity anchors, allowed state changes, shot-state ledgers, contact/occlusion review and cross-cut causal/spatial checks. Its behavioral scenarios remain pending live evaluation.

Version 0.5.0 adds an [opt-in ElevenLabs companion](references/elevenlabs-optional.md). Visual-only work, supplied recordings and Flow-native sound do not require the connector. The optional route covers provider/voice/model selection, pricing and single-sample generation, pronunciation acceptance, track integration, caption timing and missing-access handling. No mandatory dependency or new paid test was added.

Version 0.6.0 adds [three-platform capability boundaries and post-production](references/platform-workflow.md): Flow-native-first routing, eight core modules and four need-based advanced modules, optional ElevenLabs audio, explicit runtime/connector limits and rebuildable handoff. Official documentation was checked on 2026-10-06; no new paid or end-to-end behavioral qualification was run.
