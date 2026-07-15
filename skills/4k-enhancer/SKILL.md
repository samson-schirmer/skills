---
name: 4k-enhancer
description: Upscales/enhances a photo to high resolution with strict fidelity to the original (no reshaping, no beautification, no hallucinated detail). Trigger on "/4k-enhancer", "/upscale", "enhance this photo", "4k this", or when the user wants a higher-resolution version of an uploaded image without altering content. Requires an uploaded image.
---

# 4K Enhancer

## When to use
User types `/4k-enhancer` (or `/upscale`) or asks to enhance/upscale an uploaded photo while keeping it true to the original.

## Steps
1. Confirm an image is attached. If not, ask for one.
2. Use this exact prompt:

```
Ultra-high-resolution enhancement based strictly on the provided reference image. Absolute fidelity to original facial anatomy, bone structure, identity, and proportions, including the exact shape of eyes, nose, lips, and jawline. Preserve expression, gaze, pose, camera angle, framing, focal length, and perspective with zero deviation. Clothing, accessories, hair, skin, and background must remain unchanged in structure, placement, and design. Recover fine-grain detail with natural realism. Enhance pores, fine lines, hair strands, eyelashes, fabric weave, stitching, and material edges without stylization. Maintain original color science, white balance, and tonal relationships exactly. Lighting direction, intensity, contrast, and shadow behavior must match the source precisely. No relighting, no reshaping, no expanded dynamic range. Remove only compression artifacts, JPEG blocking, and chroma noise. Preserve natural film grain and authentic texture if present. Apply controlled sharpening and high-frequency detail reconstruction. No smoothing, no plastic skin, no artificial gloss, no beauty filter effects. Negative constraints: no warping, no drift, no identity shift, no added or missing anatomy, no altered hands, no distortions, no perspective shift, no text or graphics, no hallucinated detail, no stylized rendering, no over-sharpening halos.
```

3. If not a portrait/person (e.g. a Little Epics illustrated scene), still use this prompt as-is — the "facial anatomy" language is inert on non-face content and the rest of the fidelity constraints still apply. Optionally mention Magnific Precision Upscale as the Flora node best suited for this if Samson's using Flora directly.
4. If FLORA MCP is available, `tool_search` for "FLORA execute" and run the upscale against the uploaded image (Magnific Precision Upscale preferred for photoreal, Recraft/standard upscale for illustration).
5. Otherwise, output the prompt block for manual use.

## Notes
- This is a fidelity operation, not a beautification one. Don't let output "improve" a face beyond resolution — flag it if it does.
