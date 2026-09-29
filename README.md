# Google Flow Skill

Private, evidence-grounded Codex skill for operating Google Flow in the user's browser.

Current package: **0.2.0-alpha.1**. The installed first version has been expanded with direct-mode controls, image generation/download evidence, scene and character navigation, a tool catalog, recovery guidance and a controlled video testing protocol. Video generation and best-quality claims remain unverified pending explicit credit authorization. See [validation](references/validation.md).

Install the skill contents into `~/.codex/skills/google-flow/`; keep repository-only evidence and this README outside the installed skill if desired. Invoke `$google-flow` with a concrete creative brief and a credit budget.

Example: “Use $google-flow in my open Flow tab to create a cinematic 8-second landscape film, compare focused revisions within 500 credits, then download the best tested clip.”

`scripts/inspect_media.py FILE --decode` uses local ffprobe/ffmpeg to report real media properties and detect decode failures. It does not score creative quality or prove that audio meets the prompt.
