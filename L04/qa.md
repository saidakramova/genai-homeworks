# L04 QA

## Track: B — courier character

## Traits that must be preserved
1. Short dark-auburn curls.
2. Round black eyeglasses.
3. Mustard-yellow rain jacket with one broad charcoal reflective stripe on each upper sleeve.
4. Teal roll-top backpack with a small plain white circular patch.
5. Dark charcoal trousers and white low-top trainers.

## Per-shot check

| Image | Traits preserved (1–5) | What drifted | Iterations needed |
|---|---|---|---:|
| `04_character_sheet.png` | 1 ✓ 2 ✓ 3 ✓ 4 ✓ 5 ✓ | No major anchor drift across the four views. | 1 |
| `01_free.png` | 1 ✓ 2 ✓ 3 ✓ 4 ✓ 5 ✓ | The short prompt left the exact pose, framing, building details, and bicycle placement to the model. | 1 |
| `02_structured.png` | 1 ✓ 2 ✓ 3 ✓ 4 ✓ 5 ✓ | No major anchor drift; the structured prompt gave more control over framing and scene details. | 1 |
| `03_gemini.png` | 1 ✓ 2 ✓ 3 ✓ 4 ✓ 5 ✓ | Wide 16:9 framing followed the requested composition. | 1 |
| `03_chatgpt.png` | 1 ✓ 2 ✓ 3 ✓ 4 ✓ 5 ✓ | The result was a tighter 5:4 crop than Gemini's wide frame; the character and scene remained recognizable. | 1 |
| `05_customer_door.png` | 1 ✓ 2 ✓ 3 ✓ 4 ✓ 5 ✓ | The resident is an additional person explicitly allowed by this scene prompt. | 1 |
| `06_break.png` | 1 ✓ 2 ✓ 3 ✓ 4 ✓ 5 ✓ | No major anchor drift observed. | 1 |
| `07_break_mug_swap.png` | 1 ✓ 2 ✓ 3 ✓ 4 ✓ 5 ✓ | The paper cup was replaced by a red lidded travel mug and the courier stayed recognizable. However, the edit also turned on park lamps, changing the lighting; therefore this is not a perfectly isolated one-object edit. The separate blue-hour experiment did not visibly change the time of day and is not presented as a completed edit. | 1 |

## Free-form vs structured

In the free-form version, the model chose the precise pose and framing, the apartment entrance's appearance, where the bicycle sat in the frame, and the overall color treatment. The structured version specified an eye-level full-body 35mm view, the courier in the left third, the doorway on the right, and soft morning light, so those choices were less open-ended.

## Two services, one prompt

| Criterion | Gemini (Nano Banana 3) | ChatGPT image generation |
|---|---|---|
| Prompt following | Preserved the requested character and wide 16:9 scene. | Preserved the requested character and apartment/bicycle scene, but returned a tighter 5:4 composition. |
| Text in image | No unwanted readable text observed. | No unwanted readable text observed. |
| Character preserved | All five listed anchor traits remained recognizable. | All five listed anchor traits remained recognizable. |
| Aesthetics | Documentary-style scene with the requested wide framing. | Polished documentary-style scene, with a more centered/tighter crop. |
| Verdict | I would pick Gemini for this prompt because its wide framing better matched the requested composition. | A good result, but the crop was less faithful to the specified wide frame. |

The same structured prompt was used for both services. ChatGPT did not display a model name in its interface.
