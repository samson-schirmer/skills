---
name: golden-hour-relight
description: Relights a photo with warm golden-hour sunlight and color atmosphere while preserving composition, face, hair, and background structure exactly. Trigger on "/golden-hour", "/relight", "warm this up", "golden hour this photo" on an uploaded image. Requires an uploaded image.
---

# Golden Hour Relight

## When to use
User types `/golden-hour` or asks for warm/golden-hour lighting on an uploaded photo.

## Steps
1. Confirm an image is attached.
2. Use this exact prompt:

```
Apply front-side warm sunlight, fully preserving every original detail of the photo except the lighting and color atmosphere. Enhance loose hair strands against the backlight if present. Strict rule: do not change the face, hair, or background structure of the subject. Do not change the composition.
```

3. If FLORA MCP is available, `tool_search` for "FLORA execute" and run against the uploaded image. Otherwise output the prompt for manual use.

## Notes
- Useful for grading consistency across Little Epics scene stills or Xfinity lifestyle shots — mention this as a batch use case if Samson's working through a set of scenes rather than a single image.
