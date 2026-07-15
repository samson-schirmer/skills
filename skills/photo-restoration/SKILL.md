---
name: photo-restoration
description: Restores a damaged, faded, torn, scratched, or black-and-white archival photo with period-accurate reconstruction and upscaling. Trigger on "/restore", "/photo-restoration", "restore this old photo", "fix this scratched/torn photo" on an uploaded image. Requires an uploaded image.
---

# Photo Restoration

## When to use
User types `/restore` or asks to restore an old/damaged photo.

## Steps
1. Confirm an image is attached.
2. Use this exact prompt:

```
Restore this photo with period-accurate techniques, addressing age-related issues such as blurring, damage, fading, scratches, tears, folds, worn-out areas, or being black and white. First identify the approximate era and original photographic process to ensure historically accurate restoration. Gently sharpen soft edges and facial features without overdoing it, smooth out grain/noise if present, and reconstruct missing parts with realistic textures matching the original. If color is added, bring it in naturally and true to the era's photographic technology. Balance colors, adjust brightness/contrast, maintain original tonality. Preserve natural grain patterns and do not change the composition. Upscale to a higher resolution for clarity, outputting a photo-realistic, professionally restored result.
```

3. If FLORA MCP is available, `tool_search` for "FLORA execute" and run against the uploaded image. Otherwise output the prompt for manual use.

## Notes
- "Reconstructing missing parts" on a badly damaged photo of a real, identified person is inference, not fact — if a large portion of the face is destroyed, flag to the user that the restored region is the model's best guess, not a verified recovery of what was actually there.
