# Validation status — 2026-09-30

Live testing used the signed-in user's Flow project with an explicit limit of 500 credits and no purchase. Account balance was 1,050 before the experiment and 798 after six video submissions: 252 credits consumed. Quoted costs were Omni 12, Veo Quality 100, Veo Fast 20, Veo Lite 10, a Lite start-frame revision 10, and a Quality start-frame revision 100. Costs and model availability can change by account and date.

| Capability | Evidence | Status |
| --- | --- | --- |
| Project and media organization | Named Flow Lab project, generated image/video cards, named scene, saved custom tool | Verified |
| Direct video settings | Model, 影格/素材, 16:9, x1, live quoted credits observed | Verified in this account |
| Image generation | Nano Banana 2 still I01, 16:9, quoted 0 credits; JPEG 1376×768 inspected | Verified |
| Text-to-video | Four baseline submissions, each ready, downloaded; Omni identified as V01 | Verified |
| Per-model baseline ranking | Non-Omni card pages did not expose a dependable model label after submission | Attribution unresolved |
| Start-frame conditioning | I01 selected as 開始 frame; V05 Lite and V06 Quality generated from identical prompt | Verified |
| Video file integrity | All six originals decoded; each 8 s, 1280×720, H.264 24 fps plus AAC stereo 48 kHz | Verified technical properties |
| Visual comparison | Two-frame-per-second contact sheets for all clips; V05/V06 also played side by side in custom tool | Sampled visual review |
| Audio meaning | Audio streams exist and decode, but requested ambience/no speech was not independently heard or transcribed | Open |
| Scene assembly/export | V06 added as one eight-second clip; exported scene MP4 matched V06 SHA-256 byte for byte | Verified |
| Custom tool | Saved/reopened Film Compare Lab; loaded two Flow videos, displayed 1280×720 and 8 s, and played side by side | Core preview verified |
| Custom-tool JSON export | Download button clicked, but no JSON appeared in the observed Downloads folder | Unverified / possible tool defect |
| Characters and templates | UI/catalog inspected; no representative generated character or template media output | UI only |

## Chosen output and limits

V06, **Veo 3.1 Quality with I01 as start frame**, was chosen as the best visual composition in this experiment. The lantern stayed complete and rose through the open blue sky while the terrace, roofs and mountains remained coherent in sampled frames and side-by-side playback. V05 Lite made the lantern more prominent; both were viable. The preferred original file had SHA-256 `0c1819f4e722e319b5322db96c8f17a5709b60d5d3db049555d7cc5109095872`; the Flow scene export had the same hash. The tested result is not a universal model-quality claim or a statistical comparison.

Reference still: [I01-reference.jpg](../evidence/I01-reference.jpg). Comparative sampled frames: [V05-contact.jpg](../evidence/V05-contact.jpg) and [V06-contact.jpg](../evidence/V06-contact.jpg). Original MP4s and private project/session details remain in the user's local task artifacts rather than this source package.

The helper `scripts/inspect_media.py` checks media structure and decode integrity. Its synthetic fixture test verifies only the script; the real Flow files are the evidence for video generation. Do not turn a passing decode or visible audio waveform into a claim that sound content is correct.


## Poetry-film retrospective — 2026-10-06

This section is reconstructed from the production conversation. The original task directory was absent during the skill update, so its files, hashes and screenshots were not reverified. It records bounded observations and user feedback, not a new live qualification run.

| Area | Conversation evidence | Limit / resulting decision |
| --- | --- | --- |
| Multi-scene production | First 30 s recitation, later explanation; title and Traditional Chinese captions; about 136.5 s final file reported | Preserve timing contract and separate source text from speech input |
| Budget | 12 Fast clips at observed 20 credits (240), then three replacements (60); Flow total 300 | Dated account-specific costs; maintain revision reserve and separate audio budget units |
| Literal imagery | User rejected a cloth robe for 「一蓑煙雨」; replacement straw cape, staff/grass footwear and slow walking were generated | Reference correctness and moving-clip persistence need independent checks |
| Asset recovery | Individual download observation failed; project ZIP supplied the clips | Validate/archive allowlist; no hidden endpoint replay or paid re-generation |
| Visual-only revision | Original audio stream hash equality was reported after replacement shots | Hash claim is historical; compare current extracted streams when repeating |
| Chinese captions | Font collection face/glyph issue was corrected after rendered inspection | Verify actual face and output, not font filename alone |
| Audio feedback | User repeatedly reported extensive wrong pronunciation after initial voice and alias trials; alternate voices were tested | ASR/timing matches were not sufficient; require listening before calling readings correct |
| v4 IPA route | Chen v4 short IPA sample and complete final voiceover were generated; user subsequently explicitly confirmed pronunciation passed | User listening acceptance for this case; no independent assistant listening verification or general model superiority claim |
| Final alignment | More than 2x per-cue acceleration found; replaced with paragraph timing and new captions | Preserve visuals but adapt captions to new speech; inspect tempo outliers |
| Final render | 1280×720 H.264/AAC/mov_text and full decode reported; user later confirmed Chen + v4 readings | Technical delivery and case-specific user pronunciation acceptance; original artifacts still not reverified in this update |

The reusable lessons are in [production-handoff.md](production-handoff.md) and [browser-recovery.md](browser-recovery.md). No original media, account identifiers or private result URLs are included in this retrospective.


## Continuity guidance update — 0.4.1

The user requested explicit person/object detail consistency and visual logic. [continuity.md](continuity.md) adds identity cards, per-shot start/end-state ledgers, within-clip contact/occlusion checks, cross-cut spatial/causal checks, defect triage and eight behavioral acceptance scenarios. This is a workflow specification checked for structure and links; no new paid generations or independent temporal/creative qualification tests were performed for this update.


## Optional ElevenLabs integration — 0.5.0

The user requested an optional companion mechanism. [elevenlabs-optional.md](elevenlabs-optional.md) specifies opt-in routing, available capability discovery, separate budgets, one-sample pricing/generation, canonical text versus speech input, completion/listening status, mixing and missing-access behavior. Eight behavioral scenarios are listed for future evaluation. The earlier Chen/v4 case has user pronunciation acceptance; the generic optional routing introduced here has only static structure/link/synchronization checks, with no new paid end-to-end qualification run.

## Three-platform workflow — 0.6.0

The user confirmed incorporation of the proposed modules with Google Flow, Codex and ElevenLabs capability boundaries. [platform-workflow.md](platform-workflow.md) records native-first routing, core versus advanced modules, current-documentation versus live/connector support, and explicit technical/visual/listening evidence. Structure, relative links and source/installed/remote synchronization are checked separately; the pending behavioral scenarios have not been executed and no new paid media was generated.
