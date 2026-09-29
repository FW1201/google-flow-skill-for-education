# Controlled video improvement

This is an execution protocol. No model-quality winner has been established by this package yet; see validation.md.

## Define quality before spending

Set observable acceptance criteria suited to the brief. For the lantern test: exactly one lantern, stable paper shape, continuous slow ascent, no invented cuts, coherent camera movement, stable roofs and mountains, plausible reflections, requested ambience and no unwanted speech/text. A quality label or high resolution alone does not prove these criteria.

Use one prompt across models for an initial comparison. Keep ratio, output count, references and comparable duration constant where the UI allows it. Record differences that cannot be controlled. A single sample is a candidate comparison, not a statistical model ranking.

## Experiment sequence

1. Produce a low-cost baseline with the intended duration and final-use framing. Inspect the whole clip before changing anything.
2. Compare a second available model with the same brief. Reserve budget for at least one defect-driven revision and final export.
3. If identity/composition varies, test a reference image as a starting frame. Inspect what changed relative to the text-only baseline.
4. If motion or camera instructions conflict, simplify to one action and one movement. If the ending is wrong, state the intended final position or test an end frame when available.
5. Re-run the most promising revised configuration if variability is consequential and budget permits. Do not keep generating merely to exhaust a quota.

Example baseline prompt, not yet video-tested:

> An 8-second cinematic single continuous shot, 16:9, photoreal. Blue hour immediately after rain in a quiet historic mountain town in Taiwan. One ivory paper sky lantern with a warm amber flame begins hovering 40 cm above a wet stone terrace. Over the shot it rises slowly and steadily by about two metres, drifting slightly right; the same single lantern retains its shape and paper folds throughout. The camera performs one very slow dolly forward with a gentle upward tilt to follow it, revealing layers of traditional tiled rooftops and misty green mountains. Cool blue ambient light, warm practical window lights reflected in puddles, realistic damp stone and translucent paper, restrained cinematic contrast, 35mm natural perspective. End with the lantern still visible against the open blue sky. Sound: quiet evening insects, gentle distant wind and subtle paper rustle; no dialogue or music. No cuts, no speed ramps, no additional floating lanterns, no people, no signs or on-screen text.

## Record facts and judgments separately

For each candidate record: ID, project asset URL, status, prompt, model, reference IDs, settings, quoted credit cost, actual file properties, playback observations and next decision. Count retries in the budget; do not assume failed jobs are free or refunded without checking.

Optional manual 1–5 ratings may cover composition, temporal consistency, physical realism, prompt adherence and sound. Use null for unreviewed criteria. Attach concrete observations and timestamps to defects. A contact sheet supports visual sampling but does not verify motion or sound.

Declare a best tested candidate only after full playback and technical verification. If credits, authorization or access block a meaningful comparison, report that limit and keep the unresolved gate open.
