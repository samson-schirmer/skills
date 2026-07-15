---
name: eyes-open-fix
description: Opens closed or partially-closed eyes in a photo while preserving everything else. Trigger on "/eyes-open", "eyes open fix", "fix closed eyes", or when the user uploads a group photo and asks to fix someone blinking. Requires an uploaded image in the conversation.
---

# Eyes Open Fix

## When to use
User types `/eyes-open` or asks to fix closed/blinking eyes in an uploaded photo.

## Steps
1. Confirm an image is attached in the conversation. If not, ask for one (do not proceed without it).
2. Use this exact prompt (do not modify the wording — it's tuned to prevent over-editing):

```
In the uploaded photo, detect every person whose eyes are fully or partially closed and open only those eyes. Preserve each person's original eye shape, eyelid crease, iris color, pupil size, gaze direction, and the lighting on their face. Keep all facial structure, expression, skin texture, pores, hairstyle, head tilt, and camera angle exactly as they are. Do not remove eyeglasses, reflections, or shadows. Do not add, remove, or reposition any person. Do not enlarge, brighten, or sharpen the eyes beyond what matches the rest of the face. The final image must look like a single real photograph taken at the same moment, with everyone's eyes naturally open and consistent with the original scene.
```

3. If a FLORA MCP connection is available, call `tool_search` for "FLORA execute" to load the tool, then run this prompt against the uploaded image using an image-edit-capable model (Nano Banana 2 is the default choice for identity-preserving edits). Pass the image as input reference.
4. If no FLORA connection is available, output the prompt as a ready-to-paste block and tell the user to run it in Flora themselves.
5. Return the result image inline if the tool call produces one.

## Notes
- This is an identity-preserving edit — never let the model "beautify" while it's in there. If the output changes anything beyond the eyes (skin, hair, expression), re-run once with the same prompt; if it still drifts, tell the user the model isn't respecting the constraint rather than silently accepting a bad result.
