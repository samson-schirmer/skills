---
name: remove-text-overlay
description: Removes text, logos, or graphic overlays that the user added to their own image (draft watermarks, placeholder logos, captions). Trigger on "/remove-overlay", "/clean-overlay", "remove my watermark", "remove the text I added" on an uploaded image. Requires an uploaded image the user confirms is their own. Do NOT use this to strip stock-photo watermarks (e.g. Shutterstock/Getty/Adobe Stock) or attribution marks from third-party imagery — that's licensing circumvention and out of scope for this skill.
---

# Remove Text/Logo Overlay (own assets only)

## When to use
User types `/remove-overlay` or asks to clean up a text/logo overlay on an uploaded image.

## Scope check — do this first
Ask (or confirm from context) whether the overlay is something the user added themselves (e.g. a Little Epics draft watermark, a placeholder logo on a work-in-progress asset) versus a stock photo agency watermark (Shutterstock, Getty, Adobe Stock, iStock, etc.) or third-party attribution mark. If it's the latter, decline and explain why: removing a licensing watermark from stock imagery is copyright circumvention, not a formatting cleanup, regardless of the intended downstream use.

## Steps (own-asset case only)
1. Confirm an image is attached and it's the user's own draft/asset.
2. Use this exact prompt:

```
Keep the image as is and only remove logos, watermarks, or text overlays that I added to this image myself. Keep the image clean and preserve the original content. STRICT RULE: Do not change the face, hair, expression, posture, composition, or background.
```

3. If FLORA MCP is available, `tool_search` for "FLORA execute" and run against the uploaded image. Otherwise output the prompt for manual use.
