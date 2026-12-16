# Storyboard • Homework L05

**Student:** Saida Akramova
**Track:** B — courier (ready-made demo route)
**Story in one sentence:** A courier accepts a paper order, rides through a wet city, and the final shot shows a delivery-tracking map.

The clips are supplied examples from `L05/demo_veo_showcase/`, not newly generated footage. Their original prompts and key frames were not supplied. The descriptions below summarize what is visible; they do not claim to reproduce the original prompts. The third clip is a map animation rather than a doorstep delivery.

| # | Time in final edit | Visible action | Camera / visual treatment | Key frame file | Prompt / source description |
|---|---|---|---|---|---|
| 1 | 0–8 s | A courier in a yellow jacket and teal backpack accepts a paper bag at a counter, then walks toward the exit. | Indoor medium shots; camera behavior is part of the supplied clip and is not documented. | Not supplied; demo clip. | Original prompt unavailable. Visible result: paper-bag pickup at a cafe/counter. Source: `videos/shot1.mp4`. |
| 2 | 7.5–15.5 s | The courier pedals a bicycle along a wet city street. | Side view / tracking-style bicycle shot; original camera instruction unavailable. | Not supplied; demo clip. | Original prompt unavailable. Visible result: courier riding through a wet street. Source: `videos/shot2.mp4`. |
| 3 | 15–23 s | A stylized map and delivery-progress interface animate over a city model. No courier or customer handoff is shown. | Animated overhead map / interface; not a live-action delivery shot. | Not supplied; demo clip. | Original prompt unavailable. Visible result: delivery route and progress graphics. Source: `videos/shot3.mp4`. |

The clips are 8 seconds each. The final edit overlaps adjacent clips with approximately 0.5-second crossfades, giving a 23-second runtime. The baseline is the separate `trainwreck_naive_t2v.mp4` lesson example, renamed `videos/00_t2v_baseline.mp4`.

## Proposed controlled prompt (not used to generate the supplied clips)

Use the following same text for both takes of Shot 2 if the comparison is later rerun:

> One continuous side-tracking shot of the same courier riding a bicycle steadily forward along a quiet wet city street in soft daylight. The bicycle wheels rotate forward, the background moves smoothly behind the rider, and the teal backpack shifts subtly with the ride. Keep the rider and bicycle stable and realistic. No logos, readable text, cuts, or additional people.

For a valid comparison, use the same model, duration (8 seconds), resolution (1280×720), aspect ratio (16:9), and all available settings for both takes. Use no start image for the text-to-video take and one approved courier-on-bicycle start image for the image-to-video take; change only the presence of that image. Record the actual image file, settings, outputs, and any visual differences before reporting results. This protocol is a proposal only; neither take was generated for this submission.

## Proposed replacement for Shot 3 (not generated)

The current `shot3.mp4` is a map animation, not a courier delivery. To meet Track B's doorstep-delivery action, replace it with a new 8-second clip using this prompt:

> One continuous static eye-level medium-wide shot at a customer's apartment doorway. The same courier seen in the supplied shots, a short curly-haired woman in a yellow jacket with a teal delivery backpack, gently hands one plain kraft paper bag to a resident standing just inside the doorway. The courier holds the bag handles until the resident takes it; hands and bag remain distinct and stable. Soft natural daylight, realistic restrained movement, no logos, readable text, watermarks, cuts, or additional people.

This is a proposed prompt, not the prompt used for the map demo. The replacement clip has not been generated and is not part of `videos/final.mp4`.
