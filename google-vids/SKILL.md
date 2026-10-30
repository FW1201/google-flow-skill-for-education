---
name: google-vids
description: Plan, create, edit, and review videos in Google Vids, especially scene and timeline editing of existing projects. Use the live Vids interface for account-specific controls; AI generation is an optional production aid.
metadata:
  short-description: Plan and edit videos in Google Vids
---

# Google Vids

Use the user's identified Google Vids tab and make decisions from the visible project state. Default to the existing project when the user names one; preserve accepted scenes and tracks during revisions. Do not treat the Flow skill's CLI, project model, or generation controls as Vids capabilities.

## Workflow

1. Clarify the deliverable from the request: purpose, audience, platform/aspect ratio, target duration, source material, narration/captions, style, and export/share destination. Choose reasonable defaults for minor omissions.
2. Inspect the current Vids page and available controls. Confirm whether this is the home screen or an open editor, and whether the requested feature is visible for this account. Do not infer that an account has a feature because it appears in documentation.
3. Plan scenes before detailed editing. Give each scene one communication job; make a brief shot/scene outline with approximate duration, image/action, on-screen text, voice/audio, and transition intent. Treat Vids as a scene-based editor with object timing, not as a frame-accurate non-linear editor.
4. Edit the existing project with native Vids controls. Inspect the canvas and timeline after each meaningful operation. Preserve originals and accepted work; use a copy when the user requests an alternate version or a risky structural experiment.
5. Use AI video generation only where it solves a defined visual need or where the user requests it. Prepare a focused prompt with subject, action, setting, camera, lighting, mood and audio intent; reference images should establish identity/style while the prompt explains the motion. Check the live duration, aspect ratio, account availability, and any displayed generation allowance before submission. Inspect the result before inserting it into the edit.
6. Preview the whole video, then inspect scene joins, text, captions, narration audibility, music balance, and timing. This skill's completion bar is the measurable checklist in [Video quality acceptance](references/video-planning-and-editorial-practice.md#video-quality-acceptance). Export when requested; verify the exported artifact if accessible. A completed export dialog alone is not media QA.

## Choose the relevant guide

- For live controls and step-by-step UI operations, read [Vids interface and editing](references/vids-interface-and-editing.md).
- For story structure, shot planning, AI prompting, and editorial decisions, read [Video planning and editorial practice](references/video-planning-and-editorial-practice.md).
- For browser automation choice and grounded interaction, read [Browser operation](references/browser-operation.md).

## Operational boundaries

- Ground actions in the current accessibility tree, DOM snapshot, or screenshot. Reinspect after navigation, modal changes, selection changes, and timeline edits. Never reuse stale element indices or guess coordinates when a semantic target is available.
- Browser automation may rearrange, trim, overwrite, export, or share a user's work. Make only changes covered by the request; pause before sharing, publishing, or changing access. Use a copy for substantial alternatives.
- AI output is a candidate, not an approved edit. Review each generated clip in context before insertion/retention. Record observed settings, revisions, defects, and checks; never claim an unperformed visual or audio review.
- Google Vids features vary by account, region, rollout and plan. Treat official documentation as a navigation guide, then confirm the live UI. Current official reference links are in the editing guide.
- Prefer Computer Use for the user's already-authenticated Chrome session unless Playwright CLI can demonstrably attach to that same session. A separate browser context may not have the user's login, open project, or extension state.
- Be precise about caption type: **styled captions** are visual text effects; **closed caption tracks** are playback-toggleable timed cues; **on-canvas text** is design content. Do not call a caption track a transcript unless it accurately transcribes spoken audio. If there is no speech, label the captions as editorial/on-screen guidance.
