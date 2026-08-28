# Prompt schema

Use this reference for every final prompt.

## Minimum input map

| Field | Rule |
| --- | --- |
| Source | Video, frame sequence, or a precise shot description |
| Change target | Named object or region; never infer a broader target |
| Keep list | People, objects, camera, look, and motion that must remain |
| Trigger | Frame, timecode, seconds, or relative beat |
| Allowed interaction | Light, shadow, dust overlap, surface damage, or none |
| Forbidden change | Explicit negatives and drift prevention |
| FPS | Required only when converting frames and seconds |
| Destination | Optional model or editor |

## Timing rules

- If the user gives frame numbers without FPS, preserve the frame numbers and do not convert them to seconds.
- If the user gives seconds without FPS, preserve seconds.
- If the user gives both FPS and frames, a seconds conversion may be included as a convenience.
- Separate the timeline into `intact`, `onset`, `peak`, and `settle` only when the source request supports those beats.
- Never invent an intact interval merely because an example used one.

## Copy-ready output

```text
[확인 필요]: <omit when there is no material ambiguity>

[수정/변경 대상]:
<Only the authorized target, region, and result.>

[보존 항목 (Keep Unchanged)]:
<Protected people, objects, background regions, camera, lens, lighting, color, and texture.>

[타이밍 및 FX 연출]:
<Intact interval, trigger, physical progression, peak, and residue.>

[카메라·공간·오클루전 고정]:
<Tracking anchor, depth, parallax, mattes, occlusion, contact shadow, and local interactive light.>

[인물/오브젝트 동작 일치]:
<Identity, silhouette, action, path, speed, timing, and reaction rule.>

[금지 사항]:
<New objects, drift, redesign, flicker, duplication, unwanted effects, and target-specific negatives.>

English Execution Prompt:
<Concise English version with identical scope.>

Negative Prompt:
<Compact comma-separated failure modes.>

생성 후 검수 체크리스트:
- 변경 범위
- 카메라 드리프트
- 인물 및 오브젝트 변형
- FX 트래킹과 오클루전
- 플리커와 중복 생성
- 시작·종료 타이밍
```

## Writing rules

- Prefer exact nouns and visible verbs over promotional adjectives.
- Distinguish a protected base grade from brief local FX illumination.
- Distinguish dust passing behind a person from dust occluding the person.
- State whether permanent geometry damage is allowed at the target.
- Do not repeat “100%” as a substitute for naming what is locked.
- When the user requests “frame-accurate,” retain that phrase and keep the validation caveat outside the copy-ready prompt unless it would confuse execution.
