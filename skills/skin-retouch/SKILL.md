---
name: skin-retouch
description: Removes temporary skin blemishes (acne, redness, under-eye darkness) from a photo while preserving skin tone, texture, freckles, and identity. Trigger on "/skin-retouch", "retouch skin", "clean up my skin", or "remove blemishes" on an uploaded photo. Requires an uploaded image and works only on the subject's own photo or a photo they have rights/consent to edit.
---

# Skin Retouching

## When to use
User types `/skin-retouch` or asks to clean up temporary skin imperfections on an uploaded photo.

## Consent check
Only run this on the user's own photo, or a photo where they've indicated they have the subject's consent (e.g. their own product photography, their own portrait). If it's unclear whose photo this is and the subject looks like a specific real, identifiable third party, ask first.

## Steps
1. Confirm an image is attached.
2. Ask (briefly, once) if there's anything specific to target (acne/redness/under-eye) or default to "all temporary blemishes."
3. Use this exact prompt:

```
Professional skin retouching with imperfection correction. Remove [pimples/acne/blackheads/temporary spots/redness/under-eye darkness] from facial skin. Intelligent smoothing that preserves natural pores, fine lines, and authentic skin texture, with no "plastic skin" or airbrushed effect. Fully preserve the original skin tone, undertone, freckles, moles, and permanent beauty marks. Keep eyes, eyebrows, eyelashes, beard, hairline, and individual hair strands precise and untouched. Negative constraints: no face slimming, no eye enlargement, no lip reshaping, no skin smoothing beyond blemish removal, no identity shift.
```

4. Swap the bracketed list to match what the user specified in step 2.
5. If FLORA MCP is available, `tool_search` for "FLORA execute" and run against the uploaded image. Otherwise output the prompt for manual use.

## Notes
- "no identity shift" is load-bearing — if a rerun starts changing face shape, stop and flag it rather than iterating toward a different-looking person.
