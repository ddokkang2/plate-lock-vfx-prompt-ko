---
name: plate-lock-vfx-prompt-ko
description: Turn a source-video edit request into a production-ready Korean VFX prompt that changes only the named area while preserving the original plate, camera path, people, objects, timing, lighting, and texture. Use for video-to-video editing, plate-locked impacts, explosions, smoke, debris, or structural collapse. Do not use for new-scene storyboards or broad restyling.
license: MIT
metadata:
  author: ddokkang2
  version: "1.0.0"
---

# Plate-Lock VFX Prompt KO

Write a copy-ready Korean video-editing prompt that protects the source plate and changes only the user's authorized target.

## Use the right mode

- `ADD_FX`: add an effect to the existing plate, such as impact, flame, smoke, dust, sparks, or debris.
- `TRANSFORM_EXISTING`: transform an existing building, vehicle, prop, or environment region without redesigning unrelated elements.

Do not use this skill for a newly invented scene, a storyboard, or whole-video style transfer.

## Gather the minimum facts

Identify the source shot, authorized target and region, protected elements, trigger time, allowed interactions, forbidden changes, frame rate when timing uses frames, and destination model when named.

- Keep user-provided frames and seconds exactly as given.
- Do not invent an FPS, frame number, duration, camera move, or subject reaction.
- If missing information materially changes the edit, place one concise `[확인 필요]` line before the prompt. Otherwise use neutral relative timing.

Read [references/prompt-schema.md](references/prompt-schema.md) whenever constructing the final prompt.

## Resolve contradictions before writing

Build three internal lists: `CHANGE`, `KEEP`, and `FORBID`.

1. A specific authorized change applies only to its named object, region, and time.
2. Everything outside that exception remains protected.
3. Never silently resolve a conflict that changes the requested result.

Examples of real conflicts:

- “Keep the rails unchanged” conflicts with “create rail fragments and a crater.”
- “Keep the person fully visible” conflicts with “dense dust passes in front of the person.”
- “Preserve the base lighting” does not forbid brief, local interactive light caused by an authorized explosion.

When a conflict exists, state it under `[확인 필요]` and provide the safest non-destructive draft when useful. Read [references/physics-and-conflicts.md](references/physics-and-conflicts.md) for effect-specific resolution rules.

## Lock time, camera, and space

- Treat the source camera motion, lens, framing, perspective, parallax, focus behavior, motion blur, stabilization, and image texture as protected unless the user explicitly changes one.
- Anchor FX to the source surface and scene depth so it does not slide in screen space as the camera moves.
- Respect foreground mattes, occlusion order, contact shadows, reflected light, and depth-dependent smoke.
- Preserve each protected person's identity, silhouette, pose, gaze, gesture, path, speed, and timing. Do not make them react unless requested.
- Treat “frame-accurate” as a production requirement, not a guaranteed result from a text prompt.

## Write the deliverable

Put the copy-ready prompt first. Use these blocks in this order:

1. `[수정/변경 대상]`
2. `[보존 항목 (Keep Unchanged)]`
3. `[타이밍 및 FX 연출]`
4. `[카메라·공간·오클루전 고정]`
5. `[인물/오브젝트 동작 일치]`
6. `[금지 사항]`
7. `English Execution Prompt`
8. `Negative Prompt`
9. `생성 후 검수 체크리스트`

Make every sentence observable and tied to a subject, region, time, or physical interaction. Keep the English prompt semantically aligned with the Korean master prompt; do not add new creative decisions during translation.

If the user asks for the original four-block format, merge camera/space rules into `[보존 항목]`, merge prohibitions into the relevant blocks, and keep `[인물 동작 일치]` as the fourth block.

## Platform handling

When a destination model is named, adapt length and syntax only from confirmed current documentation or user-provided limits. Otherwise produce a platform-neutral master prompt. Do not guess model features, character limits, or control names.

This skill writes prompts. It does not run generation, guarantee frame accuracy, or claim that an output was validated. Run or inspect generated media only when the user explicitly asks and the required tool or authorization is available.

## Final self-check

Before answering, verify:

- The requested target is the only creative change.
- Broad preservation language does not conflict with local destruction.
- Timing is valid for the known FPS, or uncertainty is visible.
- FX is surface-anchored and depth-aware.
- Protected people, objects, and camera movement remain locked.
- The English and Korean prompts authorize the same changes.
- The checklist tests drift, flicker, identity, masks, tracking, and timing rather than promising success.

Read [references/examples.md](references/examples.md) only when the user asks for an example or the request is too ambiguous to structure confidently.
