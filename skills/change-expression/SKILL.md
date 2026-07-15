---
name: change-expression
description: Changes a subject's facial expression (e.g. to smiling) in a photo while preserving identity, bone structure, lighting, pose, and background exactly. Trigger on "/change-expression", "/make-smiling", "make them smile", "change the expression" on an uploaded image. Requires an uploaded image; use only on the user's own photo, an illustrated/fictional character, or a photo they confirm they have the subject's consent to edit. Do not use on a real, identifiable third party without that confirmation.
---

# Change Expression

## When to use
User types `/change-expression` or asks to change a subject's expression in an uploaded photo.

## Consent check
If the subject is a real, identifiable person other than the user, confirm consent before proceeding. Fictional/illustrated characters (e.g. Little Epics character sheets) don't need this check.

## Steps
1. Confirm an image is attached.
2. Ask what target expression is wanted if not specified (smiling / neutral / surprised / etc.) — default to smiling if the user doesn't say.
3. Use this exact prompt, filling in the target:

```
Change the facial expression of the person in this photo to [TARGET]. Keep the person's identity, age, bone structure, face shape, eye shape, nose, lips, and jawline exactly as in the original. Preserve skin texture, pores, freckles, moles, facial hair, and hairstyle. Adjust only the muscles involved in the new expression — mouth, cheeks, eyes, eyebrows — so the change looks anatomically natural. Show teeth only if appropriate, consistent with the person's real teeth shape/color. Preserve original lighting direction, shadows, skin tone, and color grading. Do not change head position, pose, gaze direction, clothing, or background.
```

4. If FLORA MCP is available, `tool_search` for "FLORA execute" and run against the uploaded image. Otherwise output the prompt for manual use.
