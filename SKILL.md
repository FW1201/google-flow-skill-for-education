---
name: google-flow
description: Create, compare, revise, organize and export images, videos, characters, scenes and custom tools through the Google Flow browser interface. Use when the user requests Flow production or workflow testing.
metadata:
  version: 0.6.0
---

# Google Flow

Operate the user's identified Flow tab and complete the requested creative output. Inspect current controls: account availability, models, costs and duration options change. The bundled evidence records observed behavior, not a promise that every account has the same features.

## Route the work

- Generation, references and export: read [interface.md](references/interface.md).
- Repeated quality improvement or model comparisons: read [video-testing.md](references/video-testing.md).
- Recurring people/objects, interacting subjects or multi-shot visual logic: read [continuity.md](references/continuity.md).
- Optional ElevenLabs narration/recitation or voice conversion, when requested: read [elevenlabs-optional.md](references/elevenlabs-optional.md).
- Native versus local editing decisions, three-platform limits and advanced post-production: read [platform-workflow.md](references/platform-workflow.md).
- Multi-scene films, external narration, Chinese captions or partial revisions: read [production-handoff.md](references/production-handoff.md).
- Characters, scene editing, collections and custom tools: read [assets-and-tools.md](references/assets-and-tools.md).
- Missing editor controls, slow jobs or downloads: read [browser-recovery.md](references/browser-recovery.md).
- Evidence and current validation limits: read [validation.md](references/validation.md). Do not describe unexecuted plans as tested strategies.

## Optional external audio

ElevenLabs is an opt-in companion, not a prerequisite for this skill. Keep it off for visual-only work, user-supplied audio or Flow-native sound unless the user selects it. A request for narration alone does not select a paid provider: propose ElevenLabs only when useful and resolve provider/budget authorization before charges; retain an existing explicit choice without asking again. When selected, follow [elevenlabs-optional.md](references/elevenlabs-optional.md) and load the relevant installed ElevenLabs skill/tools. Keep canonical display text, speech input, audio assets, timing and acceptance state separate. Missing access blocks only the requested external-audio stage; continue independent authorized visual work and clearly report the missing audio. Do not add a required connector dependency or force account setup into ordinary Flow tasks.

## Production workflow

1. Derive the brief from the user's request: subject, audience, ratio, length, sound/dialogue, style, source assets and output destination. Resolve unspecified creative details with reasonable choices; ask only when the answer would materially change the work. For series, identify the subject and style attributes that must remain stable. For recurring people/objects, define identity anchors and a per-shot state ledger: appearance, wardrobe, prop ownership, positions, action, weather/time and permitted changes. For narration-led work, record the timing contract, literal visual anchors and pronunciation acceptance before scaling up. Preserve the user's requested plan-before-production boundary; later authorization remains valid.
2. Select or create the project, then record its name and URL. Use a separate clearly named experiment project for exploration that the user requested. Preserve unrelated assets.
3. Inspect the live generation settings and displayed cost. For controlled comparisons, prefer direct generation with one output per submission. Agent mode is useful for broader natural-language composition, but verify the proposed operations before spending credits. Respect an existing budget authorization; otherwise establish the scope before costly iterative testing. Track provider budgets separately with their actual billing units, include estimates and revisions, and reserve room for defect correction. Do not equate tokens, characters, credits and currency or assume a free image/reference is always free. Never treat a default option or elapsed time as approval after an action has been rejected.
4. Build a prompt around one main action, one camera movement, concrete visual anchors and explicit audio intent. Keep scene identity and reference assets constant during a model comparison. For frame-conditioned work, describe the motion from the supplied frame; for ingredient work, describe the role of each reference. Use available UI modes rather than guessing hidden parameters.
5. Submit once. Record the model, mode, ratio, requested duration/resolution, output count, prompt, references, displayed cost and resulting card or job handle. Poll that job while it is live. A render card is not completion.
6. Inspect each completed candidate visually and, for video, in playback with audio when the session permits listening. Check motion, object permanence, physical interactions, camera continuity, exact text, sound and final composition. Review character/prop details within each clip and across cuts, including movement direction, gaze, handoffs, contact, occlusion, lighting and narrative cause/effect. Record timestamps and distinguish intended transitions from unexplained contradictions. Download promising candidates and verify actual dimensions/duration/decodability. For poetic or historical imagery, verify materials, wardrobe, props and depicted actions against the literal words as well as mood. The helper `scripts/inspect_media.py` records technical facts; it cannot judge creative quality or the meaning of the audio. Mark unreviewed audio as unknown.
7. Iterate against a named defect or uncertainty. Change one relevant factor for comparisons, then retest. Record the generated asset ID or editor URL at submission/completion; Flow's media grid may not show the model later, and card order can change. Never infer per-asset model identity from position alone. Stop within the budget when the agreed criteria are met and a focused revision no longer improves the observed result. Describe the winner as best among the tested candidates for this brief.
8. Assemble scenes or use a tool when the deliverable benefits from it. Inspect Flow native editing/Tools first; hand unmet precision, captions, mixing or reproducibility needs to available Codex tooling under [platform-workflow.md](references/platform-workflow.md). Product documentation is not proof that the current account/connector exposes an operation. Confirm that edits persist and exported files correspond to the final selected revision. For partial revisions, preserve accepted tracks and scenes; after voice changes, re-time captions instead of forcing every phrase into old cue windows. Return the actual media, project link, useful settings and material limitations. A generated or decodable final file is a delivery state, not proof of pronunciation acceptance. Leave unresolved listening checks explicit.

## Execution boundaries

Use the browser controls available in the session. Ground locators in the current accessibility tree, DOM or screenshot; do not hard-code node numbers, account identifiers or private asset URLs in reusable instructions. Read the active upload guidance before submitting files. Existing permission to create a video does not authorize unrelated account, billing, sharing or privacy changes. Follow the live browser approval policy; if automatic review rejects a paid operation, preserve its prepared prompt and wait for the required explicit authorization rather than switching tools to submit it.

Keep the local user's installed skill in their canonical skills directory. The repository is its versioned source package. Keep private session details and generated media out of public repositories; verify requested GitHub privacy before pushing.
