# Video Acceptance • Homework L05

**Review scope:** Spot-check of the supplied clips and final edit at the timecodes noted below. The source clips have no supplied L04 key frames, prompts, or generation settings, so reference matching and controlled prompt comparisons cannot be verified.

| # | Checklist item | Shot 1 | Shot 2 | Shot 3 | T2V baseline | Notes |
|:-|:---|:-:|:-:|:-:|:-:|:---|
| 1 | Hands and objects in contact: no merging or vanishing | Partial | N/A | N/A | Partial | Shot 1: the paper bag remains visible through the counter handoff and walk-away in the sampled frames (00:01, 00:04, 00:07). Baseline: bag appears in the cafe scene; no complete contact review. |
| 2 | Text and numbers: readable and stable | N/A | ✗ | ✗ | ✗ | Shot 2: distorted storefront lettering is visible near 00:07. Shot 3: interface text and changing numbers are visible around 00:01, 00:04, and 00:07. Baseline: branded backpack at 00:01 and phone-map graphics around 00:07 are outside the intended unbranded continuity. |
| 3 | Face and clothing match the L04 reference | Not verifiable | Not verifiable | ✗ | ✗ | No L04 reference image is included. Shot 3 has no courier throughout 00:00–00:08. At 00:01 the baseline shows a blue uniform and branded bag, unlike the yellow-jacket/teal-backpack appearance of the supplied courier shots. |
| 4 | Motion: speed and direction; camera moves as asked | Partial | Partial | N/A | ✗ | Shot 1 shows a pickup and walk-away; shot 2 shows forward bicycle travel, but original camera directions are unavailable. Shot 3 animates a map rather than courier motion. The baseline changes from a cafe scene to a handlebar/phone view. |
| 5 | First frame matches the approved key frame | — | — | — | No key frame | Key frames were not supplied for these demo clips; the baseline is text-to-video. |

| # | Checklist item | Join 1 → 2 | Join 2 → 3 | Notes |
|:-|:---|:-:|:-:|:---|
| 6 | Shot joins: light and colour match | ✗ | ✗ | Around 00:07.5–00:08.0, the warm indoor cafe crossfades into a cool, wet street. Around 00:15.0–00:15.5, the street crossfades into a dark, stylized map interface. Both transitions are visible, but the scenes do not match in lighting, colour, or visual style. |

## Text-to-video baseline vs image-to-video

This is not a controlled comparison: the baseline is the separate `trainwreck_naive_t2v.mp4` example, while `shot2.mp4` is a bicycle-riding example. Their original prompts, model, and generation settings are unavailable, so differences cannot be attributed to text-to-video versus image-to-video. The baseline changes from a cafe scene to a handlebar/phone-map view and shows a different uniform and prominent branding; the ride clip keeps the courier on a bicycle in a wet street.

**How to run the controlled comparison:** Use the proposed Shot 2 prompt in `storyboard.md` verbatim for both takes, in the same model and with matching duration (8 seconds), resolution (1280×720), aspect ratio (16:9), and other settings. Generate one take without a start image and one with the approved courier-on-bicycle image; change only that input. Then compare the first frame, courier appearance, bicycle/wheel motion, background continuity, and unintended text, recording observed differences and timecodes. This is a recommended procedure, not a result: no controlled pair was generated here.

## Service comparison

No second-service clip is included, and the exact service/model for the supplied examples is not documented.

## Conclusion

The assembly is within the required duration, but the sequence does not show the planned doorstep handoff: its third shot is a map animation. If revising the story, replace that shot with a courier-to-customer handoff and use a consistent reference frame for the courier across all three shots. Remove or avoid the distorted storefront lettering and branded baseline details, and colour-match the cafe, street, and final scene before export. The absent prompts and key frames prevent a reliable controlled comparison or reference-match claim.
