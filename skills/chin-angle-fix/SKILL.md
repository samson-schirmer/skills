---
name: chin-angle-fix
description: Subtly corrects an unflattering low camera angle (exaggerated chin/jawline/nostril shadow) in a photo without altering the subject's actual bone structure or identity. Trigger on "/chin-fix", "/angle-fix", "fix this angle", or "fix my double chin from the camera angle" on an uploaded photo. Requires an uploaded image; use only on the user's own photo or a photo they have consent to edit.
---

# Chin / Camera Angle Fix

## When to use
User types `/chin-fix` (or `/angle-fix`) or asks to correct a low-angle camera distortion on an uploaded photo.

## Consent check
Same as skin-retouch: only for the user's own photo or one they confirm they have rights/consent to edit.

## Steps
1. Confirm an image is attached.
2. Use this exact prompt:

```
Subtly correct the camera angle in this photo, keeping the subject's face, features, identity, and the entire scene otherwise unaltered. If the photo was taken from a low angle creating an exaggerated chin/jawline, subtly adjust the perspective to simulate a slightly higher camera position. Reduce shadow under the chin by simulating better lighting/angle, not by removing anatomy. All corrections must be extremely subtle; the subject must still look exactly like themselves, just photographed from a marginally more flattering angle. Do not change any facial features, do not slim the face, do not alter bone structure.
```

3. If FLORA MCP is available, `tool_search` for "FLORA execute" and run against the uploaded image. Otherwise output the prompt for manual use.

## Notes
- This is a perspective correction, not a face-slimming tool. If output visibly reshapes the jaw rather than just correcting angle/shadow, that's a failure — say so rather than presenting it as done.
